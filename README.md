# 拾跡 Curio

> 拾起偶然的興趣，留下好奇的軌跡。
>
> Pull what matters into your reading space.

Curio 是一個個人使用、以訂閱為核心的資訊收集與轉發服務。

有時候我們會偶然發現感興趣的網站，想持續追蹤，但看完後往往就忘了。Curio 希望讓使用者貼入一個 URL，探索它可以建立哪些訂閱，持續收集新內容，並透過 Telegram 等管道閱讀，同時留下個人的興趣時間軸。品牌與視覺見 [`brand/README.md`](brand/README.md)。

## 核心流程

```text
貼入 URL
  ↓
Probe：辨識來源並列出可建立的訂閱
  ↓
Subscription：選擇並建立訂閱
  ↓
Scheduler / Source Adapter：定期取得增量內容
  ↓
Normalize：轉換成統一的 Canonical Item
  ↓
SQLite：保存內容、游標、標記與投遞狀態
  ↓
Routing / Delivery
  ↓
Telegram，未來可增加 RSS、Web 或其他出口
```

RSS 是可選的輸入與輸出格式，不是內部必經格式。內部以資料庫中的 Canonical Item 作為共同語言。

## Web 管理介面

Curio 內建 same-origin、server-rendered 管理介面，入口是 `/`。可完成 subscription、destination、route 與 delivery failure 的日常操作；mutation 受 `HttpOnly; Secure; SameSite=Lax` session 與 CSRF token 保護。

## Agent 操作介面

Curio 提供 `GET /api/v1/agent/manifest`，回傳 agent 可讀的操作清單與安全契約。`skills/curio/SKILL.md` 定義 probe、訂閱、路由、輪詢與驗證的標準工作流。Agent 應優先使用 manifest 與 JSON API，不直接讀取 SQLite，也不接觸 runtime secrets。

## Telegram 控制面

設定 `TELEGRAM_BOT_TOKEN`、`TELEGRAM_WEBHOOK_SECRET` 與 `TELEGRAM_ALLOWED_USER_IDS` 後，Curio 會提供 `POST /telegram/webhook`。可選的 `TELEGRAM_ALLOWED_CHAT_IDS` 會再限制 chat。

Webhook 只在獨立指令中設定，正常啟動不會重設：

```bash
TELEGRAM_WEBHOOK_URL=https://example.com/telegram/webhook bun run telegram:webhook
```

Webhook 會接收 `message`、`callback_query`、`channel_post` 與 `edited_channel_post`。Bot 支援貼 URL、`/subscriptions`、`/status` 與 `/cancel`。部署驗證可執行 `deploy/telegram-webhook-smoke.sh`。公開 channel 預設使用 HTML scraper，不需要 Bot 加入來源頻道。

## 共用電子報收件匣

設定 `EMAIL_INBOUND_ADDRESS` 與 `EMAIL_INBOUND_WEBHOOK_SECRET` 後，Curio 會建立單一 `Email Inbox` subscription，讓所有電子報與轉寄信件共用一個收件地址。使用者可以把地址填入電子報訂閱表單，或將既有信件轉寄到這個地址。每封信會變成一筆 canonical item，沿用既有 route 與 delivery 流程。

Curio 不直接執行 SMTP server。郵件服務收到信件後，應將信件內容轉成 JSON，並以 `X-Curio-Email-Secret` 呼叫 `POST /email/inbound`。同一個 `Message-ID` 會去重；沒有 `Message-ID` 時使用寄件者、主旨、日期與內容建立 hash。Curio 初期只保存純文字內容，不自動下載附件。Cloudflare Worker scaffold 位於 [`cloudflare/email-worker/`](cloudflare/email-worker/)，可接上 `reader@pdzeng.com`。

## 架構原則

Database-first 模組化單體，包成單一 Docker 服務（HTTP API、CLI、scheduler、job worker、source／destination adapters 同一個 process）。Image 只放程式；SQLite、`media/`、`backups/` 放 persistent volume。

- Source adapter 只有兩個能力：`probe(input)` 列出可建立的訂閱，`poll(subscription)` 依 cursor 取增量。Telegram webhook 與 Email inbound 是事件型來源，不經 scheduler poll。
- CLI、HTTP API、Web、Telegram Bot 共用同一套 service 與資料庫，不各自實作抓取、去重或投遞。
- 單人、單台 Linux server：不需要 PostgreSQL、Redis、Kafka 或多使用者權限。

## 暫緩

- AI 摘要、分類、翻譯與推薦；
- 多使用者、權限與計費；
- private Telegram channel；
- 通用 headless-browser 爬蟲與大量媒體永久保存；
- 原生 App（先用 responsive Web）；
- Bilibili、小紅書 adapter（NO-GO 理由見 [`docs/source-feasibility.md`](docs/source-feasibility.md)）。

## 技術棧

```text
Runtime       Bun + TypeScript
HTTP          Bun.serve
Database      bun:sqlite
Migration     版本化原生 SQL
Testing       bun:test
Deployment    Docker Compose
```

Curio 使用薄的 repository functions 組織資料存取，不採用 ORM，也不自行建立通用 ORM。

## 本機開發

需求：

- Bun 1.3.5；
- Docker 與 Docker Compose（只有 container 測試需要）。

安裝依賴並執行完整檢查：

```bash
bun install --frozen-lockfile
bun run check
```

啟動開發服務：

```bash
cp .env.example .env
# 本機開發請把 DATABASE_PATH 改為 ./data/curio.db
bun run dev
```

檢查服務：

```bash
curl http://127.0.0.1:3000/healthz
```

預期回應：

```json
{"status":"ok","service":"curio"}
```

`/health` 保留原有的 uptime response 供既有 clients 使用；`/readyz` 驗證 SQLite 與 migration readiness，`/version` 回傳 immutable revision、build time 與 schema version。

### URL Probe

探測網站或直接 feed URL：

```bash
bun run curio probe https://example.com
```

提供 automation 使用的固定 JSON：

```bash
bun run curio probe https://example.com --json
```

管理 subscriptions：

```bash
bun run curio follow https://example.com --candidate 1 --interval-minutes 60 --json
bun run curio list --json
bun run curio show <subscription-id-or-source-url> --json
bun run curio pause <subscription-id-or-source-url> --json
bun run curio resume <subscription-id-or-source-url> --json
bun run curio poll <subscription-id-or-source-url> --json
bun run curio remove <subscription-id-or-source-url> --json
```

Probe 只允許 public HTTP(S)，會阻擋 credentials、localhost、private/link-local/reserved IP，以及 redirect 至內網。它驗證 RSS、Atom 或 RDF 的 Content-Type 與 XML root；HTML page 會額外提供 `html` candidate，但不在此階段建立 subscription。

### HTML Source Adapter

`HtmlSourceAdapter` 追蹤沒有 feed 的公開 HTML page。它移除 `script`、`style`、`noscript` 與 volatile attributes，正規化 whitespace、selector 範圍與 URLs，再以 canonical content 的 SHA-256 作 cursor hash。第一次 poll 只建立 baseline，不建立 delivery；只有設定 metadata `notifyOnFirstPoll: true` 才會通知第一次內容。

可選 metadata：

```json
{"selector": "main article", "notifyOnFirstPoll": false}
```

Selector 沒有匹配或抽取內容超過 256 KiB 會記錄 durable poll failure。HTML adapter 不使用 headless browser，也不會把未清理 HTML 直接送到 Telegram。

### RSS Source Adapter

`RssSourceAdapter` 支援 RSS 2.0、Atom 與 RSS 1.0/RDF。它使用 Probe 的安全 transport，保存 ETag／Last-Modified、以 conditional request poll，並將 entries 正規化成 canonical items。

第一次 poll 預設將最新 20 篇保存到 DB，但只替最新 1 篇建立 destination delivery；同一份 feed 的所有 external IDs 會保存成 cursor baseline，避免下一次完整 feed 回傳時重播未回填的歷史文章。可在 subscription metadata 分別設定歷史收集與初次通知數量：

```json
{"backfillLimit": 20, "initialDeliveryLimit": 1}
```

兩者合法範圍為 `0–500`，且 `initialDeliveryLimit` 不得大於 `backfillLimit`。後續 polls 只會替 baseline 之外真正新增的 item 建立 delivery。沒有 baseline 的既有 subscription 會在第一次成功完整 poll 時靜默建立 baseline，不會補送歷史內容。失敗會記錄 `consecutive_failures`、`last_error`、`last_failed_at` 與 durable failure event；成功或 `304 Not Modified` 會清除 failure state。

Curio service（`bun run start`）會以最多 4 個 concurrent polls 收集到期 subscriptions，同一 subscription 不會在單一程序內重疊。正常 poll interval 預設 60 分鐘，可設為 `5–10080` 分鐘；失敗依 `5m → 15m → 1h → 6h` backoff 重試。

### GitHub Source Adapters

GitHub repository URL 或 `owner/repo` 會建立 `github` subscription，使用 official public REST releases endpoint。Release numeric ID 是 immutable item ID；adapter 保存 release metadata、使用 ETag／`If-None-Match`，並依 `Link` header 分頁，不把 page number 當 durable cursor。`403`／`429` 會依 `x-ratelimit-reset` 或 `retry-after` 延後下一次 poll。

GitHub `releases.atom` 與指定 branch 的 `commits/<branch>.atom` 只在 capability probe 成功且回傳 `application/atom+xml` 時建立 `github_atom` candidate。Release 使用 Atom entry identity，commit 使用 SHA。兩者都保存 ETag／Last-Modified，不支援 `issues.atom`、HTML fallback 或 REST fallback。

可選的 `GITHUB_TOKEN` 只會放在 GitHub REST request 的 `Authorization` header，不會寫入 DB、log 或 child process environment。未設定時使用 GitHub documented unauthenticated quota。

### X Source Adapter

X profile URL 會建立 `x` subscription。Adapter 透過固定 argv 執行 pin 至 commit `5098a67898acf81927422c4be760705c29a0e2d1` 的 `xbird user-tweets`，預設收錄原始 posts 與 quote posts，排除 replies 與 reposts。Tweet ID 是 immutable external ID；首次最多保存 20 則並通知最新 1 則。

`xbird` child process 強制 `XBIRD_DISABLE_LIVE_WRITES=1`，且只取得 allowlisted environment，不會繼承 Telegram token。`X_AUTH_TOKEN` 與 `X_CT0` 是具有完整帳號能力的 session cookies，應使用 dedicated read account，並只存於 runtime secret。

### YouTube Source Adapter

YouTube channel、handle、video URL 與 direct channel Atom feed 都會解析成 channel ID，subscription source key 使用 channel ID，因此 handle 改名不會建立 duplicate subscription。日常 poll 優先讀官方 Atom feed；YouTube feed 回傳 `400`、`404` 或 `5xx` 時改讀 channel `/videos` page，讓既有 subscription 不需要重建。video ID 作為 immutable external ID，沿用 ETag／Last-Modified、backfill 與 initial delivery policy。

### Telegram delivery

同時設定 `TELEGRAM_BOT_TOKEN` 與 `TELEGRAM_CHAT_ID` 後，Curio 會把新 items 與每次 poll failure 送到單一 Telegram channel。既有 items 不補送；尚未通知的 failure events 會補入 delivery queue。

```bash
bun run curio deliveries list --status uncertain --json
bun run curio deliveries retry <delivery-id> --json
```

Telegram delivery 對每個 destination 依 `publishedAt` 由舊到新排序並序列化；沒有 `publishedAt` 時回退到 delivery 建立時間。同一 destination 的前一筆 delivery 尚未完成或需要 retry 時，後續項目會停在 queue 中。Telegram 429 依 `retry_after` 重試，network/5xx 最多嘗試 5 次。Timeout 或 malformed success 會標記 `uncertain`，必須人工 retry，避免盲目重送造成 duplicate。

## 環境變數

| 變數 | 預設值 | 用途 |
|---|---|---|
| `HOST` | `127.0.0.1` | HTTP bind address；container 使用 `0.0.0.0` |
| `PORT` | `3000` | HTTP port |
| `DATABASE_PATH` | `./data/curio.db` | SQLite database path；container 使用 `/data/curio.db` |
| `TELEGRAM_BOT_TOKEN` | 未設定 | Telegram Bot token；必須與 chat ID 同時設定 |
| `TELEGRAM_CHAT_ID` | 未設定 | Telegram channel username 或 numeric chat ID |
| `EMAIL_INBOUND_ADDRESS` | 未設定 | 共用電子報收件地址；必須與 webhook secret 同時設定 |
| `EMAIL_INBOUND_WEBHOOK_SECRET` | 未設定 | `POST /email/inbound` 的 shared secret；必須與收件地址同時設定 |
| `GITHUB_TOKEN` | 未設定 | GitHub REST optional token；只存在 runtime secret，不寫入 DB 或 log |
| `X_AUTH_TOKEN` | 未設定 | X `auth_token` session cookie；必須與 `X_CT0` 同時設定 |
| `X_CT0` | 未設定 | X CSRF session cookie；必須與 `X_AUTH_TOKEN` 同時設定 |
| `CURIO_NETWORK` | `personal-infra_private` | Compose 使用的既有 external Docker network |
| `CURIO_HEALTH_CONTRACT` | `health-v1` | Production healthcheck contract；只有已知 rollback 才使用 `legacy-v0` |
| `MIGRATIONS_PATH` | 專案的 `migrations/` | 只在自訂 migration 位置時設定 |

`.env.example` 只能放可公開的範例值。真實 token、credential 與 private hostname 不得提交。

## Database migration

Migration 使用 `migrations/<version>_<name>.sql` 命名，例如：

```text
migrations/001_initialize.sql
```

手動執行：

```bash
DATABASE_PATH=./data/curio.db bun run migrate
```

Runner 會：

- 初始化 `schema_migrations`；
- 以 transaction 套用尚未執行的 migration；
- 保存 SHA-256 checksum；
- 拒絕已套用後又被修改的 migration；
- migration 失敗時 rollback，且不記錄為成功。

已提交的 migration 不應修改；schema 變更應新增下一個版本。

## Production deployment

`personal-vps` 的 immutable deployment、Telegram smoke、backup、restore 與 rollback 流程見 [`docs/deployment-personal-vps.md`](docs/deployment-personal-vps.md)。Production Compose 位於 [`deploy/compose.production.yaml`](deploy/compose.production.yaml)，不發布 host port。Installer 必須收到明確接受的 full revision SHA 與 image tag，不再默認到舊版 release；它會先寫入 root-owned `release-manifest.env` 作為本次 desired release target，再切換 Compose/runtime 並驗證。失敗時不自動 rollback，依 runbook 手動處理；已知舊版 rollback 先記錄 root-owned `legacy-release-manifest.env` 再使用 `status-legacy.sh`。

Curio 接入既有 `personal-infra_private` network，由 `personal-infra-cloudflared-services-1` 轉發（`Cloudflare Tunnel → http://curio:3000`）。不另建 Tunnel credential、不另起 `cloudflared` container；正式 route、hostname 與 credential 由 `/opt/personal-infra` 管理，不放在本 repo。

## Docker

建立 personal-vps 相容的 external network（本機第一次測試才需要）：

```bash
docker network create personal-infra_private
```

準備資料目錄：

```bash
mkdir -p data media backups
```

啟動：

```bash
docker compose up --build -d
```

Curio 不發布 host port，只透過 `personal-infra_private` 接受其他 container 的流量。Production image 在 build 時嵌入 `CURIO_RELEASE_REVISION` 與 canonical UTC `CURIO_BUILD_TIME`（`YYYY-MM-DDTHH:MM:SSZ`），並以 `com.panda.personal-infra.service`、`com.panda.personal-infra.healthz`、`com.panda.personal-infra.readyz`、`com.panda.personal-infra.version`、`com.panda.personal-infra.revision` labels 供 private-network status collector discovery。從同一 network 測試：

```bash
docker run --rm --network personal-infra_private oven/bun:1.3.5-alpine \
  bun -e "console.log(await (await fetch('http://curio:3000/healthz')).text())"
```

完整的隔離式 container smoke test：

```bash
bun run smoke:docker
```

## Backup 與還原

正式環境的每日備份與 restore rehearsal 見 [`docs/deployment-personal-vps.md`](docs/deployment-personal-vps.md) §4。本機手動備份要用 SQLite backup API 或 `VACUUM INTO`，不要只複製 `.db` 而漏掉 WAL：

```bash
sqlite3 data/curio.db "VACUUM INTO 'backups/curio-backup.db'"
```

還原前先停止 Curio，保留目前 database，再將已驗證的 backup 放回 `data/curio.db`。

## Troubleshooting

### `/data` 無法寫入

Container 以非 root 的 `bun` 使用者執行。若 bind mount 權限不符，先修正 host 目錄 owner；不要改成 privileged container。

### Compose 找不到 network

```text
network personal-infra_private declared as external, but could not be found
```

本機建立 network，或以 `CURIO_NETWORK` 指向已存在的 network。`personal-vps` 已存在 `personal-infra_private`。

### Migration checksum 錯誤

代表已執行的 SQL file 後來被修改。還原原 migration，並以新版本描述 schema 變更，不要直接改 database 中的 checksum。

### 沒有 Cloudflare token

Curio 本身不需要 Cloudflare token。Tunnel 由 `personal-infra` 的既有 `cloudflared-services` 管理。

更多開發規則見 [`CONTRIBUTING.md`](./CONTRIBUTING.md)。
