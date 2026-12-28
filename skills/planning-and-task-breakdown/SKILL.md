---
name: planning-and-task-breakdown
description: "把工作拆成有序任務。手上有 spec 或明確需求、需要拆成可實作任務時使用。任務感覺太大無法開始、需要估算範圍、或可平行工作時使用。Breaks work into ordered tasks."
---

# 規劃與任務拆解

## 概觀

把工作拆成小而可驗證、帶明確驗收條件的任務。好的任務拆解是 agent 可靠完成工作和產出糾纏一團的差別。每個任務都應該小到能在單一專注 session 實作、測試和驗證。

## 何時使用

- 有 spec 需要拆成可實作單元
- 任務感覺太大或太模糊無法開始
- 工作需要跨多個 agent 或 session 平行化
- 需要向人類溝通範圍
- 實作順序不明顯

**何時不用：** 範圍明顯的單檔變更，或 spec 已含界定良好的任務。

## 規劃流程

### 步驟 1：進入計畫模式

寫任何程式碼之前，處於唯讀模式：

- 讀 spec 和相關程式碼庫段落
- 識別既有模式和慣例
- 對映元件間依賴
- 記下風險和未知

**規劃期間不要寫程式碼。** 產出是存到 `tasks/plan.md` 的計畫文件和記到任務清單目標（見輸出檔案；預設 `tasks/todo.md`）的任務清單，不是實作。

### 步驟 2：識別依賴圖

對映什麼依賴什麼：

```
Database schema
    │
    ├── API models/types
    │       │
    │       ├── API endpoints
    │       │       │
    │       │       └── Frontend API client
    │       │               │
    │       │               └── UI components
    │       │
    │       └── Validation logic
    │
    └── Seed data / migrations
```

實作順序依依賴圖由下而上：先建地基。

### 步驟 3：垂直切片

不要建完整個資料庫、再建完整個 API、再建完整個 UI——一次建一條完整功能路徑：

**壞（水平切片）：**
```
Task 1: Build entire database schema
Task 2: Build all API endpoints
Task 3: Build all UI components
Task 4: Connect everything
```

**好（垂直切片）：**
```
Task 1: User can create an account (schema + API + UI for registration)
Task 2: User can log in (auth schema + API + UI for login)
Task 3: User can create a task (task schema + API + UI for creation)
Task 4: User can view task list (query + API + UI for list view)
```

每個垂直切片交付可運作、可測試的功能。

### 步驟 4：寫任務

每個任務遵循這個結構，不管它落在 markdown 任務清單還是外部追蹤器項目（見輸出檔案）：

```markdown
## Task [N]: [Short descriptive title]

**Description:** One paragraph explaining what this task accomplishes.

**Acceptance criteria:**
- [ ] [Specific, testable condition]
- [ ] [Specific, testable condition]

**Verification:**
- [ ] Tests pass: [the repository's focused-test command]
- [ ] Build succeeds: [the repository's build command]
- [ ] Manual check: [description of what to verify]

**Dependencies:** [Task numbers this depends on, or "None"]

**Files likely touched:**
- `src/path/to/file.ts`
- `tests/path/to/test.ts`

**Estimated scope:** [Small: 1-2 files | Medium: 3-5 files | Large: 5+ files]
```

### 步驟 5：排序和檢查點

安排任務讓：

1. 依賴被滿足（先建地基）
2. 每個任務讓系統保持可運作狀態
3. 每 2–3 個任務後有驗證檢查點
4. 高風險任務早做（fail fast）

在任務清單目標加明確檢查點：

```markdown
## Checkpoint: After Tasks 1-3
- [ ] All tests pass
- [ ] Application builds without errors
- [ ] Core user flow works end-to-end
- [ ] Review with human before proceeding
```

## 任務大小指引

| 大小 | 檔案 | 範圍 | 範例 |
|------|------|------|------|
| **XS** | 1 | 單一函式或設定變更 | 加一條驗證規則 |
| **S** | 1–2 | 一個元件或端點 | 加新 API 端點 |
| **M** | 3–5 | 一個功能切片 | 使用者註冊流程 |
| **L** | 5–8 | 多元件功能 | 帶篩選和分頁的搜尋 |
| **XL** | 8+ | **太大——再拆** | — |

任務是 L 或更大時應拆成更小的。Agent 在 S 和 M 任務上表現最好。

**何時再拆任務：**
- 需要超過一個專注 session（大約 2+ 小時 agent 工作）
- 驗收條件超過 3 點說不完
- 碰到兩個以上獨立子系統（如 auth 和 billing）
- 你在任務標題裡寫「and」（那是兩個任務的徵兆）

## 輸出檔案

- **計畫文件：** 實作計畫存到 `tasks/plan.md`。這永遠是 markdown 檔——設計決定、風險和未決問題映射不到單一追蹤器 issue 上。
- **任務清單：** 每個任務記到**任務清單目標**（定義如下）。

目錄不存在就建 `tasks/`。

**絕不覆寫未完成的計畫。** 寫 `tasks/plan.md` 或 `tasks/todo.md` 前，檢查它們是否已存在且還含未勾任務：

- 同一工作在重新規劃（使用者要求修訂或延伸這個計畫）→ 就地更新既有檔案。
- 不同工作 → **停下來問。** 未勾任務可能在另一個 session 建置中。不要自己刪、覆寫或改名既有檔案；提出衝突讓使用者決定（先完成舊計畫、明確丟棄、或告訴你新計畫該放哪）。

同樣規則適用於外部任務清單目標：絕不為了給新項目騰位置而批次關閉或刪除另一個計畫的未結追蹤器項目。

### 任務清單目標

任務清單目標是任務和檢查點記錄的地方。在這裡定義一次；本 skill 其他引用都服從它。

- **預設：`tasks/todo.md` 的清單式 markdown 檔。** 這是 `/build` 指令和其他下游工具預期的慣例。除非專案另有說明就用它。
- **外部追蹤器：** 如果專案 agent 規則（`CLAUDE.md`、`AGENTS.md` 等）或使用者指定 issue 追蹤器（如 GitHub Issues、Jira、Linear、`bd`/beads），改為每個任務建一個追蹤器項目，不寫 `tasks/todo.md`。把步驟 4 結構映射到追蹤器欄位：驗收條件和驗證步驟放項目本文，依賴用追蹤器的連結機制（`bd dep add`、「blocked by」等）。步驟 5 檢查點也記為追蹤器項目，或如果追蹤器沒有自然對應物就記為計畫文件裡的清單。

用外部追蹤器時，在 `tasks/plan.md` 註明（如「Tasks tracked in Linear project FOO」）讓下游步驟和未來 session 知道去哪看，並把計畫文件的 Task List 段落保持為追蹤器項目 ID 或連結的有序索引，而不是重複清單。

## 計畫文件模板

```markdown
# Implementation Plan: [Feature/Project Name]

Source spec: [path to the spec this plan was generated from, e.g. SPEC.md or SPEC-<change>.md; omit if no spec]

## Overview
[One paragraph summary of what we're building]

## Architecture Decisions
- [Key decision 1 and rationale]
- [Key decision 2 and rationale]

## Task List

### Phase 1: Foundation
- [ ] Task 1: ...
- [ ] Task 2: ...

### Checkpoint: Foundation
- [ ] Tests pass, builds clean

### Phase 2: Core Features
- [ ] Task 3: ...
- [ ] Task 4: ...

### Checkpoint: Core Features
- [ ] End-to-end flow works

### Phase 3: Polish
- [ ] Task 5: ...
- [ ] Task 6: ...

### Checkpoint: Complete
- [ ] All acceptance criteria met
- [ ] Ready for review

## Risks and Mitigations
| Risk | Impact | Mitigation |
|------|--------|------------|
| [Risk] | [High/Med/Low] | [Strategy] |

## Open Questions
- [Question needing human input]
```

任務在外部追蹤器時，上面的 Task List 段落保持為追蹤器項目 ID 或連結的有序索引，而不是重複清單。

## 平行化機會

多個 agent 或 session 可用時：

- **可平行：** 獨立功能切片、已實作功能的測試、文件
- **必須序列：** 資料庫遷移、共享狀態變更、依賴鏈
- **需要協調：** 共享 API 契約的功能（先定義契約，再平行）

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「邊做邊想」 | 那是你以糾纏一團和重做收場的方式。10 分鐘規劃省數小時。 |
| 「任務很明顯」 | 還是寫下來。明確任務攤開隱藏依賴和遺忘的邊界案例。 |
| 「規劃是開銷」 | 規劃*就是*任務。沒有計畫的實作只是打字。 |
| 「我全記在腦子裡」 | Context window 有限。書面計畫撐過 session 邊界和 compaction。 |
| 「舊 `tasks/plan.md` 過期了，直接換掉」 | 未勾任務可能在另一個 session 建置中。覆寫它們摧毀別處不存在的工作狀態。停下來問。 |

## 警訊

- 沒有書面任務清單就開始實作
- 沒問就覆寫還有未勾任務的 `tasks/plan.md` 或 `tasks/todo.md`（不同工作）
- 專案指定了外部追蹤器卻寫 `tasks/todo.md`（或任務散在兩邊）
- 任務說「實作功能」但沒有驗收條件
- 計畫裡沒有驗證步驟
- 所有任務都是 XL 大小
- 任務間沒有檢查點
- 沒考慮依賴順序

## 驗證

開始實作前確認：

- [ ] 每個任務有驗收條件
- [ ] 每個任務有驗證步驟
- [ ] 任務依賴已識別且排序正確
- [ ] 任務記在任務清單目標（預設 `tasks/todo.md`）
- [ ] 沒有未經明確使用者確認就覆寫未完成的既有計畫
- [ ] 沒有任務碰超過約 5 個檔案
- [ ] 主要階段之間有檢查點
- [ ] 人類已審查並核准計畫

## 另見

驗收條件是每任務的，回答「我們建對東西了嗎？」。它們站在專案級 Definition of Done 上面——那是每個任務算完成前要過的常設門檻。見上游 `references/shared/definition-of-done.md`。

> 改編自 addyosmani/agent-skills 的 planning-and-task-breakdown skill（MIT License）。配套：spec-driven-development、incremental-implementation。
