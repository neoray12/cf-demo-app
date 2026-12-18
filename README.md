# CF Demo App

CF Demo App 是一個跑在 Cloudflare Workers 上的 Next.js（OpenNext）Demo 平台，用來展示 Cloudflare 開發者平台與 AI 產品的實際用法：主畫面是串接 AI Gateway / Workers AI / Auto Router 的 AI 聊天機器人，可連 MCP server、在 Sandbox 容器或 Dynamic Worker 裡執行程式、用 AI Search 做 RAG，並附帶網站爬蟲（Browser Rendering）、R2 Log 瀏覽器、Clef 決策模型 Playground、Agents Tracing Demo、MCP 卡控（Gateway + DLP）、Human-in-the-loop 審批與 OpenClaw 多租戶 Sandbox 等子頁面。詳細需求與實測紀錄見 `agents.md` 與 `docs/superpowers/`。

## 主要功能

- **AI 聊天（`/`）**：Vercel AI SDK `streamText` + HTTP `/api/chat`（NDJSON 串流），所有模型請求經 AI Gateway；支援 Workers AI、Anthropic、OpenAI 等模型與 Auto Router（`cf-auto`），顯示路由結果、token 用量與 trace waterfall；每位使用者可自訂 system prompt 與 Auto Router 候選模型
- **工具與 Harness**：AI Search 知識查詢（含以圖搜尋）、`executeJs`（Dynamic Workers / Worker Loader）、`executeCode`（`workers/chat-sandbox` 容器，Python / JavaScript，含出口管控與出口紀錄）
- **MCP 整合**：`@modelcontextprotocol/sdk` client 直接在 API route 連線，支援 OAuth 2.1 PKCE、KV token / tool cache；工具多或標記 `:agent` 時改由 MCP subagent 執行，可用 MCP Server Portal Code Mode
- **MCP 卡控 Demo（`/mcp-guardrails`）**：Gateway HTTP 規則 + DLP 攔截 MCP tool call，前端以攔截卡片呈現
- **Human-in-the-loop 審批**：subagent 呼叫寫入工具時建立審批，交給 `workers/approval-workflow`（Cloudflare Workflows）寄信並等待核准 / 拒絕（支援回信審批），審批頁在 `/approvals/[id]`
- **對話歷史與 Tracing**：D1 存對話 / turn 索引、R2 存完整 turn 紀錄
- **Agents Demo（`/agents/[agentId]`）**：知識庫（AI Search + R2，可上傳文件 / 匯入網站）、Cloudflare 文件專家、資安情資（Radar API）三個 agent，即時 trace 面板
- **網站爬蟲（`/crawler`）**：Browser Rendering REST API 各端點（content、screenshot、pdf、markdown、snapshot、scrape、json、links、crawl），結果可存入 R2 供 RAG 索引
- **Log 瀏覽器（`/logs`）**：瀏覽帳號內 R2 bucket（Logpush `.gz` 解壓、JSON/NDJSON 美化、AI Gateway 加密 log 解密）
- **Clef Playground（`/clef`）**：並行呼叫 `@cf/cloudflare/clef` 系列決策模型，含 Demo 與進階分頁
- **OpenClaw（`/openclaw/*`）**：透過 `workers/openclaw-sandbox` 建立 / 管理多租戶 OpenClaw 容器實例與管理統計
- **登入**：帳號來自 secret `LOGIN_USERS`，Turnstile 驗證，HMAC 簽章 cookie；可選擇以 Cloudflare Access JWT 識別使用者
- **介面**：繁體中文 / 英文（i18next）、Dark Mode、RWD Sidebar

## 架構 / 技術棧

- **框架**：Next.js 15（App Router）+ React 19，透過 `@opennextjs/cloudflare` 部署到 Workers
- **UI**：Tailwind CSS 4、shadcn / Radix UI、lucide-react、recharts、react-markdown
- **AI**：Vercel AI SDK v6（`ai`、`@ai-sdk/openai`）、`agents`（Agents tracing）、`@modelcontextprotocol/sdk`
- **Cloudflare 產品**：Workers（`[placement]` 固定在 `aws:ap-northeast-1`）、Workers AI、AI Gateway（含 Auto Router）、AI Search（AutoRAG）、R2、KV、D1、Dynamic Workers（Worker Loader）、Browser Rendering、Containers / Sandbox SDK、Durable Objects、Workflows、Email Sending / Email Routing、Turnstile、Access（選用）、Workers Observability / Traces
- **測試**：Vitest（單元測試在 `src/lib/**/*.test.ts`，OpenClaw E2E 在 `tests/openclaw/`）

| Worker | 位置 | 說明 |
|--------|------|------|
| `cf-demo-app` | 根目錄 | 主 App（Next.js / OpenNext） |
| `cf-chat-sandbox` | `workers/chat-sandbox/` | 聊天程式執行用 Sandbox 容器（Hono），含 idle reaper cron 與出口管控 |
| `cf-openclaw-sandbox` | `workers/openclaw-sandbox/` | OpenClaw 多租戶容器，R2 備份、Browser Rendering CDP |
| `cf-approval-workflow` | `workers/approval-workflow/` | 審批 Workflow、寄信與回信處理 |

## 目錄結構

```
src/
  app/(dashboard)/        各功能頁路由（chat、crawler、logs、clef、agents、openclaw、mcp-guardrails）
  app/api/                API routes（chat、mcp、agents、crawler、browser-rendering、logs、clef、approvals、auth、openclaw）
  app/pages/              頁面主元件
  app/components/         聊天、trace、sidebar 等元件
  lib/                    核心邏輯（chat-tools、tool-policy、mcp-*、approvals、sandbox-egress、auth …）
  lib/agents/             Agents Demo runtime、模型、tracing、工具
  i18n/                   zh-TW / en 字串
  middleware.ts
workers/                  三個附屬 Worker（見上表）
migrations/chat-history/  D1 migration
scripts/seed-kb/          知識庫範例文件與上傳腳本
tests/openclaw/           OpenClaw E2E 測試
docs/superpowers/         設計 spec 與實作計畫
agents.md                 專案需求、規範與實測紀錄
wrangler.toml / wrangler.dev.toml / open-next.config.ts
```

## 本機開發與部署

```bash
npm install
npm run dev            # next dev --turbopack（http://localhost:3000）
npm run preview        # opennextjs-cloudflare build && preview（正式 build 在本機跑）
npm test               # vitest 單元測試
npm run test:e2e       # OpenClaw E2E（tests/openclaw）
npm run cf-typegen     # wrangler types → env.d.ts
```

- `npm run deploy`（`opennextjs-cloudflare build && deploy`）存在，但依 `agents.md` 的規範，主 App **只透過 git push 觸發 CI/CD 部署**，不要在本機直接 deploy
- `workers/chat-sandbox`、`workers/openclaw-sandbox` 由 `.github/workflows/` 在對應目錄變更推到 `main` 時以 wrangler-action 部署
- chat-sandbox 本機開發：`cd workers/chat-sandbox && npm run dev`（`wrangler dev -c wrangler.dev.toml --port 8788`，需要 Docker）
- approval-workflow：`npx wrangler deploy -c workers/approval-workflow/wrangler.toml`（於 repo 根目錄）
- D1 migration：`migrations/chat-history/`（`HISTORY_DB`）

## 設定

**Bindings（`wrangler.toml`）**：`AI`、`ASSETS`、`KV`、`CRAWLER_BUCKET`（R2）、`HISTORY_DB`（D1）、`HISTORY_BUCKET`（R2）、`LOADER`（Worker Loader）

**Vars**：`CF_ACCOUNT_ID`、`AI_GATEWAY_ID`、`AUTORAG_NAME`、`KB_AI_SEARCH`、`KB_BUCKET_NAME`、`MCP_SERVER_URLS`、`AUTO_ROUTER_ALLOWED_PROVIDERS`、`AUTO_ROUTER_ALLOWED_MODELS`、`AGENTS_HEDGE_AFTER_MS`、`APPROVAL_WORKER_URL`、`ACCESS_TEAM_DOMAIN`、`ACCESS_AUD`

**Secrets（`wrangler secret put`；本機放 `.dev.vars`，不進版控）**：`CF_API_TOKEN`、`CF_AIG_TOKEN`、`R2_ACCESS_KEY_ID`、`R2_SECRET_ACCESS_KEY`、`TURNSTILE_SECRET_KEY`、`LOGIN_USERS`、`AUTH_SECRET`、`CHAT_SANDBOX_URL`、`CHAT_SANDBOX_SECRET`、`OPENCLAW_SANDBOX_URL`、`OPENCLAW_SANDBOX_SECRET`、`APPROVAL_SECRET`

**附屬 Worker**：
- chat-sandbox：binding `Sandbox`（DO / Container）、`KV`；var `SANDBOX_LOG_LEVEL`、`AVOID_COLOS`；secret `SANDBOX_API_SECRET`、`GITHUB_TOKEN`（選用）
- openclaw-sandbox：binding `Sandbox`、`BACKUP_BUCKET`（R2）、`BROWSER`；secret `SANDBOX_API_SECRET`、`ANTHROPIC_API_KEY` 或 `CLOUDFLARE_AI_GATEWAY_API_KEY` + `CF_AI_GATEWAY_ACCOUNT_ID` + `CF_AI_GATEWAY_GATEWAY_ID`
- approval-workflow：binding `APPROVAL_WORKFLOW`、`HISTORY_DB`、`APPROVAL_EMAIL`（send_email）；var `APP_URL`、`MAIL_FROM`、`APPROVER_EMAIL`、`REPLY_DOMAIN`；secret `APPROVAL_SECRET`（與主 App 相同）
