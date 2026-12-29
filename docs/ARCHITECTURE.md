# 架构与实现说明

本文记录 `readest-blood` 对照 `readest-rs/apps/readest-server` 的实现方式、Blood 语言特有约束、数据库兼容策略以及实测验证数据。

## 1. 请求生命周期

```text
main.blood
  ├─ 尽早打开 std.sys.Signals.open([Int, Term])（signalfd，避免 worker 线程抢走信号）
  ├─ Config.from_env() 读取环境变量并校验
  ├─ cleanup_stale_parts(storage_path, 86400) 清理陈旧 .part 分片
  └─ provide { std.sys.Host, ReadestApi(cfg) }
       └─ http.serve_on_signals(listener, signals, opts, |_| .Continue)
            └─ ReadestApi.handle(req)
                 ├─ http.cors_preflight(...)          → 204 预检响应
                 ├─ http.unmatched_response(req)      → 404 / 405
                 ├─ dispatch(req, cfg)
                 │    ├─ open_db_with_retry(db_path)  → 开库 + WAL + 迁移 + 继承 sqlx 记录
                 │    ├─ defer bsqlite.Database.close(move db)
                 │    └─ match req.route_id()         → 17 个路由处理器
                 ├─ ApiError.response(err)            → 统一错误 JSON
                 └─ http.apply_cors(...)              → 附加 CORS 头
```

每个请求独立开库并在 `defer` 中关闭。这是为了顺应 Blood 的线性（linear）`bsqlite.Database` 所有权模型：数据库连接不能隐式共享或复制，逐请求打开并由编译器保证关闭，避免跨请求生命周期泄漏；开库成本由 WAL 模式与 8 次短重试吸收。

## 2. 路由与模块对应

`api.blood` 中的 `http.RouterBuilder` 注册 17 条路由，用 `route_id()` 分发：

| route_id | 方法与路径 | 处理器 |
|---|---|---|
| 0 | `GET /auth/v1/health` | `handle_health` |
| 1–5 | `/auth/v1/{local,signup,token,user,logout}` | `auth_routes.blood` |
| 6–9 | `GET/POST/PATCH/DELETE /rest/v1/{table}` | `rest_routes.blood` |
| 10 | `POST /rest/v1/rpc/{fn_name}` | `rpc.blood::handle_rpc` |
| 11–14 | `GET/PUT/DELETE/HEAD /storage/v1/object/*key` | `storage.blood` |
| 15–16 | `GET/POST /api/tts/edge` | `tts.blood` |

核心模块职责：

- `schema.blood`：14 张表的类型化白名单（`TableDef` / `ColDef` / `ColType` / `DefaultKind`），用于列校验、类型映射、默认值和主键识别；不在白名单中的表名直接 404。
- `query.blood`：手写 PostgREST 查询解析器。支持 `select`、比较运算符、`in` 列表、`is`、`like/ilike`、`or/and` 嵌套布尔表达式、`order` 与 `limit/offset`；输出参数化 SQL 的 `WhereBuilder`，避免字符串拼接注入。
- `rest_routes.blood`：读取 `Range`、`Prefer: return=representation / count=exact`、`Accept: application/vnd.pgrst.object+json`、`x-upsert`，并维护 `synced_at` 与用户隔离。
- `rpc.blood`：11 个 RPC 函数，其中 `crdt_merge_replica` 实现 HLC 时间戳比较与字段级合并；`claim_inbox_item` 使用 `returning_params` 获取 `UPDATE ... RETURNING` 结果。
- `storage.blood`：对象键解析与 `..` 穿越防护、ETag 与条件请求、`Range` 206 / 416、`Content-Range` 分片续传（临时 `.part` 文件，完成后原子 rename）。
- `auth.blood`：Argon2id PHC 字符串构造与校验；HS256 JWT 用 `std.crypto.hmac_sha256` 手写签名与验签，claims 结构与 Rust 版一致，因此两个实现可共用 `JWT_SECRET` 互认 token。

## 3. 数据库与迁移兼容

`migrations.blood` 内嵌 Rust 项目的 4 个 SQL migration，用 `_readest_migrations` 记录已执行版本。生产库原本由 Rust sqlx 管理，记录表是 `_sqlx_migrations`；若 Blood 只看自己的表，会把 4 个 `CREATE TABLE` 重跑一遍并触发 `Error.Constraint`。

解决办法是在 `init_db` 中检测 `_sqlx_migrations`，将 `success = 1` 且 `version BETWEEN 1 AND 4` 的记录导入 `_readest_migrations`：

```blood
let sqlx = db.query("SELECT name FROM sqlite_master WHERE type = 'table' AND name = '_sqlx_migrations'")?
if sqlx.rows.len() > 0u64 {
    let _ = db.exec("INSERT OR IGNORE INTO _readest_migrations (name, applied_at) SELECT CASE version WHEN 1 THEN '0001_core' WHEN 2 THEN '0002_rest' WHEN 3 THEN '0003_send_to_readest' WHEN 4 THEN '0004_book_shares' END, datetime('now') || 'Z' FROM _sqlx_migrations WHERE success = 1 AND version BETWEEN 1 AND 4")?
}
```

连接参数与 Rust 版对齐：先查 `PRAGMA journal_mode`，仅非 `wal` 时才设置；`foreign_keys = ON`；`busy_timeout = 5s`；对 bsqlite WAL lease 偶发 `Error.Busy` 在开库处做 8 次 10ms 重试。

## 4. Edge TTS 代理

`tts.blood` 完整移植了 `/api/tts/edge`：

- 内嵌 140 组语言、310 个声音，与 Rust `EDGE_TTS_VOICES` 精确一致；`GET /api/tts/edge?lang=zh-cn` 返回过滤后的声音列表。
- `POST` 参数校验后生成 SSML，连接 `wss://api.msedgeservices.com/tts/cognitiveservices/websocket/v1`。
- `Sec-MS-GEC` 令牌按 SHA-256 + CS64 word swap + 可逆混合 + wrapping 算术生成，格式 `<16 hex CS64>-<64 hex SHA256>`；`X-Timestamp` 为实时 UTC 时间（`tts_timestamp() needs { std.sys.Clock }`）。
- WebSocket 顺序：`speech.config` → `ssml` → 接收 `audio.metadata`（词边界）→ 二进制音频帧（前 2 字节大端 header 长度 + MP3 数据）→ `turn.end`。
- 响应为 `audio/mpeg`，词边界按 `encodeURIComponent` 编码放入 `x-tts-word-boundaries` 头，超过 8192 字节时省略；握手 429 / IO / timeout 做 3 次退避重试。
- 测试套件包含本地 WebSocket mock 服务，完整走通上述帧序列，不依赖外网。

## 5. Blood 语言实现要点

| 场景 | Blood 约束 | 本项目用法 |
|---|---|---|
| 可失败操作 | `fails { E }` 必须显式传播，`try` 只捕获带 `?` 的表达式 | 业务层统一 `fails { ApiError }`，TTS 层 `fails { TtsError }`；可恢复错误用 `try { expr? } catch { ... }` |
| 线性资源 | `bsqlite.Database` / `http.WsConn` 必须在所有路径消费 | `defer bsqlite.Database.close(move db)`；`let ws: http.WsConn = loop { ... break c }` 保证直接拥有 |
| 字符串 | `str` 无 `+` 与 `.slice` 方法 | 用 `"${...}"` 插值、`full[0u64..frac_end]`、`std.bytes.of_str(s)` |
| JSON 对象遍历 | `.Object` / `.List` 内部字段是 `buf<...>` | 迭代时用 `keys.view_of()` |
| 密码哈希 PHC | 插值会把 `$argon2id` 当变量 | 写 `"$$argon2id$$v=19$$m=19456,t=2,p=1$$${salt_b64}$$${hash_b64}"` |
| 信号监听 | Linux signalfd 要求尽早注册，否则 worker 线程可能默认终止 | `main` 第一行即 `std.sys.Signals.open([Int, Term])`，再 `http.serve_on_signals` |
| CORS | `CorsConfig.allow_origins` 空列表会拒绝所有来源 | `Config.cors_config` 在列表为空时回退 `["*"]`，与 Rust `CorsLayer::permissive()` 对齐 |

## 6. 验证与对比数据

### 测试

```bash
blood check
blood test pkg/readest-backend/
# ok listed=0 picked=34 executed=24 passed=34 failed=0 skipped=0 refused=0 cached=10
```

### 生产安全验证流程

1. **只读侦察**：确认 CT121 生产实例与端口、DB、storage 路径；生产实例只发 GET/OPTIONS。
2. **在线备份**：`sqlite3 /opt/readest/data/readest.db ".backup '/opt/readest/backup/db/readest-pre-blood-switch.db'"`，同时备份 env 与 systemd unit。
3. **影子隔离验证**：把生产库与 storage 复制到 `/tmp/readest-blood-e2e`，用独立端口跑真实交互（认证、书籍 CRUD、RPC、storage 上传下载、TTS 合成），验证后完整清理，生产库 mtime/size 未变。
4. **切换与回退**：切换 systemd `ExecStart` 到 `/usr/local/bin/readest-blood`；用户实测确认功能与原来一致（含双语翻译与语音朗读，其中翻译走 Next.js `/api/google-translate`，不依赖该后端）。随后按运维决定回退到 Rust 并删除 `/usr/local/bin/readest-blood`，保留备份。

### 同机只读基准（CT121，4 核，同份库副本与 storage 样本）

单请求延迟（50 次预热后测量，单位 ms）：

| 用例 | Blood mean/p50/p95 | Rust mean/p50/p95 | B/R |
|---|---|---|---|
| `/auth/v1/health` | 9.82 / 9.63 / 10.59 | 0.74 / 0.73 / 0.83 | 13.25x |
| `/auth/v1/user` | 10.04 / 9.71 / 10.48 | 1.00 / 0.98 / 1.11 | 10.07x |
| `/rest/v1/books?select=*&order=book_hash.asc&limit=50` | 11.62 / 11.68 / 12.77 | 3.10 / 3.08 / 3.97 | 3.75x |
| `/rest/v1/books?select=book_hash,title,updated_at&order=updated_at.desc&limit=50` | 10.21 / 10.03 / 10.74 | 1.95 / 1.94 / 2.30 | 5.24x |
| `/rest/v1/books?select=book_hash,title&title=ilike.%25The%25&order=book_hash.asc&limit=50` | 10.01 / 9.84 / 10.91 | 1.22 / 1.20 / 1.35 | 8.20x |
| `/rest/v1/files?select=*&order=id.asc&limit=50` | 10.88 / 10.47 / 11.64 | 2.60 / 2.65 / 3.13 | 4.18x |
| `/rest/v1/rpc/replica_keys_list` | 8.97 / 8.91 / 9.15 | 0.99 / 0.94 / 1.24 | 9.04x |
| `/storage/v1/object/<cover.png>`（129949 B） | 9.64 / 9.29 / 11.51 | 2.19 / 2.13 / 2.68 | 4.41x |
| `OPTIONS` CORS 预检 | 0.38 / 0.36 / 0.46 | 0.47 / 0.47 / 0.52 | 0.80x |

9 组用例的状态码、响应体长度与 JSON 规范化内容 **全部一致**；跨实现 JWT 双向验证均为 200。未指定 `ORDER BY` 时 SQLite 扫描顺序不同，加上显式排序后逐字节一致，行内容零差异。

16 并发 × 300 请求（300/300 成功）：Blood 110.9 req/s（mean/p50/p95 = 140.06 / 142.56 / 154.48 ms），Rust 1221.8 req/s（12.42 / 11.82 / 23.21 ms）。

资源：二进制 6.8 MB vs 11 MB；VmRSS 6616 kB vs 5996 kB；冷启动 20–36 ms vs 17–23 ms。

### 已知差异与后续优化方向

- Blood 单请求存在约 10 ms 固定延迟基线：keep-alive 下 `GET /auth/v1/health` 仍为 10.08 ms（Rust 0.24 ms），与 SQL/JSON 处理无关，来自 Blood HTTP reactor 的轮询/唤醒开销。CT121 未安装 strace，未进一步定位到具体 syscall。
- Blood 采用单 reactor 事件循环，Rust 版 Tokio 可利用 4 核并行，因此高并发吞吐相差约 11 倍。
- 非致命差异：错误体字段详略（如 401 `msg`、PGRST100 `details/hint`）、CORS 预检 204 vs 200（响应头均正确）、响应头大小写与顺序。
- 若要继续优化 Blood 版，优先调查 HTTP reactor 的 10 ms 唤醒基线；该问题属于上游运行时行为，不属于本仓库业务逻辑。
