---
name: finishing-a-development-branch
description: "實作完成、所有測試通過、需要決定怎麼整合工作的時候使用。Use when implementation is complete, all tests pass, and you need to decide how to integrate the work."
---

# 完成開發分支

## 概觀

**核心原則：** 驗證測試 → 偵測環境 → 提供選項 → 執行選擇 → 清理。

**開始時宣告：**「我在用 finishing-a-development-branch skill 完成這項工作。」

## 從未 commit 的檔案不是你能刪的

worktree 裡從未 commit 的檔案（`git status --porcelain` 列出的任何東西）在別處不存在：不在任何分支、不在 git 歷史、無法復原。不要自己刪它，用任何方式：沒有 `rm`、沒有 `git clean`、沒有 `git stash`、沒有 `git checkout`/`git restore`、沒有 `git worktree remove --force`。「清理」、「移除 worktree」和「刪分支」都不涵蓋這些檔案。只有你搭檔對這些特定檔案的回答才算數。

如果你問了但沒得到答案（問題被跳過、session 非互動、或他們沒回），答案是**保留**：留著檔案和它們的 worktree，完成其他工作，結束回合時附上檔案清單和問題。

## 步驟 1：驗證測試

跑專案完整測試套件（`npm test` / `cargo test` / `pytest` / `go test ./...`）。

**測試失敗：** 回報失敗並停止——選單在綠燈之後：

```
Tests failing (<N> failures). Must fix before completing:

[Show failures]
```

**測試通過：** 繼續步驟 2。

## 步驟 2：偵測環境

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
# 現在抓，還在工作區裡——步驟 5 會先換目錄
# 步驟 6 清理需要這個值
WORKTREE_PATH=$(git rev-parse --show-toplevel)
```

如果 `GIT_DIR != GIT_COMMON`，列出只存在於這個 worktree 的檔案：

```bash
git status --porcelain -uall
```

有輸出的話，搭檔決定這些檔案命運之前 worktree 不能清理（見步驟 6）。測試和選定的整合方式仍可進行。

Superpowers 自己的計畫工作區和持久化 brainstorm session 會忽略自己，所以 `git status` 省略它們，步驟 6 的 `git worktree remove` 會刪掉它們不拒絕。也從 worktree 頂部檢查倖存目錄：

```bash
find .superpowers/sdd .superpowers/brainstorm -mindepth 1 -maxdepth 1 -type d 2>/dev/null || true
```

每個印出的目錄（未完成或兄弟計畫工作區、或持久化的 `--project-dir` brainstorm session）和上面的 `git status` 清單一併計數，搭檔決定前停止清理（見步驟 6）。

這決定顯示哪個選單和清理怎麼做：

| 狀態 | 選單 | 清理 |
|------|------|------|
| `GIT_DIR == GIT_COMMON`（一般 repo） | 標準 3 選項 | 沒有 worktree 要清 |
| `GIT_DIR != GIT_COMMON`，命名分支 | 標準 3 選項 | 依來源（見步驟 6） |
| `GIT_DIR != GIT_COMMON`，detached HEAD | 簡化 2 選項（不能 merge） | 外部管理——留著 |

## 步驟 3：決定基底分支

基底分支是這項工作分叉出來的那個——通常在計畫、對話或分支 upstream 裡點名。還不知道的話問：「這個分支從 <你的最佳猜測> 分出來——對嗎？」合併前確認：合進錯的基底很貴才撤得回。

## 步驟 4：提供選項

**一般 repo 和命名分支 worktree——恰好提供這 3 個選項：**

```
Implementation complete. What would you like to do?

1. Merge back to <base-branch> locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)

Which option?
```

**Detached HEAD——恰好提供這 2 個選項：**

```
Implementation complete. You're on a detached HEAD (externally managed workspace).

1. Push as new branch and create a Pull Request
2. Keep as-is (I'll handle it later)

Which option?
```

照原樣提供選單——簡潔，每個選項都來自上面的清單。丟棄工作只在你的搭檔明確要求時才發生（見下方「如果你的搭檔要求丟棄工作」）。等他們回答；整合決定是他們的。

## 步驟 5：執行選擇

### 選項 1：本地合併

```bash
# 取主 repo 根目錄確保 CWD 安全
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"

# 先合併——驗證成功才移除任何東西
git checkout <base-branch>
git pull
git merge <feature-branch>

# 在合併結果上驗證測試
<test command>
```

合併結果測試失敗：停，留著 worktree 和分支，調查——還沒推送，合併是本地的可復原。

合併結果全綠後：清理 worktree（步驟 6），然後刪分支：

```bash
git branch -d <feature-branch>
```

### 選項 2：推送並建 PR

```bash
git push -u origin <feature-branch>
# 從 detached HEAD，給遠端命名新分支：
# git push origin HEAD:refs/heads/<new-branch>
```

然後用 forge 的工具對 <base-branch> 建 pull/merge request——有 CLI 就用 CLI，或用大多數 forge 推送時印的建立 URL——遵循 repo 的 PR 模板和慣例（如有），把 URL 回報給搭檔。

如果計畫執行者的最終訊息列了 deferred minors 或 parked findings，把那些行複製進 PR 描述的「Deferred items」：那是你搭檔審查的地方，它比 session 活得久。

留著 worktree——搭檔在那裡迭代 PR 回饋。

### 選項 3：保持原樣

回報：「Keeping branch <name>. Worktree preserved at <path>.」

### 如果你的搭檔要求丟棄工作

這條路只在明確要求丟掉工作的回應中存在。先確認：

```
This will permanently delete:
- Branch <name>
- All commits: <commit-list>
- Worktree at <path>

Type 'discard' to confirm.
```

等那個精確確認。到了之後：

```bash
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
```

然後清理 worktree（步驟 6）並強制刪分支：

```bash
git branch -D <feature-branch>
```

## 步驟 6：清理工作區

**選項 1 和確認丟棄時跑。** 選項 2 和 3 永遠保留 worktree。兩個呼叫者都已換到主 repo 根目錄——worktree 移除必須從 worktree 外跑——用步驟 2 在換目錄前抓的 `GIT_DIR`/`GIT_COMMON`/`WORKTREE_PATH` 值。

**如果 `GIT_DIR == GIT_COMMON`：** 一般 repo，沒有 worktree 要清。完成。

**如果 `WORKTREE_PATH` 在 `.worktrees/` 或 `worktrees/` 下，或在你的指令宣告的 worktree 目錄下：** Superpowers 建了這個 worktree——清理歸我們：

只有當對 `"$WORKTREE_PATH"` 重跑的兩個步驟 2 檢查（`git -C "$WORKTREE_PATH" status --porcelain -uall` 和 `find "$WORKTREE_PATH/.superpowers/sdd" "$WORKTREE_PATH/.superpowers/brainstorm" -mindepth 1 -maxdepth 1 -type d 2>/dev/null || true`）都沒有輸出時（`git worktree remove` 刪 `.superpowers/` 不拒絕），才跑下面區塊：

```bash
git worktree remove "$WORKTREE_PATH"
git worktree prune  # 自我修復：清掉任何過期註冊
```

**如果移除被拒**（`contains modified or untracked files`），或步驟 2 列了檔案：worktree 裝著別處不存在的檔案——未 commit 的計畫、筆記或草稿工作。在這裡停止清理。留著 worktree、它的檔案和分支原樣，然後問：

```
Merged and tested. I stopped before removing the worktree, because these
files in <path> were never committed and exist nowhere else (not in git
history):

<file list>

a. Commit them to <branch>, then I remove the worktree
b. Move them into <main repo root>, then I remove the worktree
c. Delete them permanently
d. Leave the worktree as it is

Which?
```

只按他們選的做。沒答案就是 (d)，留著 worktree。絕不替他們選 (c) 刪除，也絕不把已刪檔案描述成可復原。

`.superpowers/` 下的目錄是本地草稿和 mockup，不是分支 commit——移進 `<main repo root>`、刪掉、或留著 worktree；絕不 commit 或 force-add（`git add -f`）它們。兩個步驟 2 檢查都沒輸出後，移除 worktree。

**否則：** 主機環境擁有這個工作區——留著。如果你的平台提供 workspace-exit 工具，用它。

## 速查

| 選項 | 合併 | 推送 | 留 worktree | 清分支 |
|------|------|------|-------------|--------|
| 1. 本地合併 | 是 | — | — | 是 |
| 2. 建 PR | — | 是 | 是 | — |
| 3. 保持原樣 | — | — | 是 | — |
| 丟棄（僅明確要求） | — | — | — | 是（強制） |

## 常見自我合理化

| 藉口 | 現實 |
|------|------|
| 「這個 session 早些時候測試過了」 | 在你要整合的那棵樹上跑套件。綠燈只證明它跑的那棵樹。 |
| 「他們明顯想合併」 | 整合是你搭檔的決定。提供選單然後等。 |
| 「他們好像用完這功能了——我提議丟棄」 | 選單照原樣就完整。丟棄只在搭檔明說時發生。 |
| 「『好，清掉它』算確認」 | 只有打出 `discard` 這個字才授權刪除。 |
| 「PR 開了，worktree 就是雜物了」 | PR 回饋在那個 worktree 修。工作落地前它都留著。 |
| 「那個 worktree 看起來過期了——我順便清」 | 只清 `.worktrees/` 或 `worktrees/` 下、或指令宣告 worktree 目錄下的。其他都是主機的。 |
| 「移除被拒——`--force` 只是完成清理」 | 拒絕意味著檔案只存在那個 worktree。`--force` 永久摧毀它們。給搭檔看並詢問。 |
| 「我先刪未追蹤檔案，移除就不用 `--force`」 | 和 `--force` 同樣的損失。`rm`、`git clean`、`git stash` 在這裡都是刪除。列清單並詢問。 |
| 「他們說清理，所以涵蓋這些檔案」 | 他們要求清理 worktree。他們還沒看過這些檔案。問檔案。 |
| 「我問了，問題被跳過，所以我自己判斷」 | 跳過的問題不是 yes。留檔案、留 worktree、在最終訊息問。 |
| 「只是草稿筆記」 | 你不知道它們值多少錢。只有搭檔知道。 |
| 「能從 git 歷史復原」 | 從未 commit 的檔案不在 git 歷史。刪了就沒了。 |
| 「合併結果失敗大概是 flaky」 | 失敗的合併結果停掉一切。調查期間分支和 worktree 留著。 |
| 「基底分支明顯是 main」 | 確認分叉點或問。合進錯基底很貴才撤得回。 |
| 「推送被拒——force-push 能修」 | 被拒的推送意味著遠端動了。調查；force-push 只在搭檔明確要求時。 |

> 改編自 obra/superpowers 的 finishing-a-development-branch skill（MIT License）。
