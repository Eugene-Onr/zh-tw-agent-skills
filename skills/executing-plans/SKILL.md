---
name: executing-plans
description: "在目前 session 中以實作者身分執行實作計畫時使用——你的搭檔選擇了 inline 執行，或沒有 subagent 工具可用。Use when executing an implementation plan in the current session as the implementer yourself."
---

# 執行計畫（Executing Plans）

在這個 session 裡自己逐任務執行計畫：每個任務沒有 implementer
subagent、沒有每任務 reviewer。只在最後對整個 branch 做一次
全新 context 的審查。

**為什麼用 inline：** Subagent 驅動開發在每個任務上都要付一個
全新實作者加一個全新審查者的成本，每個都從零重讀 codebase。
Inline 執行只付一份 context（你的）加最後一個 reviewer。它放棄的是
每任務一份新 context 和每任務第二雙眼睛。這個 skill 用別的方式
保住那兩樣東西買到的東西：brief 就是規格、ledger 是你的記憶、
TDD 是每任務的閘門、最後的 reviewer 是第二雙眼睛。

**核心原則：** 計畫已經把思考做完了。精確執行它，用你看著
失敗再看著通過的測試證明每一步，並留下能撐過你自己遺忘的
紀錄。

**絕不在 main 上：** 如果你在 `main` 或 `master`，你的第一個
動作是為這份計畫建一個 branch（見「設定」）。除非對方明確要求
上 main，這份計畫的任何 commit 都不落在 main。

**敘述：** 在工具呼叫之間，最多敘述一行短話——ledger 和工具
結果承載紀錄。

**連續執行：** 不要在任務之間停下來和對方確認。他們選 inline
執行是為了少花錢，不是為了每個任務後回答「要繼續嗎」。把計畫
裡所有任務執行完，不要停。

**裁決，不要卡住。** 衝突、模糊、計畫缺陷——做決定。規格是
有約束力的權威、計畫是它的論證、你的判斷處理兩者都沒回答的。
把每個決定記進 ledger，格式 `Ruling: <你決定什麼> — <為什麼>
— <錯了的代價>`，然後繼續。沒有記進 ledger 的偏離就是暗中
做的決定。

只有四件事會讓你停下來：不可逆或破壞性的操作；安全敏感的
動作；worktree 之外、規範上要先問的副作用（merge、推到共享
branch、發布）；以及壞到每條路都在猜的計畫。遇到這些，停下來
問。

## 何時使用

- 你有來自 `writing-plans` 的計畫，且對方在交接時選了 inline
  執行。
- 你的 harness 沒有 subagent 工具。在這裡跑計畫，絕不假造
  dispatch。
- 任務大多獨立——和 `subagent-driven-development` 的前提相同。

一份完全具體的計畫讓 inline 執行變成轉錄加測試：配中階
session 模型也跑得好，而最值得用強模型的地方是最後的審查，
這個 skill 會另外派出去。對方選 inline 時告訴他們這點。

當對方想要每個任務都有審查閘門、或計畫長到後面的任務會跑在
被壓縮過的 context 上時，優先用 `subagent-driven-development`。
長計畫的 inline 執行仍然可行——ledger 讓它可恢復——但最後的
任務分到的你最少。

## 流程

```
設定：worktree、workspace + ledger、讀計畫 + 規格、預檢掃描
  ↓
每個任務：
  接任務（讀 brief + 記 BASE）
    ↓
  依序做步驟：TDD、跑每個驗證、讀每個輸出
    ↓
  步驟輸出符合計畫的 Expected？
    ↓ 否
  計畫錯？裁決並記 ledger。程式錯？systematic-debugging
    ↓ 是（最後一步）
  照計畫的 commit 步驟提交
    ↓
  完成契約達成？否 → 繼續做這個任務
    ↓ 是
  任務完成：跑測試、記 ledger、標 todo 完成
    ↓
還有任務？→ 回到接任務
    ↓ 沒有
最終整個 branch 審查（有的話派全新 reviewer）
    ↓
重新分級，然後：Critical/Important → 一次修復 pass，
  每個修復走 RED→GREEN + 全綠 suite；Minor → 記 ledger
    ↓
最終審查乾淨：刪掉這份計畫的 workspace
    ↓
使用 finishing-a-development-branch
```

## 設定

確保工作發生在隔離的 workspace：用 `using-git-worktrees` 建一個
或驗證既有的。在 main/master branch 上絕不開始實作，除非對方
明確同意。

**第一次編輯前先建 branch。** 跑 `git branch --show-current`。
如果輸出 `main` 或 `master`，在碰任何檔案之前為這份計畫建
branch（用 `using-git-worktrees` 的 worktree，或至少
`git switch -c <plan-file-basename>`），所有 commit 都在那裡。
這不是停下來：它不需要許可，做了就繼續。只有對方白紙黑字說
在 main 上工作才 commit 到 main。「執行計畫」「實作它」「
開始吧」是要求做這件事，不是同意放上 main。在最終訊息裡
說出 branch 名稱。

對話記憶撐不過 compaction。inline 執行者一旦失去位置，就會
重實作 commit 已經存在的任務——和 controller 重複派工是同一種
失敗，只是付在你自己的 context 上。用 ledger 檔追蹤進度，
不要只靠 todo。Harness 的 todo 是即時檢視；ledger 是紀錄。

workspace 和 ledger 與 `subagent-driven-development` 共享——
同目錄、同格式——所以計畫可以中途換執行者，新執行者從同一份
ledger 接手。

- 每份計畫擁有一個 workspace：skill 開始時跑
  `bash ../subagent-driven-development/scripts/sdd-workspace PLAN_FILE`
  （用絕對路徑，從你執行的 working tree），它會印出這份計畫
  的 git-ignored 目錄
  （`<repo-root>/.superpowers/sdd/<plan-basename>/`），這是這份
  計畫所有產物的家：ledger、briefs、審查包。別的計畫的目錄
  永遠不是你能讀寫的。
- 檢查這份計畫的 ledger 在 `<workspace>/progress.md`。如果第一行
  寫著你的計畫檔名，帶 `Task <N>: complete` 行的任務是完成的
  ——不要重做；從第一個沒有那行的任務接手。它們的 commit 在
  git 裡，即使你的 context 不記得你做過。compaction 之後，
  相信 ledger 和 `git log`，勝過你自己的記憶。第一行寫著別的
  計畫檔名的 ledger 是別人的進度：留著，自己開一份新的。
- 建立 ledger 時把身分放第一行：
  `# SDD ledger — plan: <plan file path>`。
- `git clean -fdx` 會摧毀 workspace（它是 git-ignored 的草稿區）；
  如果發生，從 `git log` 恢復已完成的任務。Rulings 和 deferred
  minors 不在 git 裡：它們會遺失。

讀一次計畫，記下它的脈絡和全域限制，為每個任務建一個 todo。
如果計畫指名規格，也讀它：規格是計畫論證的權威，計畫內部的
衝突以它解決。找不到規格的計畫要在 ledger 記一筆——沒有規格
做依據的 rulings 是暫定的。

**必要子技能：** 現在、在任務 1 之前，載入
`test-driven-development`。它管轄下面每個任務的每一步；
計畫步驟已經寫「先寫失敗測試」不代表你可以不讀它。

在任務 1 之前，掃描計畫中的任務間衝突。計畫的介面區塊告訴你
該看哪裡：對每個消耗前面任務產出的任務，寫一列 ledger——
兩個任務、一方產出對另一方消耗、你發現了什麼。彼此不共享的
任務不寫列；完全沒有共享介面的計畫只寫一行
`Pre-flight: no shared interfaces`。每列浮現的衝突都以規格為
有約束力的權威做裁決，把裁決記在該列旁邊，然後開始任務 1。
每個任務自己的文字在讀它的 brief 時檢查，不在這裡。

## 任務迴圈

你印出的每個東西、每個工具結果，這個 session 剩下的時間都
留在你的 context 裡。把長測試輸出導到 workspace 的檔案再讀
尾巴；讀 brief，不要讀整份計畫。

### 1. 接任務

- 用絕對路徑跑這個 skill 的
  `bash scripts/task-start PLAN_FILE N`，從你執行的 working tree。
  它一次印出 brief 路徑和 BASE（任務範圍切出來的 commit）。
  每個任務都讀它的 brief，包括你在設定時記得的：你記得的是
  摘要，brief 裡有確切的值、簽名和測試案例。
- 把該任務的 todo 標 in_progress。

每個工具呼叫都是一次會重讀你整個 context 的回合。簿記搭順風車
——ledger 附加跟 commit 在同一次呼叫，絕不單獨一call。

### 2. 做步驟

計畫的步驟已經是 RED-GREEN 順序；在設定時載入的
`test-driven-development` 下照那個順序做。測試步驟的程式碼
先寫先跑。看著它失敗是一步，不是形式——在實作存在之前就
通過的測試是一個關於測試本身的發現。

每個跑指令的步驟都有一行 `Expected:`。跑指令、讀輸出、比對。
三種結果：

- **符合。** 下一步。
- **程式碼錯了。** 用 `systematic-debugging`。找原因；絕不
  為了讓步驟輸出符合而修症狀。
- **計畫錯了**——步驟和規格矛盾、前面任務的介面和這個任務
  消耗的不符、一個跑不動的指令。裁決滿足規格的最小變更，
  記成 `Task <N>: Ruling: <發現> — <你決定什麼和為什麼>`，
  繼續。裁決是帶著走的，不是記著的：之後碰到同一介面的
  任務從 ledger 讀它。

照計畫的 commit 步驟提交。跨好幾個 commit 的任務沒問題；
BASE 是審查範圍切出來的基準，絕不是 `HEAD~1`。

### 3. 完成契約

在任務的 ledger 行之前，以下全部為真，證據在這個 session 裡
——不是從 diff 看起來對就推斷：

- brief 指名的每個測試都存在、在這個任務跑過、你讀過輸出。
- 這個任務的最後一次測試跑過了——`task-done` 就是那次跑，
  它把指令、exit status、摘要行、log 檔名寫進 ledger 行。
- brief 裡每行 `Expected:` 都和真實輸出比對過。
- 每個對 brief 的偏離都有一行 `Ruling:` 在 ledger 裡。

**必要子技能：** `verification-before-completion` 管轄這個宣稱。
任何一項缺了，這個任務就沒完成：把它做完。

### 4. 完成任務

用絕對路徑跑這個 skill 的
`bash scripts/task-done PLAN_FILE N BASE -- <test command>`，
從你執行的 working tree，test command 用 brief 為整個任務
指名的那個。它跑測試、把完整輸出留在 workspace、印尾巴，
而且——只在通過時——把完成行附加到 ledger：

`Task <N>: complete (commits <base7>..<head7>, tests: <command> → exit 0 — <last line> (log: task-<N>-tests.log))`

失敗的跑不記任何東西；任務沒完成。記下來時，把 todo 標完成，
接下一個任務。

> 若你的環境沒有 superpowers 的 `scripts/task-start` /
> `scripts/task-done`，用等效做法：把每個任務的 brief 摘要、
> BASE commit、測試指令與結果手動記進
> `<workspace>/progress.md`，格式相同。

## 最終審查

在審查包之前，完成計畫的收尾章節。最後一個任務的 brief 只到
它後面第一個計畫層級標題為止（`task-brief` 會指名），所以那
之後的東西不在任何 brief 裡。讀那些章節，把它們指名的每個
檢查都跑一遍，逐行比對 `Expected:`；任何失敗像失敗的步驟一樣
在建包之前修好。計畫作者備註（self-review、執行交接）不是步驟。

用絕對路徑跑
`bash ../subagent-driven-development/scripts/review-package PLAN_FILE MERGE_BASE HEAD`
（從你執行的 working tree；MERGE_BASE = branch 開始的 commit，
例如 `git merge-base main HEAD`），然後照它印出的檔案審查。

**有 subagent 工具：** 用最強可用模型派審查者——整個 branch 的
審查是判斷型任務——套用 `requesting-code-review` 的
`code-reviewer.md` 模板（見 `skills/requesting-code-review/`），
附上包的路徑、計畫和規格路徑、計畫的審查焦點區逐字內容（如果
有的話：計畫測試沒碰到的輸入類別和失敗模式——審查者逐一刻意
檢查）、以及指向 ledger 裡 `Ruling:` 行的指標，讓它能衡量你做的
決定。明確指定模型；省略模型會繼承 session 的，未必是最強的。
這是整個 run 買到的唯一一份新 context。不要跳過，也不要用你
自己讀 diff 取代它。

**沒有 subagent 工具：** 讀 code-reviewer.md，對著包自己做那個
審查，作為最後一個任務 ledger 行之後的獨立一輪。把
`Final review: self-review (no subagent tool)` 寫進 ledger，
並在最終訊息裡說明：作者自審比全新 reviewer 弱，你的搭檔在
合併前決定這樣夠不夠。

在對任何發現行動之前先分級。審查者的嚴重度標籤是建議；閘門是
你的。它的「拒絕判斷」清單也是你的：上面每一行都是你做的裁決
並記進 ledger，和計畫衝突一模一樣——
`Final: Ruling: <審查者擱置的行為> — <合理使用者會得到什麼，
以及為什麼成立或為什麼現在變成發現> — <錯了的代價>`。
先按效果重新分級：規格是願景文件，發現的等級是「這個軟體
出貨後合理使用者得到什麼」，不是「規格有沒有點名觸發它的
輸入」——把發現標成 Minor 因為規格沉默的審查者，分的是規格
不是效果。然後：

- **Critical 和 Important** 進入修復 pass。
- **Minor** 記成 `Final: minor (deferred): <一句話>` 進 ledger，
  也進你最終訊息的「Deferred minors」。Minor 永遠不進修復 pass，
  也永遠不變成 ruling——ruling 是對衝突的決定，不是你婉拒
  潤飾建議的註記。

自己修 Critical 和 Important 發現——你在這裡就是實作者——
**一次** pass。每個修復用 TDD 驗證，不用第二個 reviewer：
寫重現發現的測試、看它失敗、讓它通過、然後跑整個 suite。
每個記成 `Final: fixed <finding> — <test name> RED→GREEN,
suite <N>/<N>`。沒有先失敗過的測試的修復不算驗證；pass 之後
suite 不綠代表 pass 沒結束。不要派 re-review：它會重讀一個
covering 測試已經回答「處理了」、suite 跑過已經回答「沒弄壞」
的 diff。

你決定不修的發現是 ruling——
`Final: Ruling: <finding> — <程式碼為什麼站得住> — <錯了的代價>`——
進你的 rulings 清單給對方。沒有第二個修復 pass。

## 收尾

刪掉任何東西之前，把 ledger 裡每一行含 `Ruling:` 的收進你的
最終訊息，放在「我做的裁決」下，按你做的順序，每個附錯了的
代價；每個 `minor (deferred)` 行放「Deferred minors」下。兩份
清單都要窮盡。你的最終訊息是你替對方做的決定——和你選擇不
行動的發現——唯一到達他們的地方。

最終審查乾淨、修復已 commit 之後，刪掉這份計畫的 workspace
目錄——git 歷史現在就是紀錄。兄弟目錄屬於別的計畫；別碰。

使用 `finishing-a-development-branch`。

## 常見自我合理化

| 藉口 | 現實 |
|------|------|
| 「他們說實作它，repo 在 main 上，所以 main 沒差」 | 要求的是做這件事，不是放哪。先建 branch；他們準備好自己合。 |
| 「我記得任務 N 說什麼」 | 你記得的是摘要。brief 有確切的值。去讀。 |
| 「計畫的程式碼是對的，跳過看測試失敗」 | 從沒見它失敗過的測試證明不了任何事。這是一個步驟。跑它。 |
| 「最後統一跑完整 suite，不用每步驟跑」 | 每步驟跑是你知道是哪一步弄壞的方式。任務結尾那次跑是契約，不是替代品。 |
| 「計畫這裡錯了，我就做對的事」 | 做對的事，並把裁決記進 ledger。沒記的偏離是暗中做的決定。 |
| 「幾個任務後再補 ledger 行」 | compaction 不挑方便的時刻。每任務一行，跟 commit 同一則訊息。 |
| 「下一個任務前先跟他們確認」 | 他們選 inline 就是要少花。他們的時間不是用進度提示燒的。只有四個停止點會停你。 |
| 「我自己仔細讀過 diff，最後 reviewer 多餘」 | 同一個作者，同一批盲點。reviewer 是這個 run 買到的唯一新 context。 |
| 「測試應該會過，改動很小」 | 「應該」不是證據。契約要求指令和它的輸出。 |
| 「subagent 又慢又貴，最後審查也跳過」 | inline 已經拿掉每任務 reviewer。一次整個 branch 的審查是地板，不是天花板。 |
| 「reviewer 說 Minor 就是 Minor」 | 標籤分的是規格的沉默。分的是那個人得到什麼。重新分級，然後才過閘門。 |
| 「修法很明顯，不用先寫失敗測試」 | 失敗的測試是發現是真的、現在沒了的唯一證明。沒有它你只有一份 diff 和一個希望。 |
| 「順手把 minor 也修了」 | 你修的每個 minor 都是對方沒要求的一次測試、一次修復、一次 suite 跑。記進 ledger；由對方決定。 |

> 改編自 obra/superpowers 的 executing-plans skill（MIT License）。
> 腳本部分（sdd-workspace / task-start / task-done / review-package）
> 為上游輔助工具；沒有它們時依內文說明用 ledger 手動等效執行。
