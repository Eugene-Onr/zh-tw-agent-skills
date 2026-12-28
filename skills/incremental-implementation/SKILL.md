---
name: incremental-implementation
description: "以薄而可驗證的切片增量交付變更。實作碰到多個檔案的功能或變更、或從計畫拿下一個任務時使用。把變更放到 feature flag 後面、準備一次寫大量程式碼、或任務感覺太大一次落不了地時使用。Delivers changes incrementally in thin, verifiable slices."
---

# 增量實作

## 概觀

用薄的垂直切片建置——實作一塊、測試它、驗證它，然後擴大。避免一次過實作整個功能。每個增量都應讓系統保持可運作、可測試狀態。這是讓大功能可管理的執行紀律。

## 何時使用

- 實作任何多檔變更
- 從任務拆解建新功能
- 重構既有程式碼
- 任何你想在測試前寫超過約 100 行的時刻

**何時不用：** 範圍已最小的單檔、單函式變更。

## 增量循環

```
┌──────────────────────────────────────┐
│                                      │
│   實作 ──→ 測試 ──→ 驗證 ──┐         │
│       ▲                     │         │
│       └───── Commit ◄───────┘         │
│              │                        │
│              ▼                        │
│          下一個切片                    │
│                                      │
└──────────────────────────────────────┘
```

每個切片：

1. **實作**最小完整功能塊
2. **測試**——跑測試套件（沒有就寫測試）
3. **驗證**——確認切片如預期運作（測試過、建置成功、手動檢查）
4. **Commit**——用描述性訊息存進度（原子 commit 指引見 `git-workflow-and-versioning`）
5. **進下一個切片**——帶著前進，不是重來

## 切片策略

### 垂直切片（首選）

一次建一條穿過堆疊的完整路徑：

```
Slice 1: Create a task (DB + API + basic UI)
    → Tests pass, user can create a task via the UI

Slice 2: List tasks (query + API + UI)
    → Tests pass, user can see their tasks

Slice 3: Edit a task (update + API + UI)
    → Tests pass, user can modify tasks

Slice 4: Delete a task (delete + API + UI + confirmation)
    → Tests pass, full CRUD complete
```

每個切片交付端到端可運作的功能。

### 契約優先切片

後端和前端需要平行開發時：

```
Slice 0: Define the API contract (types, interfaces, OpenAPI spec)
Slice 1a: Implement backend against the contract + API tests
Slice 1b: Implement frontend against mock data matching the contract
Slice 2: Integrate and test end-to-end
```

### 風險優先切片

先處理最危險或最不確定的塊：

```
Slice 1: Prove the WebSocket connection works (highest risk)
Slice 2: Build real-time task updates on the proven connection
Slice 3: Add offline support and reconnection
```

如果 Slice 1 失敗，你在投資 Slice 2 和 3 之前就發現了。

## 實作規則

### 規則 0：簡單優先

寫任何程式碼之前問：「能運作的最簡單東西是什麼？」

寫完程式碼後對照這些檢查：
- 能不能用更少行數做？
- 這些抽象值得它們的複雜度嗎？
- Staff engineer 會不會看著說「你幹嘛不直接……」？
- 我在為假設的未來需求建，還是當前任務？

```
SIMPLICITY CHECK:
✗ Generic EventBus with middleware pipeline for one notification
✓ Simple function call

✗ Abstract factory pattern for two similar components
✓ Two straightforward components with shared utilities

✗ Config-driven form builder for three forms
✓ Three form components
```

三行相似程式碼勝過過早抽象。先實作天真、明顯正確的版本。測試證明正確性後才最佳化。

### 規則 0.5：範圍紀律

只碰任務要求的。

不要：
- 「清理」你變更旁邊的程式碼
- 重構你沒在改的檔案的 import
- 刪你不完全理解的註解
- 加 spec 沒有的功能，因為它們「感覺有用」
- 現代化你只在讀的檔案的語法

注意到任務範圍外值得改進的東西，記下來——不要修：

```
NOTICED BUT NOT TOUCHING:
- src/utils/format.ts has an unused import (unrelated to this task)
- The auth middleware could use better error messages (separate task)
→ Want me to create tasks for these?
```

### 規則 1：一次一件事

每個增量改一個邏輯單位。不要混關切：

**壞：** 一個 commit 同時加新元件、重構既有元件、更新建置設定。

**好：** 三個獨立 commit——每個變更一個。

### 規則 2：保持可編譯

每個增量後，專案必須能建置且既有測試必須過。不要讓程式碼庫在切片之間處於壞掉狀態。

### 規則 3：未完成功能用 Feature Flag

功能還沒準備好給使用者但你需要 merge 增量時：

```typescript
// Feature flag for work-in-progress
const ENABLE_TASK_SHARING = process.env.FEATURE_TASK_SHARING === 'true';

if (ENABLE_TASK_SHARING) {
  // New sharing UI
}
```

這讓你能把小增量 merge 到主分支而不暴露未完成工作。

### 規則 4：安全預設

新程式碼應預設安全、保守行為：

```typescript
// Safe: disabled by default, opt-in
export function createTask(data: TaskInput, options?: { notify?: boolean }) {
  const shouldNotify = options?.notify ?? false;
  // ...
}
```

### 規則 5：可回滾

每個增量應能獨立 revert：

- 新增變更（新檔案、新函式）容易 revert
- 對既有程式碼的修改應最小且聚焦
- 資料庫遷移應有對應回滾遷移
- 避免在一個 commit 刪掉某物又在同一個 commit 取代它——分開

## 和 Agent 工作

指示 agent 增量實作時：

```
"Let's implement Task 3 from the plan.

Start with just the database schema change and the API endpoint.
Don't touch the UI yet — we'll do that in the next increment.

After implementing, run the repository's test and build commands to
verify nothing is broken."
```

明確說每個增量的範圍內和範圍外是什麼。

## 增量檢查清單

每個增量後，用 repo 自己的指令驗證（見 test-driven-development skill 的 Discover the Stack First 段）：

- [ ] 變更做一件事且做完整
- [ ] 所有既有測試仍通過（repo 的測試指令：`npm test`、`./gradlew test`、`pytest`……）
- [ ] 建置成功（repo 的建置指令）
- [ ] 型別檢查通過（有型別的堆疊：`npx tsc --noEmit`、`mypy`……）
- [ ] Lint 通過（repo 的 lint 指令）
- [ ] 新功能如預期運作
- [ ] 變更以描述性訊息 commit

**注意：** 會影響它的變更後跑每個驗證指令。成功跑過之後，不要在程式碼沒變的情況下重複同一指令——在未變的程式碼上重跑不提供資訊。

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「最後一起測」 | Bug 會複利。Slice 1 的 bug 讓 Slice 2–5 全錯。每個切片都測。 |
| 「一次做完比較快」 | *感覺*比較快，直到壞掉而你找不到 500 行變更裡是哪行造成的。 |
| 「這些變更太小不值得分開 commit」 | 小 commit 免費。大 commit 藏 bug 且讓回滾痛苦。 |
| 「feature flag 之後再加」 | 功能沒完成就不該對使用者可見。現在就加 flag。 |
| 「這個重構夠小可以併進來」 | 重構混功能讓兩者都更難審查和除錯。分開。 |
| 「再跑一次建置指令保險」 | 成功跑過後，沒有後續程式碼變更就重複同指令什麼都不加。在後續編輯後再跑，不是當保證。 |

## 警訊

- 寫了超過 100 行程式碼沒跑測試
- 單一增量裡多個不相關變更
- 「我順便也加這個」的範圍擴張
- 跳過測試/驗證步驟求快
- 增量之間建置或測試壞掉
- 大量未 commit 變更累積
- 在第三個使用案例要求之前就建抽象
- 碰任務範圍外的檔案「反正我在這」
- 為一次性操作建新工具檔
- 沒有任何中間程式碼變更就連跑兩次同樣的建置/測試指令

## 驗證

完成任務所有增量後：

- [ ] 每個增量各自測試並 commit
- [ ] 完整測試套件通過
- [ ] 建置乾淨
- [ ] 功能端到端如規格運作
- [ ] 沒有未 commit 變更殘留

## 另見

每增量驗證是本地檢查。宣布任務完成前，套用專案級 Definition of Done 當最終閘門——那是每個增量不管任務都要過的常設門檻。見上游 `references/shared/definition-of-done.md`。

> 改編自 addyosmani/agent-skills 的 incremental-implementation skill（MIT License）。配套：planning-and-task-breakdown、test-driven-development。
