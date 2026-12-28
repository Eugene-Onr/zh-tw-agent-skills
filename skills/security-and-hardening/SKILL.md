---
name: security-and-hardening
description: "強化程式碼抵禦漏洞。在稽核輸入處理器的漏洞、處理使用者輸入、認證、資料儲存或外部整合時使用，或在檢查登入流程是否安全抵禦 OWASP Top Ten 時使用。在建置任何接受不可信資料、管理使用者 session 或 session cookie、或與第三方服務互動的功能時使用。在稽核依賴的已知漏洞、分診套件管理器 audit 結果、或評估新套件的供應鏈風險時使用。涉及個人資料或隱私合規（GDPR、CCPA）時使用。Hardens code against vulnerabilities."
---

# 安全性與強化

## 概觀

Web 應用程式的安全優先開發實務。把每個外部輸入當敵意、每個密鑰當聖物、每個授權檢查當必須。安全不是一個階段——它是碰觸使用者資料、認證或外部系統的每一行程式碼上的約束。

## 何時使用

- 建置任何接受使用者輸入的東西
- 實作認證或授權
- 儲存或傳輸敏感資料
- 與外部 API 或服務整合
- 新增檔案上傳、webhook 或 callback
- 處理付款或 PII 資料

## 流程：先威脅建模

沒有威脅模型就硬接上的控制是猜測。強化之前，花五分鐘像攻擊者一樣思考：

1. **畫出信任邊界。** 不可信資料在哪裡進入你的系統？HTTP 請求、表單欄位、檔案上傳、webhook、第三方 API、訊息佇列，以及 **LLM 輸出**——加上看起來內部、其實是 OS 給你的值：另一個 process 的 command line 或環境變數、共享磁碟上的檔名、job payload 裡的路徑。信任跟隨的是*誰寫的*這個值，不是哪個管道送來的。每個邊界都是攻擊面。
2. **點名資產。** 什麼值得偷或弄壞？憑證、PII、付款資料、管理員操作、金錢移動。
3. **對每個邊界跑 STRIDE**——是一個快速透鏡，不是儀式：

| 威脅 | 問 | 典型緩解 |
|------|-----|----------|
| **S**poofing 冒充 | 有人能冒充使用者/服務嗎？ | 認證、簽章驗證 |
| **T**ampering 篡改 | 資料在傳輸或靜態時能被改嗎？ | 完整性檢查、參數化查詢、HTTPS |
| **R**epudiation 抵賴 | 動作之後能否被否認？ | 安全事件稽核日誌 |
| **I**nformation disclosure 資訊洩漏 | 資料會外洩嗎？ | 加密、欄位 allowlist、通用錯誤 |
| **D**enial of service 阻斷服務 | 能被壓垮嗎？ | Rate limiting、輸入大小上限、timeout |
| **E**levation of privilege 提權 | 使用者能拿到不該有的權限嗎？ | 授權檢查、最小權限 |

4. **用例旁邊寫濫用案例。** 對每個功能問「我要怎麼濫用它？」——然後把它當第一個測試。

如果你說不出一個功能的信任邊界，你還沒準備好保護它。這就是 OWASP **A06:2025 Insecure Design**——大多數入侵始於設計，不是程式碼。

## 三層邊界系統

### 永遠做（無例外）

- 在系統邊界（API route、表單處理器）**驗證所有外部輸入**
- **所有資料庫查詢參數化**——絕不把使用者輸入串進 SQL
- **編碼輸出**防 XSS（用框架自動跳脫，不要繞過它）
- 所有外部通訊用 **HTTPS**
- 用 bcrypt/scrypt/argon2 **雜湊密碼**（絕不存明文）
- 設**安全標頭**（CSP、HSTS、X-Frame-Options、X-Content-Type-Options）
- Session 用 **httpOnly、secure、sameSite cookies**
- 每次發佈前對已 commit 的 lockfile 跑偵測到的套件管理器原生 audit

### 先問（需要人工核准）

- 新增認證流程或改認證邏輯
- 儲存新的敏感資料類別（PII、付款資訊）
- 新增外部服務整合
- 改 CORS 設定
- 新增檔案上傳處理器
- 修改 rate limiting 或 throttling
- 授予提升的權限或角色

### 絕不做

- **絕不把密鑰 commit** 進版本控制（API key、密碼、token）
- **絕不記敏感資料**（密碼、token、完整信用卡號）
- **絕不把客戶端驗證**當安全邊界
- **絕不為了方便關掉安全標頭**
- **絕不用 `eval()` 或 `innerHTML`** 處理使用者提供的資料
- **絕不把 session 存在客戶端可存取的儲存**（auth token 用 localStorage）
- **絕不對使用者暴露 stack trace** 或內部錯誤細節

## 強化控制

下面規則是流程；每條的具體實作在上游 `references/hardening-patterns.md`。寫到那段程式碼時再開對應章節，不是提前。

### Injection、XSS 和存取控制

- 每個查詢都參數化。絕不用輸入字串建 SQL、NoSQL 或 shell 指令。
- 輸出走框架自動跳脫。如果躲不掉 raw HTML，先用 allowlist sanitizer 消毒。
- 每個請求都檢查**授權**，不只是認證：已認證的使用者必須擁有、或被允許操作那個特定資源（A01:2025，IDOR）。

模式：上游 hardening-patterns.md 的 Injection、XSS、Access control 章節。

### 認證與 Session

- 用 bcrypt（≥12 rounds）、scrypt 或 argon2 雜湊密碼。Session secret 來自環境變數，絕不來自程式碼。
- Session cookie 是 `httpOnly`、`secure`、`sameSite: 'lax'` 或 `'strict'`（CSRF 防禦；`'none'` 會在跨站請求送出 cookie），`maxAge` 有上限。

### 標頭、CORS 和回應

- 每個回應都設安全標頭（helmet 或框架等價物）；CSP 從 `default-src 'self'` 開始、收緊而不是放寬。
- CORS 限制在設定檔的明確 origin 清單。絕不用 `*` 加 credentials。
- 回應前剝掉敏感欄位（`passwordHash`、reset token）。錯誤 body 用通用訊息；內部細節只進 server log。

### 輸入驗證與上傳

- 在邊界用 schema 驗證：allowlist 形狀、長度、enum、格式。用 422 加結構化細節拒絕；下游程式碼只用解析後、有型別的值。
- 上傳：allowlist MIME type、限大小、需要時驗證內容（magic bytes）。副檔名證明不了任何事。

### 伺服器端 fetch（SSRF）

任何使用者能影響的 URL——webhook、URL 匯入、圖片代理、連結預覽——都可能被指向內部服務。Allowlist scheme 和 host，解析**所有** DNS 紀錄並拒絕任何私有或保留位址（loopback、link-local `169.254.169.254`、private、unique-local，IPv4 和 IPv6 都算），並禁止 redirect。這個檢查仍有 DNS-rebinding TOCTOU 缺口：高風險面要釘住解析後的 IP，或在前面放過濾 agent。

### 衍生路徑上的破壞性操作

刪除、搬移或覆寫的安全性只取決於命名目標的值，而信任跟隨*誰寫的*那個值，不是哪個管道送來的：另一個 process 的 command line 和表單欄位一樣是攻擊者可控的。形狀檢查證明的是格式正確，不是授權。在呼叫之前三項都要：解析後的目標（symlink 已解析）在 **allowlist 根目錄**之下；至少在根目錄**之下一層**；並帶有**操作前讀到的所有權證據**。拒絕時記下被拒的目標然後停手；絕不 fallback 到更寬的預設路徑。

為什麼檢查比看起來弱（marker 自我證明、check/use race）：上游 hardening-patterns.md 的 Destructive paths 章節。可運作的程式碼：上游 `references/shared/security-checklist.md`。

### Rate Limiting

整體限制 API、嚴格限制 auth 端點（約每 15 分鐘 10 次嘗試）。超過一個 process 服務流量時，記憶體內計數器會靜默變成 `max × instances`，或在 serverless 上根本不響：用共享儲存支撐 limiter。

### 密鑰

密鑰來自環境變數。`.env.example` 帶佔位符 commit；真的 `.env*` 檔案和金鑰材料 gitignore；commit 前 grep staged diff。**到達遠端的密鑰落地那一刻就算外洩：先輪替，再清歷史。**

### 依賴與供應鏈

1. **找出安裝邊界和管理器。** 用擁有 lockfile 的 workspace 根目錄；只有當獨立的巢狀專案在該 workspace 之外時才用它。`packageManager`（如有）、lockfile 和 CI 三方要一致；不一致或有競爭 lockfile 就停。釘住管理器版本。
2. **第一次執行前擋下依賴腳本。** 用腳本停用或文件化的 fail-closed 政策 bootstrap，檢查待執行的腳本來源，只核准最小必要，commit 政策，再用乾淨的 frozen/immutable install 驗證。絕不 blanket-approve。
3. **每次發佈前對已 commit 的 lockfile 跑原生 audit。** 按**可達性**（runtime、build、test、deploy 路徑）分診 critical/high 並修可用性。絕不自動套用強制修復（`npm audit fix --force` 或等價物），因為強制修復可能跨越宣告的依賴範圍；先預覽、讀 changelog、逐一測試升級。每個延後都附理由和複審日期。
4. **Audit 只比對已知 advisory。** 它們抓不到新惡意或 typosquat 套件（`cross-env` vs `crossenv`）。新依賴、lockfile diff 和腳本政策變更要一起審：擁有者、維護狀況、發佈年齡、出處、傳遞依賴圖。支援的地方驗證 registry 簽章（`npm audit signatures`、`pnpm audit signatures`），把缺席當成要調查的訊號，不是自動證明被攻破（A03:2025，LLM03）。

分診決策樹：上游 hardening-patterns.md 的 Dependency audit triage。管理器矩陣和 install-script 閘門：上游 `references/shared/security-checklist.md`。

### 個人資料與隱私

強化問「攻擊者讀得到嗎？」隱私問「我們*該不該*持有它、持有多久？」最便宜的保護、外洩和合規對象是你從沒收集的資料；把個人資料當成要最小化的負債。

- **新增欄位時分類**（非個人、PII、敏感）並分別處理。找不到的資料你無法保護，也無法履行刪除請求。
- **只對明確目的收集。**「之後可能有用」是潛在的外洩範圍，不是目的。PII 不進遙測（`observability-and-instrumentation` skill 從營運側講同一點）。
- **一開始就設定保留期限，然後真的刪。** 每個個人資料儲存都需要 TTL 和可運作的刪除路徑，包括備份、快取、搜尋索引和分析副本。
- **支援你轄區要求的資料主體權利**（GDPR、CCPA 及同類）：匯出、更正、刪除。設計 schema 讓使用者資料可被找到、可被抹除，而不是不可逆地塗抹到各系統。
- **同意閘門控制收集和第三方分享，且可稽核。** 把 PII 送給分析、廣告或 LLM 廠商就是分享；廠商需要資料處理協議。把區域做成可設定的政策，不是硬編碼假設。

分類表：上游 hardening-patterns.md 的 Data classification。隱私事件啟動外洩通報時鐘；用 `debugging-and-error-recovery` skill 跑 postmortem。

### AI / LLM 功能

呼叫 LLM——聊天機器人、摘要器、agent、RAG——新增攻擊面；對照 [OWASP Top 10 for LLM Applications (2025)](https://genai.owasp.org/llm-top-10/) 對應：

- **模型輸出是不可信輸入**（LLM05）。絕不進 `eval`、SQL、shell、`innerHTML` 或檔案路徑；防禦性解析、對 schema 驗證、然後編碼。
- **Prompt 可被劫持**（LLM01）。context 裡的不可信文字——使用者訊息、抓回的頁面、PDF——可以帶指令。System prompt 不是安全邊界；在程式碼裡執行權限。
- **把密鑰、其他租戶資料和完整 system prompt 留在 context window 外**（LLM02、LLM07）；限制工具權限、驗證每個工具參數、確認破壞性動作（LLM06）；限制 token、請求頻率和遞迴深度（LLM10）；RAG embedding 按租戶分區、文件索引前驗證（LLM08）。

模式：上游 hardening-patterns.md 的 LLM output handling 章節。

## 審查檢查清單

簽核之前走一遍上游 `references/shared/security-checklist.md`：涵蓋認證、授權、輸入、資料保護與隱私、標頭與 CORS、依賴與供應鏈、AI/LLM、錯誤處理，加上 OWASP 速查表。

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「這是內部工具，安全不重要」 | 內部工具也會被攻破。攻擊者鎖定最弱的一環。 |
| 「之後再加安全」 | 安全事後補救的難度是內建的 10 倍。現在就加。 |
| 「沒人會想利用這個」 | 自動掃描器會找到它。靠隱蔽的安全不是安全。 |
| 「框架會處理安全」 | 框架提供工具，不提供保證。你還是得正確使用它們。 |
| 「只是原型」 | 原型會變正式。從第一天就養安全習慣。 |
| 「這裡做威脅建模太殺雞用牛刀」 | 五分鐘的「我要怎麼攻擊這個？」能防住之後任何控制都補不了的設計缺陷。 |
| 「只是 LLM 輸出，只是文字」 | 那個「文字」可以是 SQL 陳述式、script tag 或 shell 指令。當不可信輸入處理。 |
| 「audit 過了，所以依賴安全」 | Audit 比對已知 advisory。它偵測不到新惡意套件，也不能讓未審查的 install script 安全執行。 |
| 「先收起來，之後可能需要」 | 你不持有的資料無法被外洩、被傳票或被誤刪。「可能需要」是外洩範圍，不是目的。 |
| 「刪除請求手動處理就好」 | 手動抹除會漏掉備份、快取和分析副本。如果 schema 找不到使用者資料，你就無法履行請求——設計時就要顧。 |
| 「合規是法務的事，不是我們的」 | 匯出、刪除、保留和同意是 schema 和程式碼。把 PII 塗到十個系統之後法務也補不上。 |

## 警訊

- 使用者輸入直接進資料庫查詢、shell 指令或 HTML 渲染
- 目標來自 payload、設定值或另一個 process command line 的刪除/搬移/覆寫，只靠路徑形狀檢查把關
- 程式碼或 commit 歷史裡的密鑰
- 沒有認證或授權檢查的 API 端點
- 缺 CORS 設定或萬用（`*`）origin
- auth 端點沒有 rate limiting，或一個記憶體 limiter 擋在多個實例前面
- 對使用者暴露 stack trace 或內部錯誤
- 有已知 critical 漏洞的依賴、同一安裝邊界有競爭 lockfile、不可重現的安裝、或 blanket-approved 腳本
- 伺服器 fetch 使用者提供的 URL 而沒有 allowlist（SSRF）
- LLM/模型輸出進查詢、DOM、shell 或 `eval`
- 密鑰、PII 或完整 system prompt 放進 LLM context window
- 沒有明確目的、保留期限或刪除路徑就收集的個人資料
- 沒有同意或資料處理協議就把 PII 送給分析/廣告/LLM 廠商
- 「刪除帳號」只翻旗標、個人資料還留在各儲存和備份裡

## 驗證

實作安全相關程式碼之後：

- [ ] 原生 audit 沒有未緩解的可達 critical/high 發現；CI 保留權威 lockfile 並擋下未審查的依賴腳本
- [ ] 原始碼和 git 歷史沒有密鑰
- [ ] 所有使用者輸入在系統邊界驗證
- [ ] 破壞性檔案系統操作先解析 symlink，再驗證 allowlist 根目錄、最小深度和所有權才執行
- [ ] 每個受保護端點都檢查認證和授權
- [ ] 回應有安全標頭（用瀏覽器 DevTools 查）
- [ ] 錯誤回應不暴露內部細節
- [ ] auth 端點 rate limiting 生效，多實例時由共享儲存支撐
- [ ] 伺服器端 URL fetch 對 allowlist 驗證（無 SSRF）
- [ ] LLM/模型輸出使用前驗證並編碼（有 AI 功能時）
- [ ] 個人資料有分類、最小化到明確目的、有保留期限
- [ ] 刪除和匯出請求端到端可運作（含備份、快取和分析副本）

> 改編自 addyosmani/agent-skills 的 security-and-hardening skill（MIT License）。
