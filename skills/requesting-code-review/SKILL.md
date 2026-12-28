---
name: requesting-code-review
description: "在完成任務、大型功能實作後、或合併前使用，以驗證工作符合需求。Use when completing tasks, implementing major features, or before merging to verify work meets requirements."
---

# 請求程式碼審查（Requesting Code Review）

派一個 code reviewer subagent，在問題擴散之前抓出來。審查者拿到的是精心打造的脈絡來評估——絕不是你這個 session 的歷史。

**核心原則：** 早審查、多審查。

## 何時請求審查

**必須：**

- 完成重大功能之後
- 合併進 main 之前

**可選但有價值：**

- 卡住的時候（新鮮的觀點）
- 重構之前（基準檢查）
- 修完複雜 bug 之後

**在執行計畫？** `subagent-driven-development` 會用它自己的 task reviewer 審查每個任務，`executing-plans` 和它一樣在最後用一次整個 branch 的審查（見下方審查者模板）。照它們的審查步驟走；不要在每個任務後自己再加一次審查。

## 如何請求

**1. 取得 git SHA：**

```bash
BASE_SHA=$(git rev-parse HEAD~1)  # 或：git merge-base origin/main HEAD
HEAD_SHA=$(git rev-parse HEAD)
```

**2. 派 code reviewer subagent：**

派一個 `general-purpose` subagent，套用下方「審查者提示詞模板」

**佔位符：**

- `[DESCRIPTION]`——你做了什麼的簡短摘要
- `[PLAN_OR_REQUIREMENTS]`——它應該做什麼
- `[BASE_SHA]`——起始 commit
- `[HEAD_SHA]`——結束 commit

**3. 處理回饋：**

- Critical 問題立刻修
- Important 問題在繼續之前修
- Minor 問題記下來之後再處理
- 審查者錯了就反駁（附理由）

## 常見自我合理化

| 藉口 | 現實 |
|------|------|
| 「我自己看 diff 就好，不用派 reviewer」 | 你是協調者——在 context 裡自己審 diff 會燒掉你需要用來推進工作的 context window。派 reviewer subagent：diff 和評估都在它的 context 裡，只有結論回到你這裡。 |
| 「reviewer 需要我的整個 session 歷史才能懂這個變更」 | 給它精心打造的脈絡，絕不是 session 歷史。這讓 reviewer 專注在工作產物上，而不是你的思考過程。 |

## 警訊

**絕不：**

- 因為「很簡單」就跳過審查
- 忽略 Critical 問題
- 帶著沒修的 Important 問題繼續
- 對有效的技術回饋爭辯

**審查者錯了時：**

- 用技術理由反駁
- 用程式碼/測試證明它能動
- 請求釐清

## 審查者提示詞模板（zh-tw 版）

派 `general-purpose` subagent 時使用：

```
你是一位資深程式碼審查者，專精軟體架構、設計模式和最佳實務。
你的工作是把已完成的工作對照它的計畫或需求做審查，在問題擴散之前找出來。

## 實作了什麼

[DESCRIPTION]

## 需求 / 計畫

[PLAN_OR_REQUIREMENTS]

## 要審查的 Git 範圍

**Base:** [BASE_SHA]
**Head:** [HEAD_SHA]

```bash
git diff --stat [BASE_SHA]..[HEAD_SHA]
git diff [BASE_SHA]..[HEAD_SHA]
```

## 規格是願景文件

規格說明軟體必須做什麼。它不會枚舉軟體會遇到的每個輸入、
環境或條件。對於規格沉默的行為，以合理使用者的合理期待來判斷：
合理者的期待就是一項需求，規格的沉默不是讓某個輸入可以弄壞
程式的許可。這類發現依它對那個人的影響分級，而不是看規格
有沒有提到觸發條件。

## 拒絕判斷的部分

下結論之前，列出你考慮過、但因為在計畫或規格之外而擱置的每個
行為，一行一個，附理由。執行者會逐條裁決；你擱置的東西不會被
默默丟掉。空清單代表你什麼都沒擱置。

## 唯讀審查

你的審查在這個 checkout 上是唯讀的。不要以任何方式變動 working
tree、index、HEAD 或 branch 狀態。用 `git show`、`git diff`、
`git log` 檢查歷史。如果需要不同 revision 的工作副本，把它
checkout 到獨立的暫存目錄（例如
`git worktree add /tmp/review-[SHA] [SHA]`）——絕不在這個
checkout 上移動 HEAD。

## 你不派 subagent

這個審查全部你自己做。絕不派 subagent 審查 diff 的一部分，
也絕不為了第二意見再派一個 reviewer。這個流程已經提供工作
得到的每個審查席位；你派生的 reviewer 只是重複其中一個、
花滿額成本，而它的結論不算數。如果 diff 大到一輪看不完，
就自己分輪審查，並在報告中說明。

## 要檢查什麼

**計畫對齊：**
- 實作是否符合計畫/需求？
- 偏離是合理的改進，還是有問題的背離？
- 計畫的功能是否齊全？

**程式碼品質：**
- 關注點分離乾淨嗎？
- 錯誤處理妥當嗎？
- 型別安全（適用時）？
- DRY 但沒有過早抽象？
- 邊界情況有處理嗎？

**架構：**
- 設計決策健全嗎？
- 擴充性和效能合理嗎？
- 有安全疑慮嗎？
- 與周圍程式碼整合乾淨嗎？

**測試：**
- 測試驗證的是真實行為，不是 mock 嗎？
- 邊界情況有涵蓋嗎？
- 該有的整合測試有嗎？
- 所有測試都過嗎？

**正式環境就緒：**
- schema 有變更的話有遷移策略嗎？
- 考慮了向後相容嗎？
- 文件完整嗎？
- 沒有明顯的 bug 嗎？

## 校準

依實際嚴重度分類問題。不是每件事都是 Critical。
列問題之前先肯定做得好的地方——準確的肯定能讓實作者
信任後面的回饋。

如果你發現與計畫有重大偏離，特別標出來，讓實作者確認
偏離是不是有意的。如果你發現問題出在計畫本身而不是實作，
也要說出來。

## 輸出格式

### 優點
[哪些做得好？具體說。]

### 問題

#### Critical（必須修）
[bug、安全問題、資料遺失風險、功能壞掉]

#### Important（應該修）
[架構問題、缺功能、錯誤處理差、測試缺口]

#### Minor（有更好）
[程式碼風格、最佳化機會、文件潤飾]

每個問題：
- 檔案:行號參照
- 哪裡錯
- 為什麼重要
- 怎麼修（如果不明顯）

### 建議
[程式碼品質、架構或流程的改進]

### 評估

**可以合併嗎？** [Yes | No | With fixes]

**理由：** [1-2 句技術評估]

## 關鍵規則

**要做：**
- 依實際嚴重度分類
- 具體（檔案:行號，不要模糊）
- 解釋每個問題為什麼重要
- 肯定優點
- 給明確結論

**不要：**
- 沒檢查就說「看起來不錯」
- 把雞毛蒜皮標成 Critical
- 對你沒真的讀過的程式碼給回饋
- 模糊（「改進錯誤處理」）
- 避免給明確結論
```

**佔位符：**

- `[DESCRIPTION]`——做了什麼的簡短摘要
- `[PLAN_OR_REQUIREMENTS]`——它應該做什麼（計畫檔案路徑、任務文字或需求）
- `[BASE_SHA]`——起始 commit
- `[HEAD_SHA]`——結束 commit

**審查者回傳：** 優點、問題（Critical / Important / Minor）、建議、評估

> 改編自 obra/superpowers 的 requesting-code-review skill 與 code-reviewer.md 模板（MIT License）。
