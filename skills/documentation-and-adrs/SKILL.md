---
name: documentation-and-adrs
description: "記錄決定和文件，並偵測文件是否從它描述的程式碼漂移。需要記錄架構決定（ADR）或設計選擇背後理由時、改公開 API、出貨功能時、文件可能過期或和程式碼不同步時、評估哪些模組文件仍準確時、或設定檢查防止文件再靜默過期時使用。Records decisions and documentation, detects documentation drift."
---

# 文件與 ADR

## 概觀

記錄決定，不只是程式碼。最有價值的文件抓住*為什麼*——導致決定的上下文、約束和權衡。程式碼顯示建了*什麼*；文件解釋*為什麼這樣建*和*考慮過哪些替代方案*。這個上下文對未來在程式碼庫工作的真人和 agent 都是必需品。

## 何時使用

- 做重大架構決定
- 在競爭方案之間選擇
- 加或改公開 API
- 出貨改變使用者可見行為的功能
- 幫新人（或 agent）onboard 專案
- 發現自己在重複解釋同一件事時

**何時不用：** 不要為顯而易見的程式碼寫文件。不要加只是複述程式碼說的話的註解。不要為拋棄式原型寫文件。

## Architecture Decision Records（ADR）

ADR 抓住重大技術決定背後的理由。它們是你能寫的最高價值文件。

### 何時寫 ADR

- 選框架、函式庫或重大依賴
- 設計資料模型或資料庫 schema
- 選認證策略
- 決定 API 架構（REST vs. GraphQL vs. tRPC）
- 選建置工具、託管平台或基礎設施
- 任何反轉代價高的決定

### 先匹配既有慣例

建 ADR 前，檢查可用的 repo 上下文有沒有已建立慣例——既有 ADR、專案指令、ADR 相關設定或工具（如 `.adr-dir` 檔）。已建立慣例優先於下面預設。匹配：

- **位置和格式**——如 `docs/adr/*.md`、`Documentation/Decisions/*.rst`、MADR 版面或 `adr-tools` 設定。匹配既有目錄、副檔名和標記（Markdown vs reStructuredText）。
- **編號和命名**——延續既有序列和檔名模式（`ADR-004-Title.rst`、`0004-title.md`……）；不要從 001 重來或引入第二套方案。
- **章節標題**——重用專案的標題集，不要強加這個模板的。

可用證據衝突時，攤開衝突而不是靜默引入另一套方案。只有無法建立慣例時才套用下面預設。

### ADR 模板

ADR 存在 `docs/decisions/` 用序號（除非專案已用別的位置——見上）：

```markdown
# ADR-001: Use PostgreSQL for primary database

## Status
Proposed | Accepted | Superseded by ADR-XXX | Deprecated

## Date
2025-01-15

## Context
We need a primary database for the task management application. Key requirements:
- Relational data model (users, tasks, teams with relationships)
- ACID transactions for task state changes
- Support for full-text search on task content
- Managed hosting available (for small team, limited ops capacity)

## Decision
Use PostgreSQL with Prisma ORM.

## Alternatives Considered

### MongoDB
- Pros: Flexible schema, easy to start with
- Cons: Our data is inherently relational; would need to manage relationships manually
- Rejected: Relational data in a document store leads to complex joins or data duplication

### SQLite
- Pros: Zero configuration, embedded, fast for reads
- Cons: Limited concurrent write support, no managed hosting for production
- Rejected: Not suitable for multi-user web application in production

### MySQL
- Pros: Mature, widely supported
- Cons: PostgreSQL has better JSON support, full-text search, and ecosystem tooling
- Rejected: PostgreSQL is the better fit for our feature requirements

## Consequences
- Prisma provides type-safe database access and migration management
- We can use PostgreSQL's full-text search instead of adding Elasticsearch
- Team needs PostgreSQL knowledge (standard skill, low risk)
- Hosting on managed service (Supabase, Neon, or RDS)
```

### ADR 生命週期

```
PROPOSED → ACCEPTED → (SUPERSEDED or DEPRECATED)
```

- **不要刪舊 ADR。** 它們抓住歷史上下文。
- 決定改變時，寫新 ADR 引用並取代舊的。

## 內聯文件

### 何時註解

註解*為什麼*，不是*是什麼*：

```typescript
// BAD: Restates the code
// Increment counter by 1
counter += 1;

// GOOD: Explains non-obvious intent
// Rate limit uses a fixed window that opens on the first request after the
// previous one expires, not on a clock schedule. Known gap: a client can spend
// the full limit just before a reset and again just after (2x in a moment)
if (now - windowStart > WINDOW_SIZE_MS) {
  counter = 0;
  windowStart = now;
}
```

### 何時不要註解

```typescript
// Don't comment self-explanatory code
function calculateTotal(items: CartItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

// Don't leave TODO comments for things you should just do now
// TODO: add error handling  ← Just add it

// Don't leave commented-out code
// const oldImplementation = () => { ... }  ← Delete it, git has history
```

### 記錄已知坑

```typescript
/**
 * IMPORTANT: This function must be called before the first render.
 * If called after hydration, it causes a flash of unstyled content
 * because the theme context isn't available during SSR.
 *
 * See ADR-003 for the full design rationale.
 */
export function initializeTheme(theme: Theme): void {
  // ...
}
```

## API 文件

公開 API（REST、GraphQL、函式庫介面）：

### 內聯型別（TypeScript 首選）

```typescript
/**
 * Creates a new task.
 *
 * @param input - Task creation data (title required, description optional)
 * @returns The created task with server-generated ID and timestamps
 * @throws {ValidationError} If title is empty or exceeds 200 characters
 * @throws {AuthenticationError} If the user is not authenticated
 *
 * @example
 * const task = await createTask({ title: 'Buy groceries' });
 * console.log(task.id); // "task_abc123"
 */
export async function createTask(input: CreateTaskInput): Promise<Task> {
  // ...
}
```

### REST API 用 OpenAPI / Swagger

```yaml
paths:
  /api/tasks:
    post:
      summary: Create a task
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateTaskInput'
      responses:
        '201':
          description: Task created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'
        '422':
          description: Validation error
```

## README 結構

每個專案應有涵蓋這些的 README：

```markdown
# Project Name

One-paragraph description of what this project does.

## Quick Start
1. Clone the repo
2. Install dependencies: `npm install`
3. Set up environment: `cp .env.example .env`
4. Run the dev server: `npm run dev`

## Commands
| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm test` | Run tests |
| `npm run build` | Production build |
| `npm run lint` | Run linter |

## Architecture
Brief overview of the project structure and key design decisions.
Link to ADRs for details.

## Contributing
How to contribute, coding standards, PR process.
```

## Changelog 維護

出貨功能：

```markdown
# Changelog

## [1.2.0] - 2025-01-20
### Added
- Task sharing: users can share tasks with team members (#123)
- Email notifications for task assignments (#124)

### Fixed
- Duplicate tasks appearing when rapidly clicking create button (#125)

### Changed
- Task list now loads 50 items per page (was 20) for better UX (#126)
```

## 給 Agent 的文件

AI agent 上下文的特別考量：

- **CLAUDE.md / rules 檔**——記錄專案慣例讓 agent 遵循
- **Spec 檔**——保持 spec 更新讓 agent 建對東西
- **ADR**——幫 agent 理解過去決定為什麼做（防止重新決定）
- **內聯坑**——防止 agent 掉進已知陷阱

## 散文審查

技術內容檢查後，為使用它的人審散文。更清楚的措辭不能改變決定或它的限制。

1. 標出編輯後必須存活的細節：名稱、數字和單位、指令、路徑、連結、條件、權衡和不確定性。對照可用程式碼和決策上下文檢查；無法佐證的標記出來。
2. 用讀者需要的具體資訊取代套話開場、宣傳形容詞和重複摘要。不要用編造範例或更強保證取代無依據宣稱。保留必要的技術重複和專案已建立術語。
3. 編輯後文件和原文及來源比對。還原任何丟失的限定語或警告，驗證指令和程式碼範例仍如文件運作，並解釋任何未解決的事實問題而不是把它拋光。

## 文件漂移

寫時為真的文件在程式碼前進後仍讀起來像權威。文件可能過期時，從版本控制判斷，不是從文件聽起來多自信：

```bash
code=$(git log -1 --format=%H -- src/rate-limiter.js)
doc=$(git log -1 --format=%H -- docs/rate-limiter.md)
shallow=$(git rev-parse --git-path shallow)
if [ -z "$code" ] || [ -z "$doc" ]; then echo "can't tell: no commit touches one of the paths"
elif [ -f "$shallow" ] && grep -qx -e "$code" -e "$doc" "$shallow"; then
  echo "can't tell: shallow boundary commit, older history was not fetched"
elif [ "$code" = "$doc" ]; then echo "current: changed together"
elif git merge-base --is-ancestor "$doc" "$code"; then echo "stale: code changed after the doc"
elif git merge-base --is-ancestor "$code" "$doc" ]; then echo "current: doc changed after the code"
else echo "can't tell"; fi
```

無序歷史（分歧分支、rebase、被淺邊界切開的一對）意味著「can't tell」。說那個；絕不報成 current。淺 clone 在邊界失效，git 把最舊抓到的 commit 當 root：每個最後改動在截斷之下的路徑都解析到那個 commit，兩個這樣的路徑比較相等，檢查對從未一起動的檔案報「current: changed together」。`--depth 1` 時邊界是 tip，所以每個路徑都解析到它。兩個 commit 都比邊界新時，檢查讀的東西都沒被切掉，正常答案成立，所以不要因為 clone 淺就放棄。CI checkout 預設是淺的，答案重要時先要歷史（`git fetch --unshallow`）再回答。兩個空答案——改名的路徑、typo、未追蹤檔——也不是共享變更的證據。

更正有 changelog 的文件時，附一條說明為什麼改的帶日期條目。絕不重寫或壓縮舊條目：git 保留舊文字，但 log 是理由的唯一紀錄。

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「程式碼自我文件化」 | 程式碼顯示是什麼。它不顯示為什麼、拒絕了哪些替代方案、適用哪些約束。 |
| 「API 穩定後再寫文件」 | 文件化讓 API 更快穩定。文件是設計的第一個測試。 |
| 「沒人讀文件」 | Agent 讀。未來工程師讀。三個月後的你讀。 |
| 「ADR 是開銷」 | 10 分鐘 ADR 防止六個月後關於同一決定的 2 小時辯論。 |
| 「註解會過期」 | *為什麼*的註解穩定。*是什麼*的註解會過期——所以你只寫前者。 |
| 「我順便整理 changelog」 | Git 裝舊文字；log 裝理由。重寫它摧毀理由的唯一副本且什麼都不保留。 |

## 警訊

- 沒有書面理由的架構決定
- 沒有文件或型別的公開 API
- README 沒解釋怎麼跑專案
- 註解掉的程式碼而不是刪除
- 掛了好幾週的 TODO 註解
- 有重大架構選擇的專案沒有 ADR
- 複述程式碼而非解釋意圖的文件
- 被重寫而非追加的 changelog
- 文件和它的程式碼 commit 順序無法判定卻被稱為 current

## 驗證

文件化後：

- [ ] 所有重大架構決定都有 ADR
- [ ] README 涵蓋 quick start、指令和架構概觀
- [ ] API 函式有參數和回傳型別文件
- [ ] 已知坑在重要處內聯記錄
- [ ] 沒有殘留註解掉的程式碼
- [ ] Rules 檔（CLAUDE.md 等）是最新且準確的
- [ ] 散文編輯保留來源細節、決策權衡和限定語，沒有加無依據保證
- [ ] Changelog 是追加而非重寫
- [ ] 過期無法判定的文件報「can't tell」，不是 current

> 改編自 addyosmani/agent-skills 的 documentation-and-adrs skill（MIT License）。
