# CF Demo App - 專案需求與規範

## 帳號與環境

- **Cloudflare 帳號**: Neo-Cloudflare (`5efa272dc28e4e3933324c44165b6dbe`)
- **所有資源必須建立在此帳號下**
- **AI Gateway**: `nkcf-gateway-01`
  - URL: `https://gateway.ai.cloudflare.com/v1/5efa272dc28e4e3933324c44165b6dbe/nkcf-gateway-01`
  - OpenAI Compatible: `https://gateway.ai.cloudflare.com/v1/5efa272dc28e4e3933324c44165b6dbe/nkcf-gateway-01/compat/chat/completions`
  - Auth Token: 存在 `.dev.vars` 的 `CF_AIG_TOKEN`
- **R2 Bucket**: `cf-demo-crawler` (爬蟲資料存儲，供 AutoRAG 索引)
- **KV Namespace**: `SESSIONS` (`cd03af00eb9340a180014760028fbebd`)

## 功能需求

### 1. AI Agent (聊天機器人)
- 使用 **Vercel AI SDK**（`streamText` from `"ai"`）+ HTTP `/api/chat` 端點，**不使用** Cloudflare Agents SDK / WebSocket
- 透過 **AI Gateway** (`nkcf-gateway-01`) 路由所有 AI 請求（`cacheTtl: 3600`）
- 支援多個模型提供商：Workers AI、OpenAI、Anthropic、Perplexity
- 整合 **AI Search (AutoRAG)** 進行 RAG，查詢 R2 中已爬取的資料
- 聊天 UI 仿 ChatGPT 風格：串流回覆、Markdown 渲染、模型選擇器、建議卡片
- 預設模型：Auto Router（`cf-auto`，2026-10-27 起，`DEFAULT_MODEL_ID`）；Code Mode 對照在 Auto Router 時固定用 `COMPARISON_MODEL_ID`（Claude Haiku 5.5）。Anthropic 只保留 Sonnet 5.5 / Haiku 5.5；OpenAI 只保留 GPT-6.1 Sol（`gpt-6.1-sol`）/ GPT-6 Luna（`gpt-6-luna`）。Claude 5.5 不接受非預設的 `temperature`，不要在請求加上它

### 2. 網站爬蟲 (Browser Rendering)
- **Sidebar 子功能導航**：每個功能是獨立的子頁面，不使用 Tab
- 進入「網站爬蟲」後，先讓用戶輸入網址
- **必須包含所有 Browser Rendering REST API 端點**：
  - `/content` - 取得 HTML 原始碼
  - `/screenshot` - 擷取網頁截圖 (全頁/部分, WebP/PNG/JPEG)
  - `/pdf` - 將網頁轉為 PDF (A4/Letter, 直印/橫印)
  - `/markdown` - 將網頁轉為 Markdown
  - `/snapshot` - 同時取得 HTML 與截圖
  - `/scrape` - CSS 選取器提取特定元素
  - `/json` - AI 結構化資料提取
  - `/links` - 提取所有連結
  - `/crawl` - **整站爬取** (slash crawl，設定深度和頁面上限)
- 所有文字結果可存入 R2 供 RAG 使用
- REST API Base: `https://api.cloudflare.com/client/v4/accounts/5efa272dc28e4e3933324c44165b6dbe/browser-rendering/`
- 參考 `/Users/neokung/Desktop/CF-Demo/browser-rendering-demo` 的介接邏輯（已成功部署）

### 3. Log 瀏覽器
- 讀取帳號中所有 R2 bucket（透過 Cloudflare API）
- 樹狀結構導航：Bucket → Folder → File
- Logpush 的 `.gz` 檔案自動解壓
- JSON/NDJSON 美化顯示，可展開/摺疊
- AI Gateway 加密 logs 解密（private key 在瀏覽器端處理）
- 搜尋/過濾功能

### 4. 登入畫面
- 帳密在 Worker secret `LOGIN_USERS`（JSON `[{"email","name","password"}]`），程式碼內沒有帳號；帳號欄可輸入 email 或 `@` 前段，另有 Turnstile
- 登入成功發 httpOnly、HMAC 簽章的 `cf_demo_user` cookie（30 天，密鑰 `AUTH_SECRET`，沒設退回 `CHAT_SANDBOX_SECRET`）；`GET /api/auth/me`、`POST /api/auth/logout`
- Dashboard layout 以 `/api/auth/me` 判斷登入，localStorage `cf-demo-user` 只是顯示快取
- Cloudflare Access：`[vars] ACCESS_TEAM_DOMAIN` + `ACCESS_AUD` 都設定時，`Cf-Access-Jwt-Assertion` 驗證通過即視為登入（優先於 cookie）；目前網站沒有 Access，兩個值為空
- 本地 `.dev.vars` 有一組產生的測試帳號（neo@cloudflare.com，密碼與正式環境不同）。正式的 Turnstile widget 不允許 `localhost`，所以 `next dev`（`NODE_ENV=development`）時登入頁用 Cloudflare 官方測試 sitekey、`/api/auth/login` 在 localhost 用測試 secret（一律通過，畫面顯示「For testing only」；`src/lib/turnstile.ts`）。`opennextjs-cloudflare preview` 是正式 build，仍用正式 key

### 5. MCP (Model Context Protocol) 整合

- **架構**：無 Durable Objects，使用 `@modelcontextprotocol/sdk` Client 直接在 API route 中連線
- **OAuth 2.1 PKCE 流程**：前端 popup 處理，token 存入 KV，postMessage 通知父視窗
- **Token 儲存**：KV key `mcp-token:{sessionId}:{serverId}`
- **Tool cache**：KV key `mcp-tools:{sessionId}:{serverId}`，TTL 1 小時（`MCP_TOOL_CACHE_TTL`，`src/lib/mcp-auth.ts`；2026-11-02 從 5 分鐘延長：沒命中時 subagent 第一次呼叫模型前要多等 3–9 秒）
- **MCP_SERVER_URLS 格式**：
  - 公開 server：`id=url`（例如 `cf-docs=https://docs.mcp.cloudflare.com/mcp`）
  - OAuth server：`id=url:oauth`（例如 `cf-radar=https://radar.mcp.cloudflare.com/mcp:oauth`）
  - 旗標可任意順序疊加：`:agent`（一律交給 subagent）、`:codemode`（開發者選用 Portal Code Mode，連線時自動加 `?codemode=search_and_execute`）
- **已設定的 servers**：
  - `cf-docs` — Cloudflare Docs（公開）
  - `cf-observability` — Workers Observability（OAuth）
  - `cf-radar` — Radar（OAuth）
  - `saas` — SAP & Salesforce，走 MCP Server Portal「SaaS MCP Portal」`https://saasmcp.neokung.work/mcp`（OAuth，Access policy「Allow Neo Azure AD & MFA」），設定為 `:oauth:agent:codemode`：一律由 `saas-agent` subagent 執行，且用 Portal Code Mode。**只有這一張 SAP & Salesforce 卡片**（舊的 `saas-cm` 已合併）
    - **不要直連** `sap-mcp` / `salesforce-mcp.neokung.work` 或 `*.workers.dev`：Gateway 路由、DLP 與 Portal logs 只對經過 Portal 的流量生效
    - Portal 內的 server 是 `sap-mcp` / `salesforce-mcp`（AI Controls，auth_type **oauth**、Require user auth），upstream 為 Access 保護的 `sap-mcp.neokung.work/mcp`、`salesforce-mcp.neokung.work/mcp`；Access 本身就是 OAuth authorization server，Worker 驗 Access JWT
    - **不要**把 `*.workers.dev`（`sap-s4-hana-mcp` / `salesforce-crm-mcp`，unauthenticated）放進 Portal：Worker 讓 `initialize`/`tools/list` 免驗證（同步會成功），但 `tools/call` 一定要 Access JWT → 401 → Portal 回 `needsReauth`，模型會一直叫 `portal_toggle_servers`
    - Portal 工具名稱會加 server ID 前綴 `{server_id}_{tool}`，所以 tool key 形如 `tool_saas_sap-mcp_sap_list_customers`（需 ≤ 64 字元）；Gateway HTTP 政策要比對 **upstream** host（`sap-mcp.neokung.work` / `salesforce-mcp.neokung.work`），不是 Portal 網址
    - `neokung.work` 有 Zone Hold（含子網域）：在 hold 生效期間建立 Portal，custom hostname 建不起來，會回 **1014**。要重建 Portal 前先暫時解除 hold

  - Portal Code Mode（`:codemode`）：Portal 只提供 `portal_codemode_search` / `portal_codemode_execute`，模型寫 JS 在 Portal 端的 Dynamic Worker 一次呼叫多個工具。Gateway 在 Code Mode 下擋掉的工具呼叫包在 execute 結果裡，不一定會出現 🛡 攔截卡片
    - Portal Code Mode 的 search 不是語意搜尋：模型自己寫 JS 過濾 `codemode.tools()`，常猜錯名稱。subagent 在 Code Mode 時先用 `portal_codemode_search` 抓一次工具清單（`serverCatalogPrompt`，KV `mcp-catalog:v2:{sessionId}:{serverId}`，TTL 1 小時），把 `codemode.<name>({ 參數, 選填? })` 清單（參數名取自 `inputSchema`）放進 subagent 的 system prompt（`src/lib/portal-catalog.ts`）。提示同時要求：不用再呼叫 `portal_codemode_search`；一次 execute 做完（`Promise.all` 並行查明細、在程式裡算好），只 return 最終結果、不 return 原始 records；並說明兩種回傳形狀——Salesforce 是物件，SAP 是 MCP 文字陣列 `[{ type: 'text', text }]`（一行一筆，要先 join 再用 regex 解析）。2026-10-25 實測：沒有參數名時模型每次都先 search（多約 4k tokens），不知道 SAP 是文字時第一個腳本必失敗、要多跑 1–2 次 execute
    - Salesforce MCP worker 回傳 `structuredContent`（`{ summary, totalSize, records }` / `{ summary, record }`，同一份 JSON 也放在 text）；App 端 MCP 工具結果優先回傳 structuredContent，Code Mode 腳本可直接計算。Portal 的工具說明來自**管理員授權的背景同步**（約 2 小時一次），worker 改了說明後要在 Dashboard 對 `salesforce-mcp` 重新授權 / Sync，否則 search 看到的是舊說明

#### MCP 相關檔案

| 檔案 | 說明 |
|------|------|
| `src/lib/mcp-auth.ts` | PKCE 生成、OAuth metadata discovery、token exchange、KV key helpers |
| `src/lib/mcp-client.ts` | MCP Client wrapper，`connectAndListTools()`、`callMcpTool()` |
| `src/app/api/mcp/servers/route.ts` | 回傳所有 server 清單及 auth 狀態 |
| `src/app/api/mcp/auth/start/route.ts` | 啟動 OAuth 流程（PKCE + dynamic client registration） |
| `src/app/api/mcp/auth/callback/route.ts` | OAuth callback，exchange code，存入 KV |
| `src/app/api/mcp/connect/route.ts` | 連線 server，discover tools，cache 到 KV |
| `src/app/api/mcp/tools/route.ts` | 彙總所有已連線 server 的工具 |
| `src/app/api/mcp/call/route.ts` | 執行指定 MCP tool |
| `src/app/api/mcp/disconnect/route.ts` | 刪除 KV token 和 tool cache |
| `src/app/components/chat/mcp-panel.tsx` | MCP 面板 UI（OAuth 認證、連線、展開工具詳情） |
| `src/app/components/icons/mcp-icon.tsx` | MCP 官方 logo SVG 元件 |

#### Chat API 整合
- `/api/chat` 接受 `mcpServers: string[]` 參數
- 工具清單由 Harness 決定（`resolveToolPolicy()`，`src/lib/tool-policy.ts`），**沒有**「工具」或「Code Mode」開關：模型支援 tool calling 就帶核心工具；已連線 MCP server 工具數 ≤ `MCP_DIRECT_MAX`（8）直接給主模型，超過或帶 `:agent` 就只給一個委派工具 `ask_<serverId>`，由 subagent（`src/lib/mcp-subagent.ts`，重用 agents runtime 的 `runSubagent`，同一個模型）在獨立 context 執行該 server 的工具
- `listServerTools()` / `mcpToolsToAiTools()`（`src/lib/chat-tools.ts`）從 KV cache（Code Mode 版本 key 加 `#codemode`）或即時連線取得工具，轉換為 Vercel AI SDK tool 格式
- Tool key 格式：`tool_{serverId}_{toolName}`（例如 `tool_cf-docs_search_cloudflare_documentation`）
- App 端自己的 Code Mode（`codemode` 包裝工具、`/api/codemode-exec`、`SELF` binding）已移除（2026-10-25）；`executeJs` 的 `normalizeCode` 搬到 `src/lib/js-normalize.ts`

### 6. Birthday Week 2026 功能

全部走 REST API + `CF_API_TOKEN`（不依賴 `env.AI` binding，本地 `npm run dev` 可測），並經過 `nkcf-gateway-01`。

- **Web Search 已移除**（2026-10-25）：Cloudflare Web Search API 需要 AI Gateway credits 或 BYOK，帳號沒有 credit，`webSearch` 工具、供應商選單與相關範例都已刪除。要恢復可從 git 歷史找 `buildWebSearchTool`
- **Clef Playground**（`/clef`）：`/api/clef` 並行呼叫 `@cf/cloudflare/clef`（27B，$0.24/M，64K）、`clef-flash`（9B，$0.038/M，**24K**）、`clef-omni`（30B MoE，$0.15/M，64K，支援 `audio`/`videos`），走 `gateway.ai.cloudflare.com/.../workers-ai/@cf/cloudflare/{model}`（帶 `cf-aig-skip-cache` 以免快取扭曲延遲比較），失敗退回 `/ai/run`。音訊/影片只送給 Clef-omni，其他模型回傳 `ignoredMedia`。Clef 是決策模型（noul/choice/score 機率），不產生文字，所以不放進模型選單
- **Clef 頁面分兩個分頁**（2026-10-30）：預設「Demo」只講一個故事——① 6 個精選情境（`FEATURED_PRESETS`，`src/lib/clef-demo.ts`）② 唯讀顯示素材、State 與白話問題 ③ 每題一個大數字，加上一條門檻滑桿把指定是非題的機率轉成動作（`Preset.demo`：`tagline`、`question`、`threshold`、`pass`、`fail`，雙語，在 `clef-presets.ts`）。模型依情境自動選（有音訊 / 影片用 Clef-omni，其他用 Clef，`demoModel()`）。「自訂與 API（進階）」是原本的完整編輯器，兩個分頁共用同一份 state；Demo 的「比較三個模型」會切到進階並一次跑多個模型。進階分頁的結果是每個模型一張全寬卡片、由上到下排列，卡片內的問題左右兩欄
- **Clef 範例素材**：`public/clef-samples/`（來源與授權見 `CREDITS.md`；圖片/影片取自 Wikimedia Commons CC BY-SA / CC0，音訊為 macOS 台灣國語 TTS 合成的虛構劇本，詐騙簡訊截圖為自製）。情境與素材清單在 `src/app/pages/clef-presets.ts`（雙語），點情境會自動載入對應素材；音訊/影片情境只跑 Clef-omni。**帶圖片/音訊/影片的請求一律直接打 REST、不經 AI Gateway**——實測 Gateway 對大型 base64 body 會多花 20–35 秒（關 log 仍約 7 秒），Workers AI 本身不到 1.5 秒
- **Sandbox / Dynamic Worker 穩定性**（2026-10 實測後的修正）：
  - `max_instances` 曾被 5 個「存活數天到數月、沒有依 `sleepAfter` 休眠」的 container 佔滿，新 session 全部卡住直到逾時。現在 `workers/chat-sandbox` 每次請求會在 KV 記錄最後使用時間，cron 每 5 分鐘把閒置超過 25 分鐘的 sandbox `destroy()`（`reapIdleSandboxes`），並一次性清掉先前遺留的 `LEGACY_SANDBOX_IDS`；`max_instances` 提高到 10。2026-10-30 instance type 從 `lite`（1/16 vCPU、256 MiB）改成 `standard-1`（1/2 vCPU、4 GiB）：純 Python 迴圈在 lite 上比本機慢約 22 倍（「JS vs Python 效能對決」範例 Python 跑了 48 秒，逼近 App 的 55 秒逾時）。另外 Worker 給 `runCode` 的 30 秒 `timeout` 實際沒有中斷執行
  - `/api/chat` 一開始就用 `ctx.waitUntil(warmSandbox())` 呼叫 sandbox 的 `/api/warmup` 預先開機，冷啟動與模型思考時間重疊；工具逾時 55s、串流 idle 90s（工具逾時必須小於 idle 視窗）；colo 重擲上限 3→2
  - `executeJs`（`normalizeCode`）改用括號配對判斷程式形狀：以 `function fib(){}` 宣告開頭、後面接 `console.log(...)` 的腳本以前會被當成函式運算式包起來而 SyntaxError（"Unexpected identifier 'console'"），幾乎每個 DW 範例前 1–2 次都失敗
  - **Workers 裡量不到計算時間**（2026-11-03 在正式環境用暫時 Worker 實測）：Spectre 防護讓 `Date.now()` / `performance.now()` 在計算時不前進，而且不只程式內——外層 Worker 在呼叫 Dynamic Worker 前後取時間（5–18 ms）、事後再讀一次 KV、甚至前後各打一次 `cloudflare.com/cdn-cgi/trace` 比對伺服器 `ts`，都只量到幾毫秒，實際計算約 200–500 ms。所以 `executeJs` 不再回傳 `executionMs`（改回 `timing` 說明文字，要模型不要用程式內計時或估算）。卡片上的「工具耗時」= agent 從發出工具呼叫到拿到結果的時間：Dynamic Worker 用瀏覽器時鐘量 `tool-call` → `tool-result` 兩個串流事件的間隔（`ToolCallInfo.clientMs`，伺服器到瀏覽器的延遲會抵消；只有當下的對話有，歷史紀錄沒有）；Sandbox 由 App 在呼叫前後量（呼叫 sandbox 是 I/O，時鐘是真的），工具結果帶 `timing: { totalMs, execMs, overheadMs }`，`execMs` 是 `wrapSandboxJs` 在容器裡量的腳本本身時間（印一行 `__CF_EXEC_MS__=` 標記、`splitExecMarker` 從 stdout 取出），只有 JavaScript 有，卡片拆成「工具耗時 / 執行 / 其他開銷」。Dynamic Worker 的計時改用 `executeJs` 自己在呼叫前後送出的 `tool-exec {toolCallId, phase: start|end}` 事件（`buildToolSet` 的 `onExec`），瀏覽器量這兩個事件的間隔；沒有這兩個事件時才退回 `tool-call` → `tool-result`（2026-11-03 正式環境用後者量到空程式 788 ms、計算 807 ms，只差 19 ms，不可信）。回答下方的「程式執行耗時對照」表（`CodeTimingTable`，邏輯在 `src/lib/code-timing.ts`）把這一輪所有 `executeJs` / `executeCode` 的卡片數字放在一起：程式 ≤ 60 字的 Dynamic Worker 執行算空程式基準，其他 Dynamic Worker 列的執行 ≈ 工具耗時 − 基準、開銷 ≈ 基準（標 ≈），最後一行寫 Sandbox 比 Dynamic Worker 多 / 少多少 ms、幾倍、執行與開銷各差多少。模型看不到 Dynamic Worker 的耗時，所以範例題目要它不要自己列耗時表。正式環境實測串流的 `tool-call` 會在計算前送到用戶端（重算 171–365 ms、輕量 0–8 ms）。本地 workerd / `next dev` 的時鐘不會凍結，看不出這個問題；`getPlatformProxy` 不支援 `worker_loaders`，所以 `next dev` 沒有 `executeJs`
  - `executeCode` 有 `language: "python" | "javascript"`（預設 python），javascript 在容器的 Node.js 執行（`sandbox.runCode`）。Sandbox 的 JS executor 每個 session 共用同一個 `node:vm` context（同一段程式跑第二次就 `Identifier 't0' has already been declared`），而且沒有 `performance` → `wrapSandboxJs()`（`src/lib/js-normalize.ts`）把程式包進自己的 async 範圍、從 `perf_hooks` 提供 `performance`、印出 return 的值。「Dynamic Worker vs Sandbox 效能對決」與「isolate vs 容器對決」範例兩邊都跑 JavaScript
  - 預設模型改為 `claude-haiku-4-5`，2026-10-14 再換成 `claude-haiku-5-5`（Sandbox/DW 範例實測 6–10 秒；GLM 5.3 因推理過程不串流，同樣範例要 12–88 秒且變異大；gpt-oss-120b 約 8–20 秒，是不想用外部 provider 時的替代）
  - sandbox worker 的 `resolveSandboxId` 做 single-flight，app 端工具呼叫會等同 session 進行中的 warmup，避免兩邊同時 probe/re-roll 互相銷毀 container
  - warmup 只在提示詞像是需要 sandbox（`SANDBOX_HINT`）或有附件時才觸發，並順便暖起 Python interpreter；`/api/warmup` 會記錄各階段耗時
  - 聊天訊息改用有序 `parts`（文字/推理/工具依實際發生順序顯示）；等待中顯示計時，工具執行中顯示秒數
- **Sandbox 出口管控**（2026-10-27，投影片第 43–44 張）：`workers/chat-sandbox` 的 `Sandbox` 改成 `class Sandbox extends BaseSandbox { interceptHttps = true; enableInternet = false }`（**class 名稱仍是 `Sandbox`**，DO binding / migrations 不變），並 export SDK 的 `ContainerProxy`（出口攔截必要）。container 裡所有 HTTP(S) 都進 `Sandbox.outbound` → `handleEgress()`（政策與處理都在 `src/lib/sandbox-egress.ts`，App 與 Worker 共用、有單元測試）。預設拒絕：

  | Host | 動作 |
  |------|------|
  | `api.github.com` | 允許；**只有 HTTPS** 在出口補 `Authorization: Bearer ${GITHUB_TOKEN}`（覆蓋程式自己帶的）。沒設 secret 時照樣放行、記成 `allowed` |
  | `github.com`、`raw.githubusercontent.com`、`objects.githubusercontent.com`、`pypi.org`、`files.pythonhosted.org` | 允許（不補 token） |
  | `https://cloudflare.com/cdn-cgi/trace`（完整網址、無 query） | 放行但不記錄：Worker 自己的 colo 探測（placement / telemetry） |
  | 其他 | `403 text/plain`：`Blocked by sandbox egress policy: {host}` |

  - 白名單 host 只允許讀取（GET / HEAD；`github.com` 另外允許 `POST …/git-upload-pack` 讓 `git clone` 能用），其他方法一律擋下——否則 `git push` 到攻擊者 repo、`POST /gists` 都能把資料帶出去。轉送前一律刪掉程式自己帶的 `Authorization` / `Proxy-Authorization` / `Cookie`（不能用自己帶的帳號）
  - 政策是常數 `EGRESS_ALLOWLIST`（支援 `*.example.com`，錨定結尾），模型與使用者都改不了。token 只在 Worker（secret `GITHUB_TOKEN`），container 的環境變數、檔案、參數都沒有；system prompt 的 sandbox 段落告訴模型「呼叫 api.github.com 不需要也拿不到 token」
  - 紀錄 `EgressEvent = { at, method, host, path, action: allowed|injected|blocked, status? }`：path 去 query、截 120 字，**不記 header / body**。存在該 sandbox DO 自己的 storage（key `egress-log`，最多 50 筆，RPC `recordEgress` / `egressSince`）——**沒用 KV**：KV 同一個 key 約每秒只能寫 1 次，pip 一次下載多檔或連續兩個 GitHub 呼叫就會 429 掉紀錄。`ctx.containerId` 就是 DO id（`@cloudflare/containers` 的 `ctx.id.toString()`），handler 用 `idFromString(ctx.containerId)`，`/api/execute` 用 `idFromName(resolvedId)`（`getSandbox` 也是 `idFromName`，ID 本來就是小寫）
  - `/api/execute` 回傳執行期間（`at >= 開始時間`）的 `egress`；`executeCode` 工具結果原樣帶上，工具卡片畫「出口紀錄」（`src/app/components/chat/egress-log.tsx`：允許灰、🔑 補上憑證綠、🛡 擋下紅）。記錄失敗只 `console.error`，不影響請求
  - CA：`interceptHttps` 會用每次開機產生的 CA 重簽 HTTPS；SDK 設 `SANDBOX_INTERCEPT_HTTPS=1`，runtime 把 CA 加進系統 bundle。Dockerfile 把 `SSL_CERT_FILE` / `REQUESTS_CA_BUNDLE` / `PIP_CERT` / `CURL_CA_BUNDLE` 指到 `/etc/ssl/certs/ca-certificates.crt`、`NODE_EXTRA_CA_CERTS` 指到 `/etc/cloudflare/certs/cloudflare-containers-ca.crt`（requests / pip 預設用自己的 certifi）。**尚未在 container 內實測**（實作時本機沒有 Docker）；若 Python 出現 `CERTIFICATE_VERIFY_FAILED`，先檢查這裡
  - 版本：`@cloudflare/sandbox` 0.8.9 → **0.12.14**、image `cloudflare/sandbox:0.12.14-python`（兩者必須同版本）；chat-sandbox 的 wrangler 4.81 → 4.153。沒升 1.0：Docker Hub 沒有 `1.0.x-python`，而且 1.0 是另一套 API（要另做 migration）。0.11 起 preview URL 在 container 重啟後回 410，直到再 `exposePort`（`/api/preview` 每次都重新 expose，不受影響）
  - 首頁 Sandbox 類別新增三題（`chat.sandboxSuggestions.{githubToken,exfil,pipInstall}`）：GitHub API（有 token 時 `/rate_limit` 的 limit 是 5000、環境變數找不到 token）、POST 到 `exfil.example.net`（🛡 擋下）、pip 安裝 `python-slugify`
  - **上線步驟**（使用者決定時間；部署 chat-sandbox 會重建 container image，進行中的 sandbox 會被換掉）：
    1. 建 GitHub fine-grained PAT：Public repositories（read-only），不需要其他權限
    2. `npx wrangler secret put GITHUB_TOKEN -c workers/chat-sandbox/wrangler.toml`
    3. `cd workers/chat-sandbox && npm ci && npx wrangler deploy`（chat-sandbox 不走 CI）
    4. 本地：`workers/chat-sandbox/.dev.vars` 可加 `GITHUB_TOKEN`；`npx wrangler dev -c wrangler.dev.toml --port 8788`（需要 Docker）
- **介面語言**：預設繁體中文（不偵測瀏覽器語言），只記住使用者手動切換的語言，localStorage key `cf-demo-lang-v2`
- **Auto Router**：模型 `cf-auto`（provider `auto` → compat `cloudflare/auto`），送 `cf-aig-session-id`（session cookie + conversationId）與 `cf-aig-allowed-providers`（`[vars] AUTO_ROUTER_ALLOWED_PROVIDERS`，只列 gateway 有金鑰/額度的 provider）。回應 header `cf-aig-routed-model` 以 NDJSON `routed-model` 事件推給前端顯示 badge
- **AI Search 多模態**：instance `cf-demo-ai-search-mm`（嵌入 `@cf/qwen/qwen3-vl-embedding-2b`、`use_ocr: true`，R2 `cf-demo-crawler`），舊的 `cf-demo-ai-search` 保留作 fallback。`searchKnowledge` 改用 `/ai-search/namespaces/default/instances/{name}/search`；有貼圖時另外註冊 `searchKnowledgeByImage`（圖片不放進 `ToolSetConfig`，以免撐大 Code Mode token）

| 檔案 | 說明 |
|------|------|
| `src/lib/chat-tools.ts` | `aiSearchQuery`、`buildSearchKnowledgeByImageTool` |
| `src/app/api/clef/route.ts` | Clef / Clef-flash 並行呼叫、schema 驗證 |
| `src/app/pages/clef-playground.tsx` | Playground UI（預設情境、問題建構器、機率視覺化） |
| `src/app/(dashboard)/clef/page.tsx` | `/clef` 路由 |

### 7. MCP 卡控 Demo（Gateway + DLP 對 MCP tool call 卡控）

設計與實測紀錄：`docs/superpowers/specs/2026-10-13-mcp-guardrails-design.md`。

- 四條 Gateway HTTP 規則（名稱前綴 `MCP Demo:`，**預設停用、由簡報者在 Dashboard 開關**，App 不呼叫管理 API）都比對 upstream host `salesforce-mcp.neokung.work` + 自訂 DLP profile + `http.body_phase`：
  1. 工具層級：`sf_(create|update)_*` 寫入工具（upload）— rule `4c6f7183-708e-4fb8-abc3-3f3e18f75eaf`
  2. 動作層級：`"stage":"Closed…"` 結案商機（upload）— rule `e50d7a14-ae32-4b57-9911-ad63394a6c7f`；demo 商機 `006hg000001fNCzAAM`「MCP Demo 商機 (Spike)」
  3. 參數層級：SOQL `FROM Contact(s)/User(s)`（upload）— rule `5e050c10-4b80-4352-b691-79f36730d759`
  4. 回應 DLP：工具回應含 Email（download）— rule `0b3b9c32-c2dd-4318-8467-9388df53dfee`
- **Salesforce MCP worker 必須 `enableJsonResponse: true`**：Gateway DLP 不掃 SSE（`text/event-stream`）回應，否則場景 4 無效
- 被擋時 MCP client 收到：request 方向 `McpError -30403`（`data.rule_id` / `request_id`）；response 方向 `McpError -32603 Internal Error`（無 rule ID，只在 `saas` Portal 上解讀為「可能被攔截」）。`classifyMcpError()` 把它轉成 `{ blocked: true, … }` 工具結果，前端畫 🛡 卡片，system prompt 要求模型不要重試或繞過
- DLP regex 限制：Rust regex、無 lookaround、不能有無上限量詞（`+`/`*` 會回 3305）；word_list 每帳號只能 1 個（已被 SAP 規則使用）
- 規則啟用約 11 秒、停用約 30 秒生效
- 首頁建議改為可展開類別（含「MCP 卡控示範」）；聊天訊息下方顯示處理過程（見第 10 節）
- **範例卡片一律只填入輸入框、不直接送出**（2026-10-30，首頁與 Agents 頁都是）：`suggestionAction()` 在 `edit !== false` 時回 `edit`，送出時 `sendInput` 帶 `edit: false` 再判斷一次，所以卡片的 MCP server、Code Mode 對照（`experiment`）等選項在使用者改過文字後仍然套用；MCP 沒連線時照舊先開 MCP 面板

| 檔案 | 說明 |
|------|------|
| `src/lib/mcp-guardrails.ts` | 場景資料、rule ID、`classifyMcpError`、`gatewayRuleUrl` |
| `src/lib/chat-timeline.ts` | 串流事件 → 處理過程步驟 |
| `src/app/components/chat/suggestion-categories.tsx` | 首頁可展開類別 |
| `src/app/components/chat/process-timeline.tsx` / `gateway-block-card.tsx` | 時間軸、攔截卡片 |
| `src/app/pages/mcp-guardrails.tsx` | `/mcp-guardrails` 政策說明頁 |

### 8. Agents Demo（通用型 Agent + Agent Tracing）

設計：`docs/superpowers/specs/2026-10-23-agents-tracing-demo-design.md`；計畫：`docs/superpowers/plans/2026-10-23-agents-tracing.md`；裁決紀錄：`.superpowers/sdd/2026-10-23-agents-tracing/progress.md`（R1–R32）。

同樣走 Vercel AI SDK v6 `streamText` + HTTP（不是 Agents SDK / Durable Objects），模型經 `nkcf-gateway-01` compat 呼叫 Workers AI（帶 `cf-aig-skip-cache: true`，延遲數字不被快取扭曲）。每次執行以 NDJSON 串流 span 事件（`src/lib/agents/trace-events.ts`），右側 Trace 面板即時畫 waterfall；同一組 span 也透過 Cloudflare Agents tracing 送到 Dashboard 的 Agents 分頁（`https://dash.cloudflare.com/5efa272dc28e4e3933324c44165b6dbe/agents`，官方文件連結格式為 `dash.cloudflare.com/?to=/:account/agents`；聊天頁的「在 Cloudflare 查看 Trace」按鈕即指向此處，常數 `AGENTS_DASHBOARD_URL` 在 `src/lib/agents/catalog.ts`）。

- **三個 Agent**（路由 `/agents/{agentId}`，sidebar「Agents ▸」）：

  | agentId | 模式 | 資料源 | Trace 形狀 |
  |---------|------|--------|-----------|
  | `knowledge-base`（企業知識庫） | RAG + 引用驗證 | AI Search instance `cf-demo-kb`（R2 bucket `cf-demo-kb`，資料夾 = 工作區） | `kb-agent` → 預先 `search_kb`（t=0）→〔`default` 工作區：`calc_*` 計算工具〕→ 答案（必要時再查一次）→ subagent `grounding-checker` |
  | `cloudflare-docs`（Cloudflare 文件專家） | Orchestrator + 並行研究 | Cloudflare Docs MCP（`search_docs`，每次搜尋各自一個無狀態請求 + KV 快取 1 h）＋ Browser Rendering `/markdown`（`read_doc_page`，僅 `developers.cloudflare.com`） | `docs-agent` → 預先 `translate_query` → `search_docs` → `rerank_results`（t=0）→ `research` → 並行 `docs-researcher` ×2–3（各自〔中文才 `translate_query`〕→ `search_docs` → `rerank_results` → 一次摘要）／或 `overview` |
  | `threat-intel`（資安情資） | 多位分析師並行 | Cloudflare Radar API（白名單工具、KV 快取 10 分鐘、span 屬性 `cache.hit`） | `threat-intel-agent` → `dispatch`（純程式關鍵字規則）→ 並行 Radar `prefetch` ＋ `brief` → `attack-analyst` / `network-analyst` / `bot-analyst` → root 一次模型呼叫 |

- **API**：`POST /api/agents/{agentId}`（NDJSON；body `messages`、`model`、`conversationId`、`workspace`、`storeContent`）。輸入上限：≤ 20 則訊息、每則 ≤ 8000 字、合計 ≤ 32000 字、role 只能 user/assistant 且最後一則是 user、`conversationId` ≤ 100 字且符合 `[\w-]+`，違反回 400。知識庫：`/api/agents/kb/{docs,upload,upload/presign,upload/complete,import-site,status}`。
- **知識庫**：`default/` 是唯讀範例工作區（虛構「雲朵科技」8 份文件，來源 `scripts/seed-kb/`，API 寫入回 `agents.kb.errors.readOnlyWorkspace`）；使用者工作區 `ws-xxxxxxxx/`（id 存 localStorage）。R29 上限語意：每工作區 20 檔只計頂層上傳（不含 `site/`），單檔 ≤ 10 MB；匯入網站每次 ≤ 30 頁，存到 `{ws}/site/{hostSlug}/{slug}.md`（重匯同一 host 只覆蓋該 host），import job 綁定工作區（KV `kb-import:{jobId}`，TTL 1 h），完成後重複查詢為冪等。
  - **上傳走 presigned URL 直傳 R2**（2026-10）：production 的 zone WAF（managed/OWASP body inspection）會對含二進位 stream 的 multipart PDF 回 **Managed Challenge（403 HTML）**，根本到不了 Worker（400 B 純文字 PDF 200、64 KB 含 binary stream 的 PDF 403、3 MB markdown 200），前端解析 JSON 失敗就顯示「伺服器發生錯誤」。zone WAF 不能改 → UI 改成 `POST /upload/presign {workspace,name,size,type}`（沿用 `requireWritableWorkspace` / `validateUpload` / `safeUploadName` + 撞名後綴，content-type 由副檔名決定，不信任 client）→ 瀏覽器 `PUT` 到 `https://{account}.r2.cloudflarestorage.com/cf-demo-kb/{key}`（`presignPut`，`src/lib/r2-s3.ts`，SigV4 query 簽章、`UNSIGNED-PAYLOAD`，簽 `content-length;content-type;host`，5 分鐘）→ `POST /upload/complete {workspace,key}`（key 必須在 `{ws}/` 頂層、不在 `site/`、不含 `..`；以 R2 REST list 確認物件存在後觸發 sync，回 `{key,size,indexJobId,syncPending}`）。順便繞過 Next middleware 的 10 MB body 緩衝。bucket `cf-demo-kb` 的 CORS 允許 `https://demo.neokung.work`、`http://localhost:3000`、`http://localhost:3100` 的 `PUT`（header `content-type`，expose `ETag`）——**換網域或本地 port 要同步改 bucket CORS**。舊的 multipart `/upload` 仍可用但 UI 不再呼叫。前端把非 JSON / HTML 回應（WAF challenge）顯示為 `agents.kb.errors.blockedByWaf`，R2 PUT 失敗為 `agents.kb.errors.storage`（`readKbResponse` / `kbFailureKey`，`ui-helpers.ts`）。
  - **Sync cooldown 重試**：AI Search 在上一次 sync 後短時間內 `POST …/jobs` 會回 `7020 sync_in_cooldown`，而 instance 的排程 sync 間隔是 6 小時 → cooldown 期間上傳的檔案會好幾個小時沒被索引。`kbTriggerSync` 回 `{ jobId, cooldown }`（7020 視為 cooldown，不是錯誤）；`GET /status?workspace=` 在使用者工作區有檔案不是 `completed`（或還不在 items 清單）且上次嘗試（KV `kb-sync-attempt:{ws}`，TTL 600 s）超過 60 秒時再觸發一次，回 `syncPending` / `syncTriggered`。UI 本來就會退避輪詢 status，所以會自動重試到 sync 被接受為止。`default` 工作區不會觸發。
  - **規則計算工具（2026-10，只在 `default` 工作區註冊）**：`src/lib/agents/tools/kb-calc.ts` 把 `scripts/seed-kb/` 的規則照抄成純函式 + AI SDK 工具：`calc_annual_leave({years, months})`（`employee-handbook.md` 特休表；滿 10 年以上解讀為 15 + (滿年數 − 9)，上限 30）、`calc_overtime_pay({monthly_salary, hours, day_type, hourly_wage?})`（平日前 2 h ×1.34、第 3–4 h ×1.67，超過 4 h 回 error；休息日 2 h ×1.34、第 3–8 h ×1.67、第 9 h 起 ×2.67，上限 12 h；國定假日「加倍發給當日工資」= 加發 1 日工資 = 月薪 ÷ 30）、`calc_travel_cost({destination, nights, days?, km?})`（`travel-expense.md` 住宿 / 餐費上限、每公里 6 元）。**手冊沒有定義時薪算法**，工具預設採勞基法慣例 月薪 ÷ 240，結果帶 `assumption` 說明。每個結果都有 `rule` 原文與 `source` 檔名。KB system prompt（只有 default）要求計算題一律呼叫工具、不要自己算，規則句仍標 [n]；預先檢索沒有該規則片段時，同一步並行再呼叫 `search_kb` 取得可引用片段。`grounding-checker` 的來源也包含 `calc_*` 的結果（計算出的數字不會被誤判為無依據）。實測：AI Search 對「加班費」相關查詢在 default 工作區常回 0 筆（分數門檻），此時答案只能引用工具的 `source` 檔名。
  - AI Search 設定：`query_rewrite` **關閉**（R24：中文查詢被改寫成英文後分數低於 0.4，0 筆）；instance 結果快取 **關閉**（R25：避免上傳未索引完時的空結果被快取兩天）。
  - 索引實測 86–573 秒、偶發 `workers_ai_timeout_error`，每檔狀態「僅供參考」（R26，item 可能卡 `running` 但已可搜尋）→ UI 文案以「會前準備工作區」為主。狀態輪詢：空工作區不輪詢；有未完成檔案時 10 → 20 → 40 → 60 秒退避；上傳 / 匯入完成後重新開始。
  - 引用驗證（R30）：`grounding-checker` 只檢查**最後一個有文字的 root 步驟**（`AgentDef.after` 的 `finalText`），不含開頭的計畫句。
- **模型**（`src/lib/agents/models.ts`；選單選擇套用到 root，subagent 一律用 `noThink()` 版本：`kimi-k2.6-thinking` → `kimi-k2.6`、`glm-5.3` → `glm-5.3-flash`，其他不變）：預設一律 **GLM 5.3 Flash**（`glm-5.3-flash`，三個 agent 的 `defaultModel` 與所有 subagent 的 `model` 預設；2026-10 使用者要求，取代 R14/R20 的 Kimi K2.6 no-think 預設）；主 agent 先寫一句計畫再呼叫工具（R16）。選單另有 Kimi K2.6（no-think，`reasoning_effort: "none"`）、「Kimi K2.6（顯示思考過程）」（思考 token 0.6–1 s 開始串流，但正文要多等約 40 秒）、GLM 5.3（推理無法關閉且不串流）。選單每項（與 trigger、Trace 面板的模型 badge）只顯示 provider logo + 模型名稱（`AgentModel.iconUrl`：GLM `/zai.svg`、Kimi `/moonshotai.svg`，與主聊天的模型選單相同），不顯示首字延遲提示。Kimi 只能用 `reasoning_effort: "none"` 關思考（`enable_thinking=false` 無效）。
- **Radar `location` 語意**（工具回傳都帶 `scope`，system prompt 要求照 `scope` 描述）：

  | 端點 | `location=TW` 的意思 |
  |------|---------------------|
  | `attacks/layer7/summary/*`、`attacks/layer7/timeseries` | 攻擊**來源**是台灣（源自台灣、被擋下的應用層攻擊） |
  | `attacks/layer7/top/locations/origin` | 攻擊**台灣**的請求來自哪些國家 |
  | `attacks/layer7/top/locations/target` | 源自台灣的攻擊打向哪些國家 |
  | `attacks/layer3/*` | 在**台灣資料中心**緩解的網路層攻擊 |
  | `attacks/*/top/industry` | 被攻擊客戶的產業；工具一律不帶 `location`，只回全球排名 |

  陷阱：`attacks/layer7/summary/...?industry=` 會被靜默忽略（工具不提供 industry 參數）；數字都是占比或 0–1 正規化值，不是次數。
- **Tracing 設定**：
  - `wrangler.toml` `[observability.traces] enabled = true`、`head_sampling_rate = 1`。
  - `agents/observability/ai` 在模組頂層 import `cloudflare:workers`，`next dev` / `next build` / OpenNext esbuild 都解析不了 → `getTracedAI()`（`src/lib/agents/tracing.ts`）先用**變數路徑動態 import** `cloudflare:workers` 存到 `globalThis.__CF_WORKERS__`，再動態 import `wrapAISDK`；`next.config.mjs` 的 server webpack externals 把 `cloudflare:workers` 對應到 `var (globalThis.__CF_WORKERS__ || {})`。任何一步失敗就退回原生 `ai`，並 `console.warn("agents tracing disabled: …")`（每個 isolate 一次）。
  - 本地 tracing：`next dev`（Node）沒有 `cloudflare:workers`，tracing 為 noop；wrangler 升到 4.152 後，本地 workerd（`opennextjs-cloudflare preview`）已有 `tracing` export（`traced: true`），但 span 只有 production 才會送進 Dashboard Agents 分頁。`run-start` 事件帶 `traced`，Trace 面板顯示「Cloudflare tracing：已啟用 / 未啟用（本地）」。
  - `experimental_telemetry`：`functionId`（`kb-agent`、`docs-researcher`…）、`metadata.agentId = {functionId}-demo`、`conversationId`（同一對話 = 一個 session）、`model`、`workspace`（有時）。「記錄內容」開關關閉時 `storeMessages/storeTools: false`。使用者按停止不記成 span exception（idle timeout 與真正錯誤才記）。
  - Traces 保留 7 天；**2026-12-01 起計入 Cloudflare Observability 的 ingestion / storage 計費**。
- **TTFT 定義**（不要混用）：
  - chat span 的 `ttftMs`：從該步驟**送出模型請求**（`prepareStep`，R22）到第一個 delta，包含上游排隊時間。
  - run 的 `ttftMs`（伺服器首字）：從 run 開始到 **root agent** 第一個可見 token（含推理 token；subagent 的輸出不算）。
  - 前端指標：「首個事件」（送出 → 第一個 NDJSON 事件）、「首個思考 token」（任何 span 的第一個 reasoning-delta）、「首字」（第一個 root 答案文字）。
- **即時進度設計**：伺服器把 text/reasoning delta 依（span, 類型）合併、每 75 ms 送一次（其他事件前會先 flush，順序不變）；`execute_tool` span 在 `tool-input-start`（模型還在寫參數）就開始，工具晶片立即出現；chat span 在請求送出時就開（沒有 delta 前顯示「等待 Workers AI 模型回應 Ns」）；聊天中每輪有 activity timeline（思考中秒數、工具晶片與參數預覽、subagent 卡片串流其思考 / 文字尾巴）。
- **精簡流程（2026-10 速度修正）**：
  - **Prefetch**（`AgentDef.prefetch`，runAgent 在 root span-start 後立刻同步呼叫）：用使用者問題跑一次確定性搜尋，以 `runTracedTool` 產生 `{root}/prefetch` 工具 span（~0.3 s 內出現晶片、發出 citations），工具從 `ctx.prefetched` 取用。文件專家是 `background`（不擋 root 第一次模型呼叫，`overview()` 會等它）；知識庫是 `await`（AI Search 約 1–3 s，結果與 [1..n] 編號放進 root 第一次呼叫的 system prompt，通常一步就答；後續 `search_kb` 的編號接續，計數器放在 `ctx.scope`；`after` 收到的 toolResults 會先放 prefetch，所以 grounding-checker 看得到）。資安情資的 Radar prefetch（現在屬於 dispatcher 流程、整體 `await`，見下方「資安情資 dispatcher」）：依問題關鍵字挑**一個** Radar 工具（攻擊/DDoS/WAF/駭客 → `attackers_of`，有「上週/比較/變化」就加 `compareLastWeek`；機器人/爬蟲 → `bot_vs_human`；斷網/中斷/BGP/劫持/網速/品質 → `outages`；其他 → `attackers_of`；地區預設 TW，認得日本/美國/新加坡/香港/韓國/中國等，`src/lib/agents/tools/radar-prefetch.ts`），在 t≈0 以 `{root}/prefetch` 工具 span 執行（晶片與圖表約 2 秒內出現，圖表事件的 `spanId` 就是該工具 span）；分析師在 `prepare` 等它（≤ 5 s），並把結果摘要（`prefetchSummary`）放進 prompt，告知「已預先取得，相同工具與參數不要再呼叫」。分析師 `maxSteps: 3`：第一步一次並行呼叫所有需要的 Radar 工具，再寫 ≤ 150 字的發現；root 最終答案 ≤ 350 字文字 + 至多一個精簡表格 + Radar 來源連結（輸出長度是延遲大宗）。
  - **資安情資 dispatcher（2026-10，取代 root 規劃步驟）**：以前 root step 0 要先寫計畫句再呼叫 `brief` 挑分析師（一整輪模型 + 排隊）。現在 `planDispatch(question)`（`src/lib/agents/tools/threat-dispatch.ts`，純函式）用關鍵字決定分析師：attack = 攻擊/DDoS/WAF/駭客/威脅/來源國家；network = 斷網/中斷/outage/BGP/劫持/網速/品質/ISP；bot = 機器人/爬蟲/bot/AI crawler/郵件/email/釣魚/網域排名/domain rank；問題中出現網域（`^[a-z0-9.-]+\.[a-z]{2,}$`）→ bot（domain_rank）；都沒有 → attack；可多選，`location` / `compareLastWeek` 沿用 `prefetchLocation` / `COMPARE_RE`。`prefetchMode: "await"`：t=0 `dispatch` 工具 span → 並行跑單一 Radar prefetch（`{root}/prefetch`）與確定性的 `brief` 工具 span（`{root}/brief`，底下是分析師 invoke_agent span）。分析師立刻開始，在自己的 `prepare` 裡最多等 5 秒（`PREFETCH_WAIT_MS`）拿 prefetch 摘要，超過就自己查。分析師報告（含 failed）＋ Radar 摘要放進 root 的 system prompt；root `maxSteps: 1`、沒有工具，只寫最終答案（不寫計畫句）。root 只有一個 chat span。
  - **文件專家**：root step 0 寫一句計畫（R16）＋呼叫 `research({questions: 2–3})`（比較 / 多面向）或 `overview()`（簡單問題，回傳 prefetch 結果）；`read_doc_page` 保留但不鼓勵；root 不再有 `search_docs`，`maxSteps` 3。`docs-researcher` = `SubagentDef.prepare` 在自己的 invoke_agent span 裡跑一次 `search_docs`（`…/search` 工具 span）→ 一次無工具的模型摘要（maxSteps 1）。`research` 結果也附上 overview。依序等待約 3 次模型呼叫（以前 10+ 次）。
  - **文件查詢翻譯 + 結果壓縮（2026-10）**：`src/lib/agents/tools/docs-query.ts`。`translateDocsQuery(text)`（純程式、無 LLM）用詞彙表把中文詞對到官方產品名稱 / 英文關鍵字（邊緣運算/無伺服器→Workers、物件儲存→R2、資料庫→D1、鍵值→Workers KV、零信任→Zero Trust、隧道→Cloudflare Tunnel、限制→limits、價格→pricing、如何→how to…），保留原有的拉丁字詞，回 `{query, products}`；兩個以上產品的比較會寫成 `A vs B`——docs 搜尋是有門檻的語意搜尋，`Workers Pages comparison vs which to choose new project` 0 筆、`Workers vs Pages for a new project` 20 筆（2026-10-24 實測），翻譯後 0 筆就在同一個 search span 內用原文再查一次（`fallbackQuery`）。prefetch 一律翻譯（`{root}/translate` span），研究員只有子問題含 CJK 才翻譯；root prompt 要求子問題用英文 + 官方產品名稱。`compressDocsHits(ctx, query, hits, topK=3)` 用 Workers AI `@cf/baai/bge-reranker-base`（REST `/ai/run`，`CF_API_TOKEN`，逾時 10 s）重新排序，留前 3 筆、snippet ≤ 700 字（以第一個查詢關鍵字為中心），`rerank_results` span 輸出 `{kept, dropped, topScores, reranked, urls}`；reranker 失敗就退回前 3 筆（`fallback`），不會讓 run 失敗。**引用只送保留下來的 3 筆**（citation 的 `spanId` 是 rerank span），被丟掉的不出現在 UI 引用清單。為了讓壓縮器有完整文字可取窗，`parseDocsSearchResult` 的 snippet 上限 600 → 2000，KV 快取 key 改 `docs-search:v2:`；模型可呼叫的 `search_docs` 工具仍截 600。實測 docs-researcher 每次輸入約 0.7k token（以前約 6.5k）。
  - **R15 已推翻**：以前整個 run 共用一條 MCP session，並行研究員的呼叫在同一 session 上排隊，後面的撞 20 s 逾時。現在每次搜尋是一個獨立的無狀態 JSON-RPC `tools/call` POST（server 接受、不需 initialize；4xx 時退回自己的短命 MCP client），逾時 25 s 並綁 `ctx.signal`，網路錯誤 / 5xx 重試一次；結果存 KV `docs-search:v2:{正規化查詢}`（TTL 3600 s，太長的 key 用 SHA-256），KV 失敗就直接查，span 屬性 `cache.hit`。
  - **`runTracedTool`**：確定性工具的 NDJSON span（start + input 同步送出、end 帶 input/output 或 error），同時用 `tracing.enterSpan`（沒有就 `startActiveSpan`）開 Cloudflare 自訂 span `execute_tool {name}`，屬性 `gen_ai.operation.name/tool.name/tool.call.id`，記錄內容時加 `gen_ai.tool.call.arguments/result`（≤ 8 KB）。注意：研究員的 search span 在 Cloudflare 端位於 research 工具 span 底下、研究員 agent span 之前（wrapAISDK 在 streamText 時才開 agent span）。
  - **Kimi 工具呼叫標記外洩**：`toolChoice: "none"` 時 Kimi 有時把 `<|tool_calls_section_begin|>…` 當文字寫出來。`markup-filter.ts` 的串流過濾器（只暫存不完整的 `<|` 前綴）套用在每個 text / reasoning delta，所以 UI、subagent 輸出與 `finalText` 都不含標記；subagent 的最後強迫步驟（R23，有過工具回合時）另外附一則 user 訊息「tools are disabled… write your finding now」。
  - **Hedged requests**（`gateway.ts` `hedgedFetch`，只用在串流 chat completions）：送 A；2.5 s（`HEDGE_AFTER_MS`）內沒有第一個 body chunk 就送一模一樣的 B（同一個 init：`cf-aig-*` header 與 `reasoning_effort` body），先送出 chunk 的勝、另一個 abort；4xx 立即回傳不 hedge；A 在計時前失敗就立刻送 B；都失敗回最後一個錯誤；呼叫端 abort 兩個都取消。回應 header `x-agents-hedge: a|b`、`x-agents-hedge-fired: 0|1` → chat span-end `detail.hedge`；span 屬性 `hedge.fired` / `hedge.winner`；觸發時 `console.log("[agents] hedge fired …")`。
  - **UI**：chat span 開著但還沒有任何 delta 時顯示「等待 Workers AI 模型回應 Ns」（取代「規劃中」）；研究員卡片先顯示搜尋晶片，再「等待…」→「模型摘要中」。
  - **實測瓶頸（2026-10-23）**：`nkcf-gateway-01` 開了 Guardrails（prompt S1–S13、P1 FLAG）與 DLP（PII，REQUEST）。同一個 Kimi 請求直連 Workers AI REST 首字 0.5–1.5 s，經 Gateway（compat 或 workers-ai 端點）2–44 s，且串流有時只有每秒數個 token；hedge 幾乎每次都觸發，因為兩個請求都要過 Guardrails。文件專家整體仍約 100–130 s，大部分是 Gateway 等待。
- **回答語言一致**：`userLanguage(text)`（`src/lib/agents/language.ts`，含任何 CJK 字元 → `zh-TW`，否則 `en`）由 `runAgent` 存成 `ctx.userText`，研究員（`docs-researcher`）與分析師依此用使用者的語言寫發現（翻譯英文文件）；三個 root 的 system prompt 都要求完全用使用者語言作答、翻譯發現、不貼未翻譯段落，產品名稱 / 程式碼 / 網址保持原樣。
- **引用驗證的略過規則**：`AgentDef.after` 多了 `finalFinishReason`（最後一個 root 步驟的 finish reason）。`kbAgent.after` 在 `finalFinishReason === "tool-calls"`（撞到 step 上限、`finalText` 只是計畫句）或 `finalText` 不含 `[n]` 且短於 60 字時不跑 `grounding-checker`（`shouldCheckGrounding`），避免誤報。
- **子代理重試不重複顯示**：R32 重試後，失敗那次（span `status: "error"`，不含 root）底下工具發出的圖表與引用不再顯示（`visibleOutputs` / `failedAttemptSpanIds`，`ui-helpers.ts`；`trace.citations` 現在帶 `spanId`）。
- **逾時與重試**：模型串流 idle：root 60 s、subagent 45 s（步驟第一個 part 前 150 s，工具執行中暫停，R13）；最後一個允許的步驟關閉工具，強迫作答（R23）。subagent 在 idle / 串流錯誤時**自動重試一次**（新 span `…:{index}r`，失敗的 span 保留 error；R32），root agent 不自動重試；失敗或中止的回合在 UI 有「重試」按鈕（同問題、同設定），歷史只帶成功回合的最終步驟並去掉 `[n]` 引用標記。
- **安全**：Agent 回答用 `MarkdownRenderer allowHtml={false}`（不渲染 raw HTML；markdown 圖片不載入，http(s) 圖片改成 🖼 連結，其他只顯示文字，防止透過圖片 URL 外洩資料）。
- **`enable_request_signal` 相容性旗標**（`wrangler.toml` / `wrangler.dev.toml`）：讓 workerd 在用戶端斷線時觸發 `request.signal`，route 把它接到 run 的 AbortController → 按「停止」或關掉頁面會在伺服器端取消模型呼叫與工具（另外 response stream 的 `cancel()` 也會中止）。旗標名稱已在 workerd 與官方文件確認；OpenNext 是否把它傳到 `NextRequest.signal` 需在 production 確認（本地 `next dev` 跑在 Node，本來就會觸發）。
- **OpenNext 與 Next 15 支援期限**：`@opennextjs/cloudflare@1.18.0` 依日期判斷支援（Next 15 發布滿 2 年後，自 2026-10-21 起）拒絕 build `next@15.5.14`（`Next.js version 15.5.14 is not supported`），只有 CLI 旗標 `--dangerouslyUseUnsupportedNextVersion` 能繞過（沒有環境變數 / 設定檔選項）。CI 是 Workers Builds，build 指令在 Dashboard 設定（`CF_API_TOKEN` 沒有 Builds 權限，無法用 API 改）→ 需在 Dashboard 的 build 指令加上此旗標，或另外升級 Next 16。這會影響**每一次** push 到 main。

| 檔案 | 說明 |
|------|------|
| `src/lib/agents/runtime.ts` | `runAgent` / `runSubagent`（含重試）/ `runParallel`、`pipeStepStream`（stream → span 事件、idle 計時）、emit wrapper（delta 合併、span 樹維護）、`toolSpanId` |
| `src/lib/agents/tracing.ts` | `getTracedAI()`、`isTracingActive()`、`setActiveSpanAttributes` / `recordActiveSpanException` |
| `src/lib/agents/trace-events.ts` / `trace-tree.ts` | NDJSON 事件型別與解析、前端 reducer（span 樹、waterfall rows） |
| `src/lib/agents/models.ts` / `gateway.ts` | 模型清單（client-safe）、AI Gateway compat provider |
| `src/lib/agents/request.ts` | `/api/agents/{agentId}` 輸入上限檢查 |
| `src/lib/agents/kb.ts` / `kb-route.ts` | 工作區、上傳驗證、AI Search 搜尋 / 狀態、R2 列表（`per_page=1000` + cursor，最多 5 頁） |
| `src/lib/agents/defs/{knowledge-base,docs,threat-intel}.ts` | 三個 agent 與其 subagent 設定 |
| `src/lib/agents/tools/{kb,cf-docs,radar}.ts` | 真實資料源工具（Radar 為白名單包裝） |
| `src/lib/agents/ui-helpers.ts` | 索引狀態、輪詢退避、引用分組、Radar 圖表資料 |
| `src/app/api/agents/[agentId]/route.ts`、`src/app/api/agents/kb/*` | 執行 agent、知識庫 API |
| `src/app/(dashboard)/agents/[agentId]/page.tsx`、`src/app/pages/agent-chat.tsx` | 路由與共用聊天頁 |
| `src/app/components/agents/*` | `use-agent-run`（串流 + 重試）、`agent-message`、`activity-timeline`、`trace-panel`、`span-detail`、`kb-workspace`、`radar-chart` |
| `src/i18n/agents.{zh-TW,en}.json` | Agents 專用字串（`agents.*`，R28；不要改 `src/i18n/{zh-TW,en}.json`） |
| `scripts/seed-kb/` | `default/` 範例文件與上傳腳本 |

### 9. 主聊天 Tracing + 對話歷史

設計：`docs/superpowers/specs/2026-10-25-main-chat-tracing-history-design.md`。

- **Tracing**：`/api/chat` 的 `streamText`（含 smart retry）走 `getTracedAI({ storeContent: true })`，`functionId: "main-chat"`、`metadata.agentId: "main-chat-demo"`、`conversationId`（Dashboard 同一 session）、`turnIndex`、`email`。只有 production 有 span
- **儲存**：D1 `cf-demo-chat-history`（binding `HISTORY_DB`，migration `migrations/chat-history/`）存 `conversations` / `turns` 索引；R2 `cf-demo-chat-history`（binding `HISTORY_BUCKET`，**不要**改用會被 AI Search 索引的 `cf-demo-crawler`）存 `users/{sha256(email)[:16]}/{conversationId}/turn-NNNN.json` 完整紀錄與 `-image-i.*` 附圖
- **完整紀錄**（`TurnRecord`）：system prompt、工具清單、送出的 messages、前端看到的 assistant（parts/toolCalls 含完整結果/timeline）、每次模型呼叫的 usage 與 steps、每個 AI Gateway 請求的 status / `cf-ray` / `cf-aig-log-id` / 快取狀態、每個 NDJSON 事件（相對毫秒）
- `send()` 是 NDJSON 唯一出口，`TurnRecorder.onEvent()` 掛在那裡；串流結束後寫入（`ctx.waitUntil` 先登記）。只有驗證過的使用者才存。前端送 `turnIndex`，同位置重送（自動重試、按重試）覆蓋同一輪；用戶端斷線記 `client-aborted`
- `applyChatEvent()`（`src/lib/chat-turn.ts`）是前端串流與伺服器紀錄共用的 reducer——改 NDJSON 事件時兩邊一起生效
- API：`GET /api/chat/history`（`q` 搜尋標題與內容）、`GET|PATCH|DELETE /api/chat/history/{id}`（`?raw=1` 匯出完整 JSON）、`GET /api/chat/history/asset?key=`（只能讀自己資料夾）
- UI：仿 ChatGPT 的左側歷史欄（聊天區左邊，`w-64`），預設展開、可收合（localStorage `cf-demo-history-open`，"0" = 收合），收合後聊天標頭左側有展開按鈕；手機改成左側滑出的 Sheet，預設關閉。點擊載入並可接續

| 檔案 | 說明 |
|------|------|
| `src/lib/auth.ts` | `LOGIN_USERS`、簽章 cookie、Access JWT、`getRequestUser()` |
| `src/lib/chat-turn.ts` | NDJSON 事件 → assistant 訊息 reducer |
| `src/lib/chat-history.ts` | `TurnRecorder`、`saveTurn`、列表 / 讀取 / 匯出 / 改名 / 刪除 |
| `src/app/api/chat/history/**` | 歷史 API |
| `src/app/components/chat/history-panel.tsx` | 歷史面板 |

### 10. Harness 工具、MCP Subagent、執行細節（2026-10-25）

設計：`docs/superpowers/specs/2026-10-25-harness-tools-subagents-observability-design.md`；計畫：`docs/superpowers/plans/2026-10-25-harness-tools-subagents-observability.md`。

- **span 事件**：`/api/chat` 的 NDJSON 在原有事件外，送 Agents Demo 的 `run-start` / `span-start` / `span-input` / `span-end` / `run-end`（`src/lib/agents/trace-events.ts`）。主模型由 `createChatSpanTracker()`（`src/lib/chat-spans.ts`）產生：根 `invoke_agent main-chat`、每次模型呼叫一個 `chat` span（從**送出請求**開始算，帶 `usage`、`ttftMs`、`detail.gateway` = `cf-aig-log-id` / 快取 / `cf-ray`）、每個工具一個 `execute_tool` span（id `main/{toolCallId}`）。Subagent 的 span 由 runtime 掛在委派工具 span 底下，其文字 / 推理 delta 帶 `spanId`——`applyChatEvent` 不會把它們放進答案。確定性步驟也是 span：`mcp.connect:{id}`、`mcp.tools:{id}[#codemode]`、`sandbox.warmup`、`sandbox.upload`
- **前端**：每則回答下方一行摘要（`formatSummary`：總時間、首字、模型呼叫、工具、subagent、輸入 / 輸出 tokens，主 + subagent 加總），展開是共用的 `TraceWaterfall`（`src/app/components/trace/`，Agents Trace 面板也用它），點一列看細節；工具卡片標題帶耗時；`ask_*` 顯示 `SubagentCard`：逐步時間軸（`subagentSteps()`，`src/lib/subagent-steps.ts`），執行中展開、完成後收成一行（可點開）。步驟依序是：載入工具清單（`mcp.tools:{id}` span 掛在委派工具 span 底下，2026-10-29 以前掛在 main，卡片在這段時間是空的）→ 每次模型呼叫（即時推理 / 文字、結束後秒數與 tokens）→ 每個工具呼叫（參數、結果、錯誤、送審、🛡 攔截）。Code Mode 的腳本在模型撰寫時就逐字出現：`pipeStepStream` 把 AI SDK 的 `tool-input-delta` 轉成 NDJSON `tool-input-delta {spanId, text}`（每 100 ms 合併、每個 span 最多 8000 字；`applyChatEvent` 只送進 trace），前端用 `partialJsonString` 從未完成的 JSON 取出 `code`。`*codemode_execute` 的 span-input / span-end 保留腳本 8000 字、結果 12000 字（其他工具仍是 500 / 2000）。**腳本內部步驟與預先定義的函式**（2026-11-02 改版）：Portal 在遠端執行腳本，App 看不到裡面的工具呼叫。模型只寫 `async () => { … }`，App 在送出前用 `withStepLog()`（`src/lib/portal-catalog.ts`，`prepareCodeModeArgs()` 在一般工具呼叫與審批執行兩條路徑都會套用）包上 `SCRIPT_HELPERS`：`call(name, args)`（記錄 steps；工具回 `isError` 或 `SAP API Error` / `Salesforce API Error` 開頭的文字時 throw，避免腳本把錯誤訊息當成 0 筆資料）、`rows(r)`（Salesforce `records` / SAP `- <id>: K=V, …` 行 → 物件，引號品名在 `text`、其餘在 `parts` / `name`）、`fields(r)`（`record` / `Key: Value`）、`all(name, args)`（top/skip 分頁）、`num(v)`、`text(r)`，並包成 `{ steps, result }`（失敗時 `{ steps, error }`）。自己定義 `call` 的腳本原樣送出。`parseCodeResult` 從 execute 結果取出 steps 畫成表格——**執行完才出現**。模型看到的 execute 結果經 `toModelOutput` → `codeModeModelOutput()` 精簡：去掉 steps 與 Portal 的縮排，只留 `result`（失敗時留 `error` 與失敗的呼叫），steps 只留在 span 給畫面用。catalog 提示列出這些函式、正確的 execute 工具名稱（`tool_{serverId}_portal_codemode_execute`；以前寫成 `portal_codemode_execute`，模型照抄會呼叫失敗）與 SAP 各工具的格式範例，要求腳本在裡面算完、只 return 最終列、不寫註解 / regex / try/catch / 試探格式的腳本。Code Mode subagent 成功取得腳本結果後不重寫結果，委派工具回傳 `{ result, data }`（`data` = 最後一次成功的腳本結果），主模型直接整理 `data`。委派工具說明要求主模型把計算一起交給 subagent（不要只要原始資料再自己算）。catalog 提示另外列出 Salesforce 清單工具只回的固定欄位（不含 `AccountId`、`IsClosed`，依 Account 彙總改用 `sf_soql_query … GROUP BY AccountId`），並要求腳本成功回傳後就結束（0 筆也是結果，不要再跑驗證腳本）；委派工具說明也要求主模型不要為了驗證再委派一次。subagent 的工具清單與 catalog 在這一輪一開始就並行預先載入（`preload`，`route.ts`），與主模型第一次呼叫重疊。Code Mode subagent 的輸出上限 8,192（`CODE_MODE_MAX_TOKENS`；4,096 時長腳本被截斷成 `{}`、整步白跑）。因為 helper 用名稱呼叫工具，`classifyCall` 掃描腳本裡**任何**出現的工具名稱（不只 `codemode.x(`），`call('sf_update_case', …)`、`codemode['…']` 一樣會送審
- **Code Mode 對照範例**：首頁「Code Mode 示範」有 7 題（`CODE_MODE_EXAMPLES`，`src/lib/experiment-compare.ts`；字串在 `chat.codeModeSuggestions.examples.{key}`），每題自己的實驗 ID（AI Gateway metadata `test`）：`sf-opp-forecast`、`sf-account-risk`、`sf-case-drilldown`、`sap-order-products`、`sap-production-bom`、`sap-customer-360`、`sap-sf-360`。都是「列清單 → 逐筆查明細（6–14 次呼叫）→ 計算」的唯讀題目，不讀 Contact（MCP 卡控規則會看）。點一題 → 新對話裡先送 `experiment.codeMode=false`、再只送同一題 `codeMode=true`，第二則回答下方顯示 `CompareTable`（`compareRuns`）。`experiment.codeMode` 是唯一能在請求層覆蓋 Code Mode 的入口。畫面上的 tokens 是**這次所有模型請求（主 + subagent）的加總**，Gateway 上要用 `test` + `code_mode` 篩選後自己加總，不會有單筆 log 是那個數字
  - 2026-10-25 本地各跑一次（Haiku 5.5，與 Gateway Log 加總一致、無快取命中），輸入 tokens 不開 → 開 Code Mode：sf-opp-forecast 68,284 → 24,726（−64%）、sf-account-risk 47,652 → 23,516（−51%）、sf-case-drilldown 53,701 → 28,550（−47%）、sap-order-products 59,576 → 40,285（−32%）、sap-production-bom 64,205 → 32,914（−49%）、sap-customer-360 48,994 → 42,152（−14%）、sap-sf-360 49,062 → 38,739（−21%）；合計 391,474 → 230,882（−41%），輸出 +12%，成本 0.0569 → 0.0429 USD（−25%）。改 catalog 提示之前同樣題目只有 0% 到 −42%（模型先 search、腳本回傳原始資料、SAP 解析失敗重跑）。不開 Code Mode 時模型會在同一步並行呼叫多個工具，所以「步驟少」的題目 Code Mode 優勢不明顯；省最多的是每筆明細結果都很大、會在後續步驟一再重送的題目
  - 2026-11-03 本地第 6 輪（2026-11-02 改版後：`SCRIPT_HELPERS`、`toModelOutput` 精簡、`data` 直接交給主模型、`CODE_MODE_MAX_TOKENS`、工具清單 1 小時快取 + 預先載入、Salesforce 欄位提示與「成功就結束」規則；Haiku 5.5，各跑一次）。不開 → 開 Code Mode（秒 / 輸入 tokens）：sf-opp-forecast 29.9 → 42.5 / 33,539 → 28,619、sf-account-risk 43.3 → 40.9 / 48,990 → 26,780、sf-case-drilldown 46.4 → 36.2 / 67,591 → 25,462、sap-order-products 38.4 → 35.1 / 59,570 → 26,148、sap-production-bom 31.1 → 35.8 / 48,082 → 25,861、sap-customer-360 34.7 → 40.5 / 49,820 → 27,594、sap-sf-360 24.9 → 41.2 / 35,394 → 27,158；合計輸入 342,986 → 187,622（−45%）、輸出 35,228 → 37,130（+5%）、時間 248.7 → 272.2 s（+9%）。7 題 Code Mode 都只跑一次 execute。和改版前（第 1 輪，同樣開 Code Mode）比：時間 409.7 → 272.2 s（−34%）、輸入 311,503 → 187,622（−40%）、輸出 53,031 → 37,130（−30%）。Code Mode 仍不一定比較快：Portal 每次 execute 有約 4–5 s 固定開銷、腳本內的並行呼叫約 4 個一批，加上腳本本身 2–5k 輸出 tokens；不開 Code Mode 時主模型一步就並行呼叫全部工具

- **AI Gateway metadata**：恰好 5 個 key（`buildGatewayMetadata`，`src/lib/gateway-metadata.ts`）：`email`、`usertier`、`department`、`code_mode`（這一輪的模式，主模型與 subagent 的每個請求都標同一個值，`turnCodeMode()`）、`test`（實驗 ID，一般 `none`）。拿掉了 `name`、`tools_enabled`
- **Tracing**：subagent 也走 traced AI SDK（`RunContext.languageModel` hook，runtime 以 `functionId` 取模型），Dashboard 同一個 session 會看到 `main-chat` 與 `saas-agent`；`app.code_mode` / `app.experiment` / `app.tool_policy` 等寫進 telemetry metadata 與 active span 屬性
- **歷史**：D1 `turns` 新增 `code_mode`、`experiment`（migration `0002_code_mode.sql`），`input_tokens` / `output_tokens` 改為主 + subagent 加總；還原對話會帶回 span 樹（waterfall）與實驗標記

### 11. Auto Router 決策顯示、System Prompt 編輯（2026-10-25）

- **Auto Router**：回應只會帶 `cf-aig-routed-model`、`cf-aig-routing-reason`（8 種代碼）、`cf-aig-routing-decision-id`、`cf-aig-request-id`；**AI Gateway 不提供各候選模型的分數**（不在 header、body、Logs API；Log 的 `score` 是人工評分欄位）。`parseRoutingHeaders()`（`src/lib/auto-router.ts`）解析後以 `routed-model` 事件送出（只取主模型的請求），回答上方的 `AutoRouterCard` 顯示模型、原因與說明、候選範圍（`AUTO_ROUTER_ALLOWED_PROVIDERS`）、Decision ID、Log ID
- **Auto Router 候選模型**：每次請求帶 `cf-aig-allowed-models`（使用者自訂清單，KV `auto-router-models:{email}`；沒有時用 `[vars] AUTO_ROUTER_ALLOWED_MODELS`；兩者都空就不限定模型），並保留 `cf-aig-allowed-providers`（模型必須同時符合）。目錄 `AUTO_ROUTER_CATALOG`（`src/lib/auto-router-models.ts`，29 個；2026-10-25 在 `nkcf-gateway-01` 實測 Anthropic 9 個、Workers AI 7 個可用，OpenAI 400、xAI / Fireworks 402），provider 不在 `AUTO_ROUTER_ALLOWED_PROVIDERS` 的模型在畫面反灰、API 也拒收（400）。選了 Auto Router 時工具列出現「候選模型」按鈕；`API GET/PUT/DELETE /api/chat/auto-router-models`；Auto Router 卡片列出這一輪的候選模型並標出選中的那個。不存在的模型送到 Auto Router 會回 400（`allowedModels contains models not available`）
- **Auto Router 的 token 計算（2026-10-25 修正）**：Auto Router 自動啟用 prompt 快取，Anthropic 的串流 usage 把快取另外放在 `prompt_tokens_details.cached_tokens` / `cache_write_tokens`，`prompt_tokens` 只剩未快取的部分（實測 4 vs Log 的 3,925）；OpenAI / Workers AI 的 `prompt_tokens` 本來就含快取。`createSseFixer` + `normalizeStreamUsage`（`src/lib/usage-normalize.ts`）在 `/api/chat` 的 provider fetch 以「整行」改寫 SSE（跨 chunk 的行會等到換行），依實際路由到的模型（`cf-aig-routed-model`）判斷 provider，把快取加回 `prompt_tokens`。修正後畫面數字與 Gateway Log 的 `tokens_in` 一致。包裝 body 的是 `fixSseStream`：它的 `pull()` 會一直讀到有東西可以送出才回傳——一個 pull 沒送出任何東西時，已在等待的 read 不會再觸發 pull，所以網路 chunk 剛好落在一行中間（沒有換行）時，整條串流會永遠卡住。2026-10-30 實測：subagent 的 Code Mode 腳本串流到 434–553 字就停住、45 秒後 idle timeout，但 Gateway Log 顯示完整回應 4.6 秒就回完；把 Log 的回應切成小 chunk 重播，舊寫法每次都卡住、新寫法 36/36 成功
- **Code Mode 對照的公平性**：(1) 選 Auto Router 時對照固定用預設模型（`comparisonModel()`，`src/lib/experiment-compare.ts`；以前兩次可能路由到不同模型——Code Mode 那次 subagent 被路由到 Sonnet，成本反而高 8 倍），表格標題顯示「兩次都用 {model}」；(2) 對照請求帶 `cf-aig-skip-cache: true`——同一題問兩次，第二次的第一個主模型請求會命中 Gateway 快取（Log `cached: true`、0 token、18 ms），畫面卻照樣算 token，時間也被低估。2026-10-25 實測（Haiku 5.5，數字與 Gateway Log 完全一致）：輸入 42,082 → 22,976（−45%）、輸出 −30%、成本 0.00552 → 0.00321 USD、總時間 24.8 → 15.3 s。**不開 Code Mode 時 subagent 確實載入全部 46 個工具**（每步約 10.6k–12k 輸入），Code Mode 每步約 4.7k–9k
- **System Prompt**：基本提示詞每個使用者一份，存 KV `system-prompt:{email}`，預設為 `DEFAULT_SYSTEM_PROMPT`（`src/lib/system-prompt.ts`，demo 用、含工具選擇指引）。Harness 依這一輪實際提供的工具附加段落（`HARNESS_SECTIONS`）：資安攔截規則一律附加（使用者改不掉），其餘只在該工具有提供時附加。API `GET/PUT/DELETE /api/chat/system-prompt`（上限 8,000 字）；工具列「System Prompt」按鈕開編輯視窗，可看唯讀的 Harness 段落、還原預設

### 12. Human-in-the-loop 審批（2026-10-26）

設計：`docs/superpowers/specs/2026-10-26-human-in-the-loop-approvals-design.md`。

- **攔截點**：`buildDelegateTool`（`src/lib/mcp-subagent.ts`）的 `requestApproval`：subagent 呼叫寫入工具時不直接執行，改成建立審批，工具回 `{ pendingApproval, approvalId, risk }`（system prompt 要求模型不要重試、回報已送審）；`ask_*` 結果帶 `approvals`，聊天畫 `ApprovalCard`。只有驗證過的使用者 + 設定了 `HISTORY_DB` / `APPROVAL_SECRET` 時啟用，否則寫入照舊直接執行
- **風險分級**（`classifyCall`，`src/lib/approvals.ts`）：高 = 商機 stage 含 Closed、金額 ≥ 1,000,000、`sap_create_sales_order` / `sap_release|teco|close_production_order`；低 = 其他 `sf_create_*` / `sf_update_*`；其餘是讀取。**Code Mode** 時掃描 `portal_codemode_execute` 的 `code`，有寫入就整段腳本送審（腳本文字裡的 `Closed Won/Lost` 與 `amount: ≥ 1000000` 也算高風險）
- **首頁類別「Human-in-the-loop 審批」**（`HITL_EXAMPLES`，字串 `chat.hitlSuggestions.*`）：低風險 = 建立潛在客戶、最新客服案件改 High、示範商機改回 Prospecting；高風險 = 示範商機 Closed Won、為 GenePoint 建 150 萬商機、SAP 下達生產訂單 1000007。示範商機與「MCP 卡控」相同（`006hg000001fNCzAAM`）：卡控規則 2 啟用時，核准後的結案寫入仍會被 Gateway 擋下（時間軸顯示「寫入被 Gateway 攔截」）；SAP 1000007 下達後再按一次會失敗；建 150 萬商機每次都會新增一筆
- **低風險**：送出者在聊天卡片按核准 → `POST /api/approvals/{id}/decision` → App 立即執行（`executeApproval`，`src/lib/approval-exec.ts`）
- **高風險**：App `POST {APPROVAL_WORKER_URL}/start` → `ApprovalWorkflow`（`workers/approval-workflow`，instance id = approval id）：load → 寄信（`send_email` binding，簽章連結 `/approvals/{id}?t=`，24 小時）→ `step.waitForEvent("decision", 24 hours)` → 回呼 App `POST /api/approvals/{id}/execute`（`x-approval-secret`）→ 寄結果。`/start` 是冪等的（`startWorkflowInstance`：instance 已存在就當作已啟動），App 對 `/start` 逾時（20 s）或 5xx 會重試一次（2026-10-27 正式環境 `create()` 曾卡住 15 s 以上、審批直接變 failed、沒寄信）；`/event` 不重試。主管在審批頁（不需登入，靠簽章）決定 → App **先**寫 D1 再 `POST /event`（避免 Workflow 搶先執行時狀態還不是 approved）。高風險只看「有沒有簽章連結 / 從主管信箱回信」，不看登入身分：送出者只登入、沒有連結時不能核准；送出者本人也是主管時（demo 的 neo@cloudflare.com）可以用連結或回信核准自己的請求（2026-10-27 決定，demo 用途刻意允許）
- **回信核准**（2026-10-27，計畫 `docs/superpowers/plans/2026-10-27-email-reply-approval.md`）：審批信的 `Reply-To` 是簽章子地址 `approvals+{approvalId}.{sig}@neokung.work`（`sig` = `HMAC-SHA256(APPROVAL_SECRET, "reply.{approvalId}")` 前 16 hex，`replyAddress` / `parseReplyAddress`，`src/lib/approval-reply.ts`）。Email Routing（apex `neokung.work`、開 Subaddressing）把回信交給 Worker 的 `email()`；判斷邏輯是 `handleReply()`（純函式、依賴注入，vitest 測得到），Worker 只負責綁 D1 / Workflow、用 `postal-mime` 解析（沒有 `text` 就把 `html` 去標籤）與寄確認信。規則：簽章錯或審批不存在 → 靜默忽略；寄件人不在 `APPROVER_EMAIL` → 時間軸記「收到非主管的回信（x），已忽略」、不回信（不當跳板）；只處理高風險；非 pending → 回信告知目前狀態；只看引用前的第一個非空行（`stripQuoted` 會切掉 Gmail `On … wrote:` / `在 … 寫道：`、Outlook `寄件者:` / `From:` / 底線分隔、`-----Original Message-----`、`>` 行），先比對拒絕（`不核准`/`不同意`/`拒絕`/`駁回`/`reject`/`no`）再比對核准（`核准`/`同意`/`准`/`approve`/`yes`/`ok`）；看不懂 → 回信請他第一行寫「核准」或「拒絕」、狀態不變。決定走與連結相同的 `recordDecision()`（D1 條件式 `transition`，連結與回信誰先到誰算，後到的回「已經處理過」），成功後 Worker **直接** `APPROVAL_WORKFLOW.get(id).sendEvent()`（失敗時核准的審批記為 failed），決定者記為 `主管（Email 回信：{寄件人}）`。確認信用 `APPROVAL_EMAIL.send({...})` 結構化 API 寄給寄件人（帶 `In-Reply-To` / `References` = 回信的 Message-ID）。Log 只記 `approval.reply` 的 `{approvalId, from, outcome}`，不記信件內容
- **執行身分**：一律用送出者的 MCP token（`session_id`）；OAuth callback 另存 refresh token `mcp-refresh:{session}:{server}`（14 天，`storeMcpTokens`），`getFreshAccessToken` 過期自動續期；斷開連線會一併刪除。原本 access token 過期時 refresh token 會跟著 KV TTL 消失
- **資料**：D1 `approvals`（migration `0003_approvals.sql`），狀態 pending → approved / rejected / expired / failed；approved → executing / failed；executing → done / failed（`transition` 用 `WHERE status IN (...)` 防止重複決定）。`events_json` 是卡片 / 審批頁的時間軸，Workflow 也會寫入
- **本地**：`.dev.vars` 加 `APPROVAL_SECRET`、`APPROVAL_WORKER_URL=http://localhost:8790`；Worker 從 repo 根目錄跑 `npx wrangler dev -c workers/approval-workflow/wrangler.dev.toml --persist-to .wrangler/state --port 8790`（共用 App 的本地 D1；`workers/approval-workflow/.dev.vars` 放同一個 `APPROVAL_SECRET`）。本地不寄信，審批連結與回信地址印在 Worker log（`approval.link` 的 `link` / `replyTo`）。本地模擬回信：`curl -X POST 'http://localhost:8790/cdn-cgi/local/email' --url-query 'from=neo@cloudflare.com' --url-query 'to=<replyTo>' --data-binary @reply.eml`（`wrangler.dev.toml` 的 `APPROVER_EMAIL` 只有 neo@cloudflare.com；確認信內容印在 `approval.reply_confirmation`）。Next 的 3000 埠被占用時，Worker 加 `--var APP_URL:http://localhost:3100` 並 `npx next dev -p 3100`
- **部署狀態（2026-10-26）**：正式 D1 已套 0003；App 與 Worker 都設了同一個 `APPROVAL_SECRET`（`wrangler secret put`）；Worker 已部署到 `https://cf-approval-workflow.neo-cloudflare.workers.dev`（`npx wrangler deploy -c workers/approval-workflow/wrangler.toml`，不走 CI）。審批信寄給 `APPROVER_EMAIL`（逗號分隔，必須也在 `[[send_email]] allowed_destination_addresses`）：neo@cloudflare.com、neokung1225@outlook.com
- **寄信**：用 Cloudflare **Email Sending**，寄件人 `approvals@mail.neokung.work`。`mail.neokung.work` 要在 Dashboard「Compute > Email Service > Email Sending > Onboard Domain」onboard（文件只有 Dashboard 流程；只會在子網域加 DNS 紀錄）。收信（Email Routing）在 apex `neokung.work`：Email Routing 以 zone 為單位，子網域只能在 apex 啟用後再加，所以沒有「只開子網域」的做法（2026-10-27 決定）。原本 apex 的 MX `ms15033002.msv1.invalid` 是 Microsoft 365 / Entra 網域驗證的一次性紀錄（Microsoft 文件：驗證完成後即可刪除），啟用前已刪除；TXT `MS=ms15033002` **保留**。不要碰 `neokung.net`（Azure AD 帳號網域）。寄信失敗不會讓 Workflow 失敗，時間軸會記「寄信失敗：…」（`sendMail` 逐一寄、各自記錄）
- **收信（回信核准）設定**（2026-10-27）：
  1. 刪除 apex 的 Microsoft 佔位 MX（`ms15033002.msv1.invalid`，Email Routing 不允許非 Cloudflare 的 MX，API 回 `2008 Non-Cloudflare MX records exist`）；保留 TXT `MS=ms15033002`
  2. 啟用 Email Routing：`POST /zones/{zone}/email/routing/dns`（body `{}`；帶 `name` 是給子網域用的），會加 3 筆 Cloudflare MX、SPF、DKIM `cf2024-1._domainkey`
  3. 開啟 **Subaddressing**（否則 `approvals+…@` 不會路由到 `approvals@` 的規則）
  4. 部署 Worker：`npx wrangler deploy -c workers/approval-workflow/wrangler.toml`（`addresses = ["approvals@neokung.work"]` 會建立 Email Routing 規則；`[vars] REPLY_DOMAIN = "neokung.work"`）
  5. 上線後實測：觸發一個高風險範例，用 neo@cloudflare.com 或 neokung1225@outlook.com 直接回覆「核准」，確認時間軸出現「主管（Email 回信：…） 已核准」並收到確認信

| 檔案 | 說明 |
|------|------|
| `src/lib/approvals.ts` | 分級、狀態轉換、D1 存取、`decisionRight` |
| `src/lib/approval-token.ts` / `approval-mail.ts` | 簽章連結、審批信 MIME（App 與 Worker 共用） |
| `src/lib/approval-reply.ts` | 回信核准：簽章子地址、引用切除、核准 / 拒絕判斷、`handleReply` |
| `src/lib/approval-service.ts` / `approval-exec.ts` / `approval-route.ts` | 建立審批與呼叫 Worker、執行寫入、API 共用 |
| `src/app/api/approvals/[id]/{route,decision,execute}` | 查詢、核准 / 拒絕、內部執行 |
| `src/app/approvals/[id]` | 主管審批頁 |
| `src/app/components/chat/approval-card.tsx` | 聊天卡片 |
| `workers/approval-workflow` | `ApprovalWorkflow` 與 `/start`、`/event`、`email()`（回信核准） |

## 技術棧

- **前端**: React 19 + Vite + Tailwind CSS 4 + shadcn (new-york style)
- **後端**: Cloudflare Workers
- **AI**: Workers AI via `workers-ai-provider` + Vercel AI SDK (`ai`) + AI Gateway
- **MCP**: `@modelcontextprotocol/sdk` v1.32.1
- **RAG**: AI Search (AutoRAG) 索引 R2 爬蟲資料
- **路由**: React Router v7
- **框架整合**: OpenNext for Cloudflare (`@opennextjs/cloudflare`)
- **部署**: Git push 觸發 CI/CD（見「部署注意事項」）

## UI/UX 規範

- 使用 shadcn 元件庫
- Sidebar 導航：AI Agent、網站爬蟲（含子功能）、Log 瀏覽器
- **Responsive 設計**：桌機完整 Sidebar、手機 Sheet 側滑
- 支援 Dark Mode（Header 切換）
- 繁體中文為主要語言

## 參考專案

- **AI 聊天 UI**: `/Users/neokung/Documents/tce-app/src/app/(dashboard)/tcegpt/chat-interface.tsx`
- **Browser Rendering 介接**: `/Users/neokung/Desktop/CF-Demo/browser-rendering-demo/workers-browser-rendering/src/index.ts`
- **Sidebar 模式**: `/Users/neokung/Documents/tce-app/src/components/app-sidebar.tsx`

## 部署注意事項

### 部署流程
- **正確部署方式**：`git commit` → `git push`，由 CI/CD 自動執行 `opennextjs-cloudflare build && opennextjs-cloudflare deploy`
- **絕對不要**直接執行 `npx wrangler deploy` 或 `npm run deploy`，這會用本地舊的 `.open-next/` 產物覆蓋 CI/CD 部署的最新版本
- 本地 `npm run build` 只是 `next build`，不會產生 `.open-next/` 產物；`opennextjs-cloudflare build` 才會

### Secrets 管理
- `.dev.vars` 中存放本地開發用的 secrets（`CF_API_TOKEN`, `CF_AIG_TOKEN`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`）
- Production secrets 透過 `wrangler secret put <NAME>` 設定，與 `.dev.vars` 的值必須一致
- 如果 production 出現 `Authentication error` (code 10000)，優先檢查 Worker secret 是否與 `.dev.vars` 一致，用 `wrangler secret put` 重新設定
- `wrangler secret list` 可查看已設定的 secrets 清單

### 環境設定
- 確保 `account_id` 設定為 `5efa272dc28e4e3933324c44165b6dbe` (Neo-Cloudflare)
- `wrangler.toml` 的 `[vars]` 放非敏感環境變數，secrets 絕不放在 `[vars]`
- `wrangler.dev.toml` 用於本地開發，不含 `[ai]` binding（會影響 edge-preview proxy）
- `wrangler.toml` 設了 `[placement] region = "aws:ap-northeast-1"`（東京）：中華電信行動（AS17421）等 ISP 有時會把台灣使用者路由到 **HKG**，Worker 與 AI Gateway 就從香港呼叫 Anthropic，而香港不在 Anthropic 支援地區 → `403 forbidden: Request not allowed`（2026-10-14 實測：HKG 0/6 成功、TPE 75/76 成功；Workers AI 模型不受影響）。不要拿掉 placement，也不要改成 `aws:ap-east-1`（香港）

## 協作規範

- **不要自動 push 到 remote**：除非使用者明確說「push」，否則只做本地 commit，不執行 `git push`
- **不要直接 wrangler deploy**：部署只能透過 git push 觸發 CI/CD，禁止本地直接 `wrangler deploy` 或 `npm run deploy`
- **不要建立不必要的檔案**：避免建立 debug endpoint、臨時測試檔等，如果建了必須立即清除
- **修改後先驗證**：改完程式碼後，先在本地 `npm run dev` 測試，確認功能正常再 commit
