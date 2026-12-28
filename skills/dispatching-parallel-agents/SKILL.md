---
name: dispatching-parallel-agents
description: "面對 2 個以上沒有共享狀態或順序相依、可以平行處理的獨立任務時使用。Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies."
---

# 派發平行 Agents

## 概觀

你把任務委派給有獨立 context 的專門 agent。精確打造它們的指令和上下文，確保它們保持專注並完成任務。它們絕不應該繼承你的 session context 或歷史——你精確構建它們需要的東西。這也為你的協調工作保留 context。

當你有多個不相關的失敗（不同的測試檔、不同的子系統、不同的 bug）時，順序調查浪費時間。每個調查都是獨立的，可以平行進行。

**核心原則：** 每個獨立問題領域派一個 agent。讓它們並行工作。

## 何時使用

```
多個失敗？
├── 它們彼此獨立嗎？
│   ├── 否——相關 → 單一 agent 調查全部
│   └── 是 → 能平行工作嗎？
│       ├── 能 → 平行派發
│       └── 不能——共享狀態 → 順序 agents
```

**使用時機：**
- 3+ 個測試檔因不同根因失敗
- 多個子系統各自壞掉
- 每個問題不需要其他問題的 context 就能理解
- 調查之間沒有共享狀態

**不要用於：**
- 失敗是相關的（修一個可能修好其他）
- 需要了解完整系統狀態
- agents 會互相干擾

## 模式

### 1. 識別獨立領域

按壞掉的東西分組失敗：
- A 檔測試：工具核准流程
- B 檔測試：批次完成行為
- C 檔測試：中止功能

每個領域獨立——修工具核准不影響中止測試。

### 2. 建立聚焦的 Agent 任務

每個 agent 拿到：
- **明確範圍：** 一個測試檔或子系統
- **清楚目標：** 讓這些測試通過
- **限制：** 不要改其他程式碼
- **預期輸出：** 你發現和修了什麼的摘要

### 3. 平行派發

在同一個回覆裡發出所有三個 subagent 派發——它們平行執行：

```text
Subagent (general-purpose): "Fix agent-tool-abort.test.ts failures"
Subagent (general-purpose): "Fix batch-completion-behavior.test.ts failures"
Subagent (general-purpose): "Fix tool-approval-race-conditions.test.ts failures"
# 三個同時跑。
```

一個回覆裡多個派發 = 平行執行。一個回覆一個 = 順序執行。

### 4. 審查和整合

agents 回來後：
- 讀每份摘要
- 驗證修復沒有衝突
- 跑完整測試套件
- 整合所有變更

## Agent Prompt 結構

好的 agent prompt 是：
1. **聚焦**——一個明確的問題領域
2. **自包含**——理解問題所需的所有 context
3. **明確輸出**——agent 該回傳什麼？

```markdown
修 src/agents/agent-tool-abort.test.ts 的 3 個失敗測試：

1. "should abort tool with partial output capture"——預期訊息含 'interrupted at'
2. "should handle mixed completed and aborted tools"——快工具被中止而非完成
3. "should properly track pendingToolCount"——預期 3 個結果但得到 0

這些是時序/race condition 問題。你的任務：

1. 讀測試檔，理解每個測試驗證什麼
2. 識別根因——時序問題還是真 bug？
3. 修法：
   - 用事件驅動等待取代任意 timeout
   - 發現中止實作的 bug 就修
   - 行為改變時調整測試預期

不要只是加長 timeout——找真正的問題。

回傳：你發現什麼、修了什麼的摘要。
```

## 常見錯誤

**❌ 太寬：「** 修所有測試」——agent 會迷路
**✅ 具體：「** 修 agent-tool-abort.test.ts」——聚焦範圍

**❌ 沒 context：「** 修 race condition」——agent 不知道在哪
**✅ 有 context：** 貼上錯誤訊息和測試名稱

**❌ 沒限制：** agent 可能重構一切
**✅ 有限制：**「不要改正式程式碼」或「只修測試」

**❌ 模糊輸出：「** 修好它」——你不知道改了什麼
**✅ 具體：**「回傳根因和變更摘要」

## 何時不用

**相關失敗：** 修一個可能修好其他——先一起調查
**需要完整 context：** 理解需要看到整個系統
**探索性除錯：** 還不知道壞了什麼
**共享狀態：** agents 會互相干擾（改同一批檔案、用同一批資源）

## 真實範例

**場景：** 大重構後 3 個檔案共 6 個測試失敗

**失敗：**
- agent-tool-abort.test.ts：3 個失敗（時序問題）
- batch-completion-behavior.test.ts：2 個失敗（工具沒執行）
- tool-approval-race-conditions.test.ts：1 個失敗（執行數 = 0）

**決定：** 獨立領域——中止邏輯、批次完成、race condition 互不相干

**結果：**
- Agent 1：用事件驅動等待取代 timeout
- Agent 2：修事件結構 bug（threadId 放錯位置）
- Agent 3：加等待非同步工具執行完成

**整合：** 所有修復獨立、無衝突、完整套件全綠

## 驗證

agents 回來後：
1. **審每份摘要**——理解改了什麼
2. **查衝突**——agents 有沒有改同一段程式碼？
3. **跑完整套件**——驗證所有修復一起有效
4. **抽查**——agents 可能犯系統性錯誤

> 改編自 obra/superpowers 的 dispatching-parallel-agents skill（MIT License）。
