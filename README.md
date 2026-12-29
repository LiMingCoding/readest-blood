# readest-blood

用 [Blood](https://github.com/anomalyco/blood) 重写的 Readest 自托管后端，独立仓库演进，不侵入上游 `readest-rs`。

核心 API 契约对照 `readest-rs/apps/readest-server` 实现，浏览器 / Tauri 客户端无需改动即可对接。

## 目录结构

- `workspace.blood`：Blood 工作区根
- `pkg/readest-backend/`：业务实现（配置、migrations、认证、PostgREST CRUD、RPC、对象存储、Edge TTS 代理）
- `pkg/http`、`pkg/bsqlite`、`pkg/jwt`、`pkg/html`、`pkg/schedule`、`pkg/tls`、`pkg/verify`：vendor 自 Blood v0.0.25 上游官方包，随仓库一起版本化，避免依赖外部拉取

## 已实现接口

| 前缀 | 内容 |
|---|---|
| `/auth/v1` | `health`、`local`、`signup`、`token`、`user`、`logout`；Argon2id PHC + HS256 JWT |
| `/rest/v1/{table}` | PostgREST 风格 CRUD：`select`、过滤、`or/and`、`order`、`limit`、`offset`、`Range`、`Prefer`、`Accept: application/vnd.pgrst.object+json`、upsert、用户隔离 |
| `/rest/v1/rpc/{fn}` | `replica_keys_list/create/forget`、`upsert_stat_pages`、`upsert_stat_pages_as`、`crdt_merge_replica`、`claim/renew/complete/fail_inbox_item`、`increment_book_share_download` |
| `/storage/v1/object/*key` | GET/PUT/DELETE/HEAD；ETag、`If-None-Match`、`Range`、整对象原子写入、`Content-Range` 分片续传、路径穿越防护 |
| `/api/tts/edge` | GET 列出 140 组 / 310 个 Edge 声音并支持 `lang` 过滤；POST 经 WSS 合成 `audio/mpeg`，含 `Sec-MS-GEC`、SSML、429 重试与 `x-tts-word-boundaries` 词边界头 |

## 构建与测试

需要 Blood v0.0.25 工具链。

```bash
blood check
blood test pkg/readest-backend/
cd pkg/readest-backend && blood build --release
```

当前测试：33/33 通过（含本地 WebSocket mock 合成全流程测试）。

## 运行

```bash
cd pkg/readest-backend
JWT_SECRET=your-32-byte-secret \
READEST_PORT=54321 \
READEST_DB_PATH=./data/readest.db \
READEST_STORAGE_PATH=./data/storage \
./readest_backend
```

环境变量：

| 变量 | 默认值 | 说明 |
|---|---|---|
| `JWT_SECRET` | 必填 | 不能为空，也不能是 `readest-dev-secret-change-me` |
| `READEST_PORT` | `54321` | 监听端口 |
| `READEST_BIND` | `0.0.0.0` | 监听 IPv4 地址（Blood HTTP 服务仅支持 IPv4） |
| `READEST_DB_PATH` | `./data/readest.db` | SQLite 路径 |
| `READEST_STORAGE_PATH` | `./data/storage` | 对象存储根目录 |
| `SINGLE_USER` | `false` | 为 `true` 时启用 `/auth/v1/local` |
| `ALLOWED_ORIGINS` | 空 | 逗号分隔的 CORS 允许来源；留空或全无效时与 Rust 版一致退回 permissive `*` |
| `ACCESS_TOKEN_TTL` | `3600` | access token 有效期（秒） |
| `REFRESH_TOKEN_TTL` | `2592000` | refresh token 有效期（秒） |
## 运行时行为

- SQLite 以 WAL 模式打开，设置 `foreign_keys = ON` 与 5 秒 `busy_timeout`；对 bsqlite WAL lease 偶发的 `Error.Busy` 在开库处做短重试。
- 启动时清理 24 小时前遗留的 `.part` 分片上传文件。
- 监听 `SIGINT` / `SIGTERM`，收到信号后优雅排空连接再退出。
- `/api/tts/edge` 使用 `http.WsConn` 同步连接 `wss://api.msedgeservices.com`，握手失败时对 429 / IO / timeout 做 3 次退避重试；词边界按 `encodeURIComponent` 编码放入响应头，超过 8192 字节时省略。