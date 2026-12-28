---
name: subagent-driven-development
description: "在目前 session 執行含獨立任務的實作計畫時使用。Use when executing implementation plans with independent tasks in the current session."
---

# Subagent 驅動開發

執行計畫的方式：每個任務派一個全新的 implementer subagent，每個任務後做一次任務審查（規格符合度 + 程式碼品質），最後做一次整個分支的審查。

**為什麼用 subagent：** 你把任務委派給有獨立 context 的專門 agent。精確打造它們的指令和上下文，確保它們保持專注並完成任務。它們絕不應該繼承你的 session context 或歷史——你精確構建它們需要的東西。這也為你的協調工作保留 context。

**核心原則：** 每任務一個全新 subagent + 任務審查（規格 + 品質）+ 最後整體審查 = 高品質、快速迭代

**敘述：** 工具呼叫之間最多敘述一行短話——ledger 和工具結果才是紀錄。

**連續執行：** 不要在任務之間停下來跟搭檔確認。不中斷地執行計畫的所有任務。唯一該停的理由是下面四個，或全部任務完成。「要繼續嗎？」的確認和進度摘要是在浪費搭檨的時間——他們要你執行計畫，那就執行。

**裁決，不是停滯。** 執行中的計畫不等人類。衝突、歧義、計畫缺陷、你想超過的上限——自己決定。規格是有拘束力的權威，計畫是它的論證，你的判斷處理兩者都沒回答的。每個決定都記進 ledger：`Ruling: <你決定了什麼> — <為什麼> — <錯了的代價>`，然後繼續。錯的裁決代價是搭檔看得到也撤得回的重做；停在問題上的 session 代價是搭檔一整天，還什麼都沒買到。

只有四件事讓你停：不可逆或破壞性操作；安全敏感動作；這個 worktree 之外的副作用（merge、推到共享分支、發佈）；以及壞到每條路都是猜的計畫。遇到這些才停下來問。

## 何時使用

```
有實作計畫？
├── 任務大多獨立？
│   ├── 搭檔選 inline，或沒有 subagent 工具 → executing-plans
│   └── 是 → subagent-driven-development
└── 沒有 → 手動執行或先 brainstorm
```

**vs. Executing Plans（inline）：**
- 每任務一個全新 subagent（不污染 context），而不是一個 context 做所有任務
- 每個任務後審查（規格符合度 + 程式碼品質），而不是只在最後
- 代價是每任務和每審查一個全新 context；inline 代價是一個 context 加一個最終審查者
- 兩者都在這個 session 跑、共享同一個計畫工作區和 ledger、任務之間都不暫停

## 流程

```
設定：worktree、ledger 檢查、讀計畫、pre-flight 審查
    │
    ▼
每個任務：
  派 implementer subagent → 實作、測試、commit、自審
    │
    ▼
  產生 review package，派 task reviewer
    │
    ├── 規格✅且品質核准 → 記完成到 ledger，標 todo 完成
    └── 否 → fix loop（每輪先讀 references/fix-loop.md）
    │
    ▼
還有任務？→ 回到派 implementer
    │
    ▼
全部完成 → 最終審查（讀 references/final-review.md）
    │
    ▼
最終審查乾淨 → 刪這個計畫的工作區 → finishing-a-development-branch
```

## 設定

確保工作在隔離工作區：用 superpowers:using-git-worktrees 建一個或驗證既有的。未經搭檔明確同意，絕不在 main/master 分支上開始實作。

派發 Task 1 之前，讀 `references/branch-guard.md` 並照做。

對話記憶在 compaction 後不存活。真實 session 中，失去位置的 controller 重派過整段已完成的任務序列——觀察到最貴的失敗。進度要記在 ledger 檔案，不只是 todo。

- 每個計畫擁有一個工作區：skill 開始時，用絕對路徑跑這個 skill 的 `bash scripts/sdd-workspace PLAN_FILE`——它印出計畫的 git-ignored 目錄（在 `<repo-root>/.superpowers/sdd/` 下），是*這個*計畫所有產物的家：ledger、briefs、reports、review packages。別的計畫的目錄絕不是你能讀寫的。
- 檢查這個計畫的 ledger 在 `<workspace>/progress.md`。存在的話，先讀 `references/resuming.md`：它說那是誰的 ledger、從哪裡續。
- 建立 ledger，第一行是身份：`# SDD ledger — plan: <plan file path>`。
- Ledger 是你的復原地圖：它點名的 commit 在 git 裡，即使你的 context 不記得建過它們。Compaction 後，信 ledger 和 `git log`，不要信自己的回憶。
- `git clean -fdx` 會摧毀工作區（它是 git-ignored 的草稿）；如果發生，從 `git log` 復原已完成的任務。Rulings 和 deferred minors 不在 git 裡：它們會遺失。

讀一次計畫，記下它的 context 和 Global Constraints，每個任務建一個 todo。如果計畫點名 Spec，也讀它：spec 是計畫論證的依據，計畫內部的衝突對照它解決。沒有可達 spec 的計畫要在 ledger 記一筆——沒有 spec 做的裁決是暫定的。

派發 Task 1 之前，讀 `references/preflight.md` 並跑它描述的衝突掃描。它的表格和裁決放進 ledger。

## 模型選擇

用能處理各角色的最弱模型，省成本加速。

**機械性實作任務**（孤立函式、明確規格、1–2 檔）：用快而便宜的模型。計畫規格良好時，大多數實作任務都是機械的。

**整合和判斷任務**（多檔協調、模式匹配、除錯）：用標準模型。

**架構和設計任務**：用最強可用模型。最終整體分支審查就是其中之一——派到最強可用模型，不是 session 預設。

**審查任務**：按 diff 的大小、複雜度和風險選判斷力匹配的模型。小機械 diff 不需要最強模型；微妙的並發變更需要。小修復 diff 的限定重審用便宜到中階。

**Fix-loop 升級（第 4–5 輪）**：用比卡住的 implementer 至少高一階的模型。

**派 subagent 時永遠明確指定模型。** 省略模型會繼承你的 session 模型——通常是最強也最貴——這會悄悄廢掉本節。

**回合數勝過 token 價格。** 墙鐘和 context 成本隨 subagent 回合數成長，而最便宜的模型在多步工作上常要 2–3 倍回合——總成本反而更高。審查者和從散文描述工作的 implementer 用中階模型當下限。當任務的計畫文字含完整要寫的程式碼時，實作是轉錄加測試：implementer 用最便宜階。單檔機械修復也用最便宜階。

**任務複雜度訊號（實作任務）：**
- 碰 1–2 檔且有完整規格 → 便宜模型
- 碰多檔且有整合考量 → 標準模型
- 需要設計判斷或廣泛程式碼庫理解 → 最強模型

## 任務迴圈

**同形小工作：** 計畫列出同類小編輯橫跨多檔時，派發前先讀 `references/batching.md`。

你貼進派發 prompt 的每個東西——和每個 subagent 印回來的東西——在 session 剩餘時間都留在你的 context 裡，每個後續回合都重讀。產物用檔案交接。

**等待已派發的 subagent：** 絕不用短 timeout 輪詢等待介面，也絕不坐在一個無聲、無盡的等待裡。你有本地工作時——ledger 更新、打包下一個 review、讀 reports——繼續做；子結果會自己到。真的閒置時，用有界的段落等待（五到十分鐘，平台允許的話），段落之間發一行狀態並核對你的活著的 children：列出它們，追那些完成但沒回報的。一段有界等待保留了長等待幾乎全部效率，同時保證卡住或遺失的 child 在幾分鐘內被注意到，而不是 session 結束時。

### 1. 派 implementer

派發前記錄 BASE（`git rev-parse HEAD`）——review package 和 fix-round diff 需要它。

- **任務 brief：** 派 implementer 前，用絕對路徑在你執行的工作樹跑這個 skill 的 `bash scripts/task-brief PLAN_FILE N`——它把計畫標頭（綁定每個任務的 Global Constraints）和任務全文寫到唯一命名的檔案並印出路徑。組合派發時讓 brief 保持需求的唯一來源。你的派發應包含：(1) 一行說明這個任務在專案中的位置；(2) brief 路徑，介紹為「先讀這個——它是你的需求，精確值要逐字使用」；(3) 早期任務的介面和決定，brief 不可能知道的；(4) 你對 brief 中注意到的歧義的裁決；(5) report 檔案路徑和 report 契約。精確值（數字、magic string、簽名、測試案例）只出現在 brief 裡。絕不要讓 subagent 讀整個計畫檔。
- **Report 檔案：** implementer 的 report 檔以 brief 命名（brief `…/task-N-brief.md` → report `…/task-N-report.md`）並放進派發 prompt。Implementer 把完整 report 寫那裡，只回傳狀態、commits、一行測試摘要和疑慮。
- 派發 prompt 描述一個任務，不是 session 歷史。不要把累積的前置任務摘要（「Task 1–3 之後的狀態」）貼進後續派發——真實 session 的派發有 42k 字元，其中 99% 是貼的歷史。全新 subagent 需要它的任務、碰到的介面和全域約束。其他都不要。
- 派發帶 no-subagents 契約（在 implementer 模板裡）：implementer 絕不派 subagent——不派 helper，也絕不派 reviewer。審查由你在 report 之後送達。真實 session 中，worker 生的每個 reviewer 都複製了 controller 本來就會派的任務審查——每任務一個完整的額外審查席。
- 如果早期任務在這個任務碰的區域留了發現，在派發裡帶那個 ledger 條目的指標。
- 從派發結果記錄 implementer 的 agent 身份——fix-loop 第 1–3 輪 resume 這個 agent。
- 絕不平行派多個實作 subagent（會衝突）。

模板：上游 `implementer-prompt.md`

### 2. 處理 report

Implementer subagent 回報四種狀態之一。各自適當處理：

**DONE：** 產生 review package（用絕對路徑在你執行的工作樹跑 `bash scripts/review-package PLAN_FILE BASE HEAD`——它印出寫好的唯一檔案路徑；BASE 是你派 implementer 前記的 commit——絕不 `HEAD~1`，那會靜默丟掉多 commit 任務的所有但最後一個 commit），然後帶印出的路徑派 task reviewer。

**其他任何狀態**（DONE_WITH_CONCERNS、NEEDS_CONTEXT、BLOCKED）：讀 `references/handling-reports.md` 並照做，每次都讀。

如果 implementer 提問——開始前或任務中——清楚完整地回答，需要時提供額外 context，不要催它進實作。

### 3. 審查任務

每任務審查是任務範圍的閘門。寬泛審查只在最後整體分支審查發生一次。絕不跳過任務審查，絕不接受缺任一判定的 report——規格符合度 AND 任務品質都需要。Implementer 自審絕不取代任務審查；兩者都需要。

- 把 diff 以檔案交給 reviewer：用絕對路徑在你執行的工作樹跑 `bash scripts/review-package PLAN_FILE BASE HEAD`，把它印出的檔案路徑給 reviewer（沒有 bash 的話：`git log`、`git diff --stat` 和 `git diff -U10`，重導到一個唯一命名的檔案）。輸出絕不進你自己的 context，reviewer 一次 Read 就看到 commit 清單、stat 摘要和完整 diff 上下文。用你派 implementer 前記的 BASE——絕不 `HEAD~1`，那會靜默截斷多 commit 任務。絕不在沒有 diff 檔的情況下派 task reviewer。
- **Reviewer 輸入：** task reviewer 拿三個路徑——同一個 brief 檔、report 檔和 review package——加上綁定任務的全域約束。
- 你給 reviewer 的全域約束區塊是它的注意力透鏡。從計畫的 Global Constraints 一節或 spec 逐字複製有拘束力的需求：精確值、精確格式、元件間聲明的關係（「和 X 同版面」、「匹配 Y」）。Reviewer 模板已帶流程規則（YAGNI、測試衛生、審查方法）——約束區塊是給*這個*專案規格要求的。
- 不要加開放式指令如「檢查所有用法」或「有用就跑 race 測試」，除非有具體的任務專屬理由。
- 不要讓 reviewer 重跑 implementer 已在同一份程式碼跑過的測試——implementer 的 report 帶測試證據。
- 不要預先替 reviewer 判發現——絕不指示 reviewer 忽略或不標記某個問題。如果你認為某個發現會是誤報，讓 reviewer 提出來，在審查迴圈裁決。如果你寫的 prompt 含「不要標記」、「別把 X 當缺陷」、「最多 Minor」或「計畫選了」——停：你在預判，通常是為了省掉一次審查迴圈。
如果 reviewer 回報「⚠️ 無法從 diff 驗證」項目，標記任務完成前先讀 `references/cannot-verify.md`。

模板：上游 `task-reviewer-prompt.md`

### 4. Fix loop

審查回報規格 ❌、任何 Critical 或 Important 發現、或你確認為真缺口的 ⚠️ 項目時觸發。

觸發時讀 `references/fix-loop.md` 並照做。每輪之前再讀一次，即使這個 session 早些時候讀過：它帶輪次上限、熔斷器和每輪寫的 ledger 行，而你對它的記憶撐不過 compaction。

### 5. 完成任務

審查回來乾淨——或每個未結發現都在上限處附裁決停放——在同一則訊息的其他記帳裡把完成行附加到 ledger：

- `Task <N>: complete (commits <base7>..<head7>, review clean)`
- `Task <N>: complete (commits <base7>..<head7>, <K> parked)` 在熔斷觸發後

然後標 todo 完成，繼續。審查還有未修也未在上限附裁決停放的 Critical/Important 問題時，絕不進下一個任務。

## 最終審查

每個任務完成後，讀 `references/final-review.md` 並照做。它涵蓋整體分支審查、它的單一修復波和你怎麼收尾。

## 常見自我合理化

| 藉口 | 現實 |
|------|------|
| 「規格符合度差不多就好」 | Reviewer 發現規格缺口 = 沒完成。修或到上限裁決——這是僅有的出口。 |
| 「我自己修，派發是開銷」 | Controller 修復污染你的 context 還跳過審查。Resume implementer。 |
| 「再一輪就會收斂」 | 超過上限後輪次不收斂——失敗是結構性的。裁決並路由。 |
| 「Reviewer 反正會找到新東西」 | 限定重審驗證修復；它們不能亂跑。未碰程式碼上的新發現進 ledger，不進迴圈。 |
| 「這個發現明顯錯，我丟掉它」 | 你只在上限裁決，每個裁決都是 ledger 條目。禁止靜默丟棄。 |
| 「修復很小，跳過重審」 | 沒審過的修復就是回歸登陸的方式。每輪都以限定重審結束。 |
| 「審查拖慢迴圈」 | 沒審查的迴圈只是未驗證的空轉。審查是迴圈的煞車和方向盤。 |
| 「Ledger 記帳是開銷」 | Ledger 是撐過 compaction 的東西。沒有它的 controller 重派過整段已完成任務序列。 |
| 「Implementer 自己生了 reviewer——免費額外保證」 | 那是審同一個 diff 的重複席位；任務審查才是閘門。Worker 生的 reviewer 是要標記的缺陷，不是嚴謹。 |

> 改編自 obra/superpowers 的 subagent-driven-development skill（MIT License）。上游有 `references/`（branch-guard、preflight、fix-loop、final-review 等）與 `scripts/`（sdd-workspace、task-brief、review-package）輔助檔。
