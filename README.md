# readest-blood

用 [Blood](https://github.com/anomalyco/blood) v0.0.25 重写的 [Readest](https://github.com/readest/readest) 自托管后端，作为独立仓库演进，不侵入上游 `readest-rs`。

API 契约逐项对照 `readest-rs/apps/readest-server` 实现，浏览器与 Tauri 客户端无需改动即可对接；同一个 SQLite 数据库、同一个 `JWT_SECRET` 下，两边签发的 JWT 可以互相验证。

> **当前部署状态**：生产 CT121 已按运维决定回退并保留 Rust 后端。本仓库保留为完整的 Blood 移植实现与对照基准，可随时重新构建部署。

## 快速开始

需要 Blood v0.0.25 工具链（`blood --version` 应为 `0.0.25`）。

```bash
blood check
blood test pkg/readest-backend/
cd pkg/readest-backend && blood build --release
```

测试当前 **34/34 通过**（含本地 WebSocket mock 的 Edge TTS 全流程合成测试、sqlx 迁移继承测试、CORS/WAL/bind/信号测试）。

运行：

```bash
cd pkg/readest-backend
JWT_SECRET=your-secret-not-the-dev-default \
READEST_PORT=54321 \
READEST_BIND=127.0.0.1 \
READEST_DB_PATH=./data/readest.db \
READEST_STORAGE_PATH=./data/storage \
SINGLE_USER=true \
./readest_backend
```

## 环境变量

与 Rust 版 `config.rs` 保持同名同义，可直接复用 `/etc/readest-server.env`：

| 变量 | 默认值 | 说明 |
|---|---|---|
| `JWT_SECRET` | 必填 | 不能为空，也不能是 `readest-dev-secret-change-me` |
| `READEST_PORT` | `54321` | 监听端口 |
| `READEST_BIND` | `0.0.0.0` | 监听 IPv4 地址；非法地址或非 IPv4 启动失败（Blood HTTP 服务仅支持 IPv4） |
| `READEST_DB_PATH` | `./data/readest.db` | SQLite 数据库路径 |
| `READEST_STORAGE_PATH` | `./data/storage` | 对象存储根目录 |
| `SINGLE_USER` | `false` | 为 `true` 时启用 `/auth/v1/local` 本地单用户会话 |
| `ALLOWED_ORIGINS` | 空 | 逗号分隔的 CORS 允许来源；留空或全无效时与 Rust 版一致回退 permissive `*` |
| `ACCESS_TOKEN_TTL` | `3600` | access token 有效期（秒） |
| `REFRESH_TOKEN_TTL` | `2592000` | refresh token 有效期（秒） |

## 已实现接口

| 前缀 | 内容 |
|---|---|
| `/auth/v1` | `health`、`local`、`signup`、`token`、`user`、`logout`；Argon2id PHC 密码哈希 + HS256 JWT（Bearer / apikey） |
| `/rest/v1/{table}` | PostgREST 风格 CRUD：`select`、`eq/neq/gt/gte/lt/lte/like/ilike/is/in/not`、`or/and`、`order`、`limit`、`offset`、`Range`、`Prefer`、`Accept: application/vnd.pgrst.object+json`、upsert、用户隔离、`synced_at` 自动维护 |
| `/rest/v1/rpc/{fn}` | `replica_keys_list/create/forget`、`upsert_stat_pages`、`upsert_stat_pages_as`、`crdt_merge_replica`、`claim/renew/complete/fail_inbox_item`、`increment_book_share_download` |
| `/storage/v1/object/*key` | GET/PUT/DELETE/HEAD；路径穿越防护、ETag、`If-None-Match`、`If-Range`、`Range` 206 / 416、整对象原子 rename、`Content-Range` 分片续传与 `.part` 清理 |
| `/api/tts/edge` | GET 列出 140 组 / 310 个 Edge 声音并支持 `lang` 过滤；POST 经 WSS 合成 `audio/mpeg`，含 `Sec-MS-GEC`、SSML、429 重试与 `x-tts-word-boundaries` 词边界头 |

14 张表的白名单、列类型、默认值与主键约束定义在 `schema.blood`；完整请求链路与 Blood 语言实现细节见 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)。

## 目录结构

```text
.
├── workspace.blood                # Blood 工作区根
├── docs/ARCHITECTURE.md           # 架构、请求链路、数据库兼容与验证记录
└── pkg/
    ├── readest-backend/           # 业务实现与测试（约 5000 行 Blood）
    │   ├── main.blood             # 进程入口、信号监听、优雅退出
    │   ├── config.blood           # 环境变量与 CORS 配置
    │   ├── api.blood              # HTTP 路由表、开库重试、分发与 CORS 层
    │   ├── db.blood               # SQLite 打开/WAL、JSON 与参数转换工具
    │   ├── migrations.blood       # 内嵌 4 个 migration 与 sqlx 迁移记录继承
    │   ├── schema.blood           # 14 张表的类型化白名单
    │   ├── auth.blood             # Argon2id PHC、HS256 JWT、AuthCtx
    │   ├── auth_routes.blood      # /auth/v1/* 处理器
    │   ├── query.blood            # PostgREST 查询解析与 SQL 构造
    │   ├── rest_routes.blood      # /rest/v1/{table} CRUD 处理器
    │   ├── rpc.blood              # 11 个 RPC 函数与 CRDT 合并
    │   ├── storage.blood          # 对象存储、Range 与分片续传
    │   ├── tts.blood              # Edge TTS WSS 代理与声音表
    │   ├── error.blood            # 统一错误响应
    │   └── *_tests.blood          # 34 个单元测试与集成测试
    └── http, bsqlite, jwt, html, schedule, tls, verify
                                   # vendor 自 Blood v0.0.25 官方包，随仓库版本化
```

## 运行时行为

- **数据库兼容**：新库执行内嵌的 4 个 migration 并记录在 `_readest_migrations`；打开由 Rust sqlx 建好的现有库时，自动从 `_sqlx_migrations` 导入已成功的 1~4 号版本，避免重复 `CREATE TABLE`。
- **SQLite**：WAL 模式、`foreign_keys = ON`、5 秒 `busy_timeout`；对 bsqlite WAL lease 偶发的 `Error.Busy` 在开库处做最多 8 次 10ms 短重试。
- **启动清理**：删除 `READEST_STORAGE_PATH` 下 24 小时前遗留的 `.part` 分片文件。
- **优雅退出**：`main` 最前面注册 `SIGINT`/`SIGTERM` 的 signalfd 监听，再进入 `http.serve_on_signals`，收到信号后排空连接并以 0 退出。
- **TTS**：使用 `http.WsConn` 同步连接 `wss://api.msedgeservices.com`；`X-Timestamp` 使用实时 UTC 时间，握手 429 / IO / timeout 做 3 次退避重试；词边界按 `encodeURIComponent` 编码写入响应头，超过 8192 字节时省略。

## 与 Rust 后端的对照结论

在同机（CT121，4 核）、同份生产库副本、同份 storage 样本、同一客户端与同一 JWT 下做只读对比：

| 维度 | Blood | Rust | 结论 |
|---|---|---|---|
| 9 组只读用例响应体 | 9/9 一致 | 9/9 一致 | 含 health、user、books CRUD 查询、files、RPC、127 KB 封面下载、CORS 预检 |
| JWT 互认 | 双向 200 | 双向 200 | 可共用 `JWT_SECRET` 平滑切换 |
| 二进制大小 | 6.8 MB | 11 MB | Blood 小约 38% |
| 常驻内存 | 6.6 MB | 6.0 MB | 接近 |
| 冷启动 | 20–36 ms | 17–23 ms | 接近 |
| 单请求延迟（p50） | 9.3–11.7 ms | 0.7–3.1 ms | Blood 有约 10 ms 固定基线（keep-alive 下仍存在，与业务逻辑无关） |
| 16 并发吞吐 | 110.9 req/s | 1221.8 req/s | Rust 多线程并行优势明显 |

非致命差异：部分错误响应字段详略不同（如 401 `msg`、PGRST100 `details/hint`）、CORS 预检状态码 Blood 204 vs Rust 200（响应头均正确）、响应头大小写与顺序。

**建议**：单用户自托管场景两者体验无差异；高并发场景优先 Rust。详细数据与排查见 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)。

## 部署到 systemd（可选）

```ini
[Unit]
Description=Readest Blood Sync Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
Restart=always
RestartSec=3
EnvironmentFile=/etc/readest-server.env
ExecStart=/usr/local/bin/readest-blood

[Install]
WantedBy=multi-user.target
```

将 `blood build --release` 产出的 `pkg/readest-backend/readest_backend` 复制为 `/usr/local/bin/readest-blood` 即可复用现有 `/etc/readest-server.env` 与数据库。

## 许可证

与原项目保持一致，仅作技术对照与自托管使用。
