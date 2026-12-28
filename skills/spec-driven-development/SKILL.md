---
name: spec-driven-development
description: "寫程式碼前先建規格。開始新專案、功能或重大變更且尚無規格時使用。起草 PRD 或需求文件、需求不清楚或只有模糊想法時使用。單一需求橫跨數個可獨立測試的能力、需要拆成能力地圖時使用。演進已上線的規格——界定 V1 範圍、把想法延後到 V2 backlog、或為既有功能的變更寫 follow-up spec 時使用。Creates specs before coding."
---

# Spec 驅動開發

## 概觀

寫任何程式碼之前，先寫一份結構化規格。規格是你和人類工程師之間的共享真相來源——它定義我們在建什麼、為什麼、以及怎麼知道完成了。沒有規格的程式碼是猜測。

## 何時使用

- 開始新專案或功能
- 需求模糊或不完整
- 變更碰到多個檔案或模組
- 你正要做架構決定
- 任務實作要超過 30 分鐘

**何時不用：** 單行修復、錯字更正、或需求明確且自足的變更。

## 閘門式流程

Spec 驅動開發有四個階段，前面是 scope check（Phase 0），只在一個請求捆綁數個可獨立測試的能力時啟動。當前階段沒被驗證前，不進下一階段。

```
規格 ──→ 計畫 + 任務 ──→ 實作
  │          │              │
  ▼          ▼              ▼
 人類審查   人類審查      人類審查
```

### Phase 0：Scope 檢查

大多數請求描述一個能力。如果是這樣，跳過這階段直接到 Specify——Phase 0 是為例外存在，不是規則，它對單能力功能不設階層。

**偵測。** 單一需求捆綁數個可獨立測試的能力時，先拆解再規格化：

- 需求點名了有自己消費者或資料的不同能力（如 identity、billing、notifications、reporting）
- 驗收條件聚成可以分別出貨和驗證的群組
- 某個能力可以被砍或替換而不重寫其他的需求

**寫任何 spec 前先提能力地圖。** 小而可審——一張模組表加一個建置順序，不是專案計畫：

```markdown
# Capability Map: [Initiative Name]

| Module id | Responsibility | Depends on |
|---|---|---|
| identity | Accounts, sessions, SSO | — |
| billing | Plans, invoices, payments | identity |
| notifications | Email and webhook fan-out | identity |
| reporting | Usage dashboards | billing, notifications |

Build order: identity → billing, notifications → reporting
```

- **穩定模組 id。** Kebab-case，選一次，initiative 中途絕不改名。Specs、plans 和下游指令用這些 id 選工作，而不是猜哪個 spec 在生效。
- **依賴方向，無環。** 箭頭單向。如果兩個模組互相需要，它們就是一個模組。
- **介面在邊界。** 地圖記錄 `billing` 依賴 `identity`；兩者間的契約屬於 provider 模組的 spec（設計它見 `api-and-interface-design`）。

**地圖和每個階段一樣有閘門。** 人類審查模組邊界、依賴方向和建置順序，之後才寫任何模組 spec。地圖錯了很貴；審十行不貴。

**然後逐模組遞迴。** 按依賴順序對每個模組跑 Specify → Plan → Tasks → Implement。每個模組拿自己的 spec，範圍限於該模組的目標、邊界和成功條件。核准的地圖存為 `spec/capability-map.md`，每個模組的 spec 放旁邊 `spec/` 下，用模組 id 命名（`spec/SPEC-identity.md`、`spec/SPEC-billing.md`）——`/build` 已接受 `spec/` 下的 spec，根目錄保持乾淨——地圖，不是檔名猜測，才是「什麼存在」的索引。

### Phase 1：規格化

從高層願景開始。問人類釐清問題直到需求具體。

**立即攤開假設。** 寫任何 spec 內容之前，列出你在假設什麼：

```
ASSUMPTIONS I'M MAKING:
1. This is a web application (not native mobile)
2. Authentication uses session-based cookies (not JWT)
3. The database is PostgreSQL (based on existing Prisma schema)
4. We're targeting modern browsers only (no IE11)
→ Correct me now or I'll proceed with these.
```

不要默默填進模糊需求。Spec 的全部目的就是在程式碼寫出來*之前*攤開誤解——假設是最危險的誤解形式。

**寫一份涵蓋六個核心區域的 spec 文件：**

1. **目標**——我們在建什麼、為什麼？使用者是誰？成功長什麼樣？

2. **指令**——完整可執行指令帶旗標，不只是工具名。
   ```
   Build: npm run build
   Test: npm test -- --coverage
   Lint: npm run lint -- --fix
   Dev: npm run dev
   ```

3. **專案結構**——原始碼放哪、測試放哪、文件屬於哪。
   ```
   src/           → Application source code
   src/components → React components
   src/lib        → Shared utilities
   tests/         → Unit and integration tests
   e2e/           → End-to-end tests
   docs/          → Documentation
   ```

4. **程式碼風格**——一段真實程式碼片段勝過三段描述風格的文字。含命名慣例、格式規則和好輸出範例。

5. **測試策略**——什麼框架、測試放哪、覆蓋率期望、哪些測試層級管哪些關切。

6. **邊界**——三層系統：
   - **永遠做：** commit 前跑測試、遵循命名慣例、驗證輸入
   - **先問：** 資料庫 schema 變更、加依賴、改 CI 設定
   - **絕不做：** commit 秘密、編輯 vendor 目錄、未核准就刪失敗測試

**Spec 模板：**

```markdown
# Spec: [Project/Feature Name] — V[N]

## Objective
[What we're building and why. User stories or acceptance criteria.]

## Tech Stack
[Framework, language, key dependencies with versions]

## Commands
[Build, test, lint, dev — full commands]

## Project Structure
[Directory layout with descriptions]

## Code Style
[Example snippet + key conventions]

## Testing Strategy
[Framework, test locations, coverage requirements, test levels]

## Boundaries
- Always: [...]
- Ask first: [...]
- Never: [...]

## Success Criteria
[How we'll know this is done — specific, testable conditions]

## Out of Scope (Deferred)
[Ideas explicitly excluded from this version — the V2 backlog. One line each: what, and why it's deferred.]

## Open Questions
[Anything unresolved that needs human input]
```

**外部 spec 工具：** 這個流程格式無關。如果專案已用 OpenSpec 或其他規格系統，保留那個系統的產物格式和儲存慣例，不要建重複的 `SPEC.md`。這個 skill 擁有釐清、內容和核准閘門；外部工具擁有核准的 spec 怎麼表示。

**把指令重構成成功條件。** 收到模糊需求時，轉譯成具體條件：

```
REQUIREMENT: "Make the dashboard faster"

REFRAMED SUCCESS CRITERIA:
- Dashboard LCP < 2.5s on 4G connection
- Initial data load completes in < 500ms
- No layout shift during load (CLS < 0.1)
→ Are these the right targets?
```

這讓你能迴圈、重試、朝明確目標解題，而不是猜「更快」是什麼意思。

**寫完 spec 就停（關鍵）。** Spec 存檔後：

1. 摘要它並列出任何 Open Questions。
2. 請人類核准或要求修改。
3. **立即結束你的回合。** 不要開始 Phase 2、不要呼叫 `planning-and-task-breakdown`、不要在這回合寫程式碼。規劃只在後續回合人類核准 spec 之後開始。

### Phase 2：計畫

有了驗證過的 spec，產生技術實作計畫：

1. 識別主要元件和它們的依賴
2. 決定實作順序（什麼必須先建）
3. 記下風險和緩解策略
4. 識別什麼能平行建、什麼必須序列
5. 定義階段間的驗證檢查點

> 依賴圖映射和垂直切片機制見 `planning-and-task-breakdown`；它是正典來源。上面的項目是輕量摘要；若有出入，以 `planning-and-task-breakdown` 為準。
>
> **輸出慣例：** 計畫存到 `tasks/plan.md`，任務清單記到 `planning-and-task-breakdown` 定義的任務清單目標（預設 `tasks/todo.md`；專案可指定外部追蹤器）。不存在就建 `tasks/`。下游指令（`/build` 等）預期這些預設。

計畫應該可審查：人類能讀它說「對，那是正確做法」或「不，改 X」。

Phase 2 和 3 共享一次審查：一起提供計畫和任務清單，等核准才進 Phase 4。

### Phase 3：任務

把計畫拆成離散、可實作的任務：

- 每個任務應能在單一專注 session 完成
- 每個任務有明確驗收條件
- 每個任務含驗證步驟（測試、建置、手動檢查）
- 任務按依賴排序，不是按感知的重要性
- 沒有任務應需要改超過約 5 個檔案

> 完整的任務切大小和依賴排序機制見 `planning-and-task-breakdown`；它是正典來源。下面模板是輕量內嵌形式；若有出入，以 `planning-and-task-breakdown` 為準。

**任務模板：**
```markdown
- [ ] Task: [Description]
  - Acceptance: [What must be true when done]
  - Verify: [How to confirm — test command, build, manual check]
  - Files: [Which files will be touched]
```

### Phase 4：實作

一次一個任務執行，遵循 `incremental-implementation` 和 `test-driven-development`。用 `context-engineering` 在每一步只載入需要的 spec 段落和原始檔，而不是把整份 spec 灌給 agent。

## 讓 Spec 保持活著

Spec 是活文件，不是一次性產物：

- **決定改變時更新**——發現資料模型需要改，先更新 spec，再實作。
- **範圍改變時更新**——加進或砍掉的功能應反映在 spec。
- **Commit spec**——spec 和程式碼一起進版本控制。
- **PR 引用 spec**——每個 PR 連回它實作的 spec 段落。

## Spec 演進：V1 界定和後續變更

一份 spec 描述一個版本的工作。新想法和上線後變更不擴充它——它們排在它後面。

### 明確界定每個版本

在標題標 spec 描述的版本（`# Spec: Invoice Pipeline — V1`）。已出貨 delta 折回時升版本——標籤永遠說明 spec 描述的是系統的哪個版本，讓「那是 V2 想法」成為客觀判斷而不是建置中途的感覺。

規格化時，進不了這個版本的想法放 **Out of Scope (Deferred)**——被收錄，不是遺失。這讓 V1 邊界可執行：實作期間，spec 需求裡沒有的任何東西都出界，即使它寫在同一個檔案的 Deferred 下。建置中途來的想法停進 Deferred 清單繼續；re-scoping 發生在版本之間，不在版本之中。

### 後續變更拿 delta spec

Spec 出貨後，新需求——換儲存引擎、把手動步驟換成 OCR、把延後的 V2 項目提前——拿自己的小 spec，而不是手改已出貨的那份。Delta spec 只涵蓋改變的部分：

```markdown
# Spec Delta: [Change Name]

Status: proposed

## Objective
[The change and why. Which deferred item or new requirement this implements.]

## Current Behavior
[What exists today — link the relevant section of the original spec.]

## New Behavior
[What will be true after the change.]

## Success Criteria
[Specific, testable conditions — including what must NOT change.]

## Boundaries
[Only deltas from the original spec's boundaries; everything else inherits.]
```

存在原 spec 旁邊（如 `SPEC.md` 旁的 `SPEC-postgres-migration.md`），跑同樣的閘門流程：人類審查，然後計畫、任務、實作。下游指令知道這個慣例——`/build auto` 接受根目錄的 `SPEC-<change>.md` 當後續變更的 spec，並在 clean-baseline 檢查中把它當規劃產物。每個 delta spec 一個變更——讓每個計畫/建置週期小而可審。

變更出貨後，把結果折回原 spec（依「讓 Spec 保持活著」）讓它維持是「現況是什麼」的真相來源，並把 delta 的 `Status:` 行改成 `Status: implemented` 標記它已實作。原 spec 永遠描述現行系統；delta spec 描述過渡。

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「這很簡單，不用 spec」 | 簡單任務不需要*長* spec，但還是需要驗收條件。兩行 spec 就行。 |
| 「寫完程式碼再寫 spec」 | 那是文件不是規格。Spec 的價值在程式碼*之前*強制清楚。 |
| 「Spec 會拖慢我們」 | 15 分鐘的 spec 防止數小時重做。15 分鐘瀑布勝過 15 小時除錯。 |
| 「需求反正會變」 | 所以 spec 是活文件。過時的 spec 仍好過沒有 spec。 |
| 「使用者知道自己要什麼」 | 即使清楚的請求也有隱含假設。Spec 攤開那些假設。 |
| 「這個想法好，我摺進目前的 spec」 | 建置中途擴範圍是 V1 延遲的方式。停進 Out of Scope (Deferred)——被收錄但不擴大本輪。 |
| 「功能已有 spec，我直接改它」 | 出貨的 spec 描述現況。Delta spec 讓變更能獨立審查；原 spec 在變更出貨後更新，不是之前。 |
| 「這是一大功能，拆開是開銷」 | 驗收條件聚成可獨立測試的群組時，單體 spec 強迫每個下游任務對整份契約推理。十行能力地圖是便宜替代。 |
| 「規劃時再拆」 | 規劃在 spec 內切任務。到那時過大的產物已存在——模組邊界和依賴方向必須在 spec 寫之前決定，不是之後。 |

## 警訊

- 沒有任何書面需求就開始寫程式碼
- 在釐清「完成」是什麼之前問「我該直接開始建嗎？」
- 實作任何 spec 或任務清單沒提到的功能
- 沒有記錄就做架構決定
- 因為「建什麼很明顯」而跳過 spec
- V1 需求在實作中途因為新想法直接寫進 spec 而膨脹
- 已出貨功能的變更沒有 spec，因為「該功能已有一份」
- 同一回合寫完 spec 就開始計畫或程式碼
- 一份 spec 的需求橫跨數個可獨立測試的能力
- 沒有先核准能力地圖，模組邊界或建置順序在實作時被隱含決定

## 驗證

進實作前確認：

- [ ] Spec 涵蓋六個核心區域（完整 spec；delta spec 只涵蓋變更影響的區域——至少目標、成功條件和邊界 delta——其餘從原 spec 繼承）
- [ ] 人類已審查並核准 spec
- [ ] 存 spec 後回合就結束；核准在後續回合來
- [ ] 成功條件具體且可測試
- [ ] 邊界（Always/Ask First/Never）已定義
- [ ] Spec 存到 repo 裡的檔案
- [ ] 本版本砍掉的想法收錄在 Out of Scope (Deferred)，不是靜默丟棄或靜默納入
- [ ] 如果是已出貨 spec 的變更，是引用原 spec 的 delta spec，不是重寫它
- [ ] 如果請求捆綁數個可獨立測試的能力，任何模組 spec 寫出前已核准能力地圖（模組 id、依賴方向、建置順序）
- [ ] 每個模組 spec 都能追到核准地圖裡的模組 id

> 改編自 addyosmani/agent-skills 的 spec-driven-development skill（MIT License）。上游有配套的 `planning-and-task-breakdown`、`incremental-implementation`、`test-driven-development`、`context-engineering`、`api-and-interface-design` skills。
