---
name: using-git-worktrees
description: "開始需要與目前工作區隔離的功能開發、或執行實作計畫之前使用——確保有隔離工作區，優先用原生工具，沒有才用 git worktree。Use when starting feature work that needs isolation or before executing implementation plans."
---

# 使用 Git Worktrees

## 概觀

確保工作發生在隔離的工作區。優先用平台的原生 worktree 工具。只有在沒有原生工具時才退回手動 git worktree。

**核心原則：** 先偵測既有隔離。再用原生工具。再退回 git。絕不跟 harness 對抗。

**開始時宣告：**「我在用 using-git-worktrees skill 設定隔離工作區。」

## 步驟 0：偵測既有隔離

**建立任何東西之前，先查你是不是已經在隔離工作區裡。**

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
START_HEAD=$(git rev-parse --verify HEAD 2>/dev/null || echo unborn)
printf 'GIT_DIR=%s\nGIT_COMMON=%s\nBRANCH=%s\nSTART_HEAD=%s\n' "$GIT_DIR" "$GIT_COMMON" "$BRANCH" "$START_HEAD"
```

把印出的 `START_HEAD`（`<START_HEAD>`）留在可見處，以防步驟 1a 的原生工具在新 worktree 從別的基底開始。

**Submodule 防護：** 下「已經在 worktree」結論之前，先確認你不是在 submodule 裡：

```bash
# 如果回傳路徑，你在 submodule 裡，不是 worktree——當一般 repo 處理
git rev-parse --show-superproject-working-tree 2>/dev/null
```

**如果 `GIT_DIR != GIT_COMMON`（且不是 submodule）：** 你已經在 linked worktree 裡。跳到步驟 2（專案設定）。不要再建 worktree。

回報分支狀態：
- 在分支上：「已在隔離工作區 `<path>`，分支 `<name>`。」
- Detached HEAD：「已在隔離工作區 `<path>`（detached HEAD，外部管理）。結束時需要建分支。」

**如果 `GIT_DIR == GIT_COMMON`（或在 submodule 裡）：** 你在一般 repo checkout。

使用者已經在你的指令裡表明 worktree 偏好嗎？沒有的話，建 worktree 前先徵得同意：

> 「要我設定一個隔離的 worktree 嗎？它能保護你目前的分支不被改動。」

已宣告的偏好直接照做不用問。使用者拒絕同意就原地工作，跳到步驟 2。

## 步驟 1：建立隔離工作區

**有兩種機制。依序嘗試。**

### 1a. 原生 Worktree 工具（優先）

使用者已要求隔離工作區（步驟 0 同意）。你有建立 worktree 的工具嗎？可能叫 `EnterWorktree` 或 `create_worktree` 的工具、`/worktree` 指令、或 `--worktree` flag。如果有就用（工具接受基底 ref 或 revision 時傳 `<START_HEAD>`），然後在步驟 2 前驗證基底 commit。

原生工具自動處理目錄位置、分支建立和清理。有原生工具時用 `git worktree add` 會產生 harness 看不到也管不了的幽靈狀態。

**在新 worktree 裡工作。** 有些工具會把你的 session 移進去（`EnterWorktree` 會）；有些（`create_worktree`）留你在原 checkout 並回傳新路徑。在那個新 worktree 路徑裡跑基底檢查、步驟 2、步驟 3 和所有工作，不是在你出發的 checkout。

**步驟 2 前驗證基底 commit。** `<START_HEAD>` 是 `unborn` 就跳過。原生工具可能從遠端預設分支而不是 `<START_HEAD>` 開始新 worktree，留下例如剛寫的計畫這類未推送的本地 commit。在新 worktree 裡跑：

```bash
if [ "$(git rev-parse HEAD)" != "<START_HEAD>" ]; then
    if git merge-base --is-ancestor HEAD "<START_HEAD>"; then
        git merge --ff-only "<START_HEAD>"
    elif ! git merge-base --is-ancestor "<START_HEAD>" HEAD; then
        echo "DIVERGED: worktree=$(git rev-parse --short HEAD) start=<START_HEAD>"
    fi
fi
```

如果印出 `DIVERGED:`（或 `git merge --ff-only` 失敗），停下來問你的搭檔要建在哪個 commit 上，先別 reset 任何東西。否則繼續步驟 2。

只有沒有原生 worktree 工具可用時才進步驟 1b。

### 1b. Git Worktree 後備

**只有步驟 1a 不適用時才用**——沒有原生 worktree 工具。用 git 手動建 worktree。

#### 目錄選擇

依優先順序。明確的使用者偏好永遠勝過觀察到的檔案系統狀態。

1. **查你的指令裡有沒有宣告的 worktree 目錄偏好。** 使用者已指定就直接用不用問。

2. **查既有的專案內 worktree 目錄：**
   ```bash
   ls -d .worktrees 2>/dev/null     # 優先（隱藏）
   ls -d worktrees 2>/dev/null      # 備選
   ```
   找到就用。兩個都有用 `.worktrees`。

3. **沒有其他指引**就預設專案根目錄的 `.worktrees/`。

#### 安全驗證（僅專案內目錄）

選中的目錄在 repo 外部就跳過（例如指令裡宣告的外部路徑——`git check-ignore` 在 repo 外 exit 128）。

**在專案內目錄建 worktree 前必須驗證它被 gitignore**（代入上面選的專案內目錄，例如 `.worktrees`）：

```bash
git check-ignore -q "<project-local-worktree-dir>/"
```

**如果沒被 ignore（exit 1）：** 加進 `.gitignore`，commit 變更，然後繼續。

**為什麼關鍵：** 防止不小心把 worktree 內容 commit 進 repo。

#### 建立 Worktree

```bash
# 依選的位置決定路徑
worktree_path="$LOCATION/$BRANCH_NAME"

git worktree add "$worktree_path" -b "$BRANCH_NAME"
cd "$worktree_path"
```

**沙箱後備：** `git worktree add` 因權限錯誤失敗（沙箱拒絕）時，告訴使用者沙箱擋了 worktree 建立、改在目前目錄工作。然後原地跑設定和基線測試。

## 步驟 2：專案設定

自動偵測並跑適當設定：

```bash
# Node.js
if [ -f package.json ]; then npm install; fi

# Rust
if [ -f Cargo.toml ]; then cargo build; fi

# Python
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
if [ -f poetry.lock ] || grep -q '\[tool\.poetry\]' pyproject.toml 2>/dev/null; then poetry install; fi

# Go
if [ -f go.mod ]; then go mod download; fi
```

## 步驟 3：驗證乾淨基線

跑測試確保工作區從乾淨狀態開始：

```bash
# 用專案適合的指令
npm test / cargo test / pytest / go test ./...
```

**測試失敗：** 回報失敗，問要繼續還是調查。

**測試通過：** 回報就緒。

### 回報

```
Worktree ready at <full-path>
Tests passing (<N> tests, 0 failures)
Ready to implement <feature-name>
```

## 速查

| 情況 | 動作 |
|------|------|
| 已在 linked worktree | 跳過建立（步驟 0） |
| 在 submodule | 當一般 repo（步驟 0 防護） |
| 有原生 worktree 工具 | 用它（步驟 1a） |
| 沒有原生工具 | git worktree 後備（步驟 1b） |
| `.worktrees/` 存在 | 用它（驗證被 ignore） |
| `worktrees/` 存在 | 用它（驗證被 ignore） |
| 兩個都有 | 用 `.worktrees/` |
| 都沒有 | 查指令檔，預設 `.worktrees/` |
| 目錄沒被 ignore | 加進 .gitignore + commit |
| 建立時權限錯誤 | 沙箱後備，原地工作 |
| 基線測試失敗 | 回報失敗 + 詢問 |
| 沒有 package.json/Cargo.toml | 跳過依賴安裝 |
| 計畫碰多個 repo | 每個 repo 建對應 worktree，同分支名 |

## 常見自我合理化

| 藉口 | 現實 |
|------|------|
| 「我明顯不在 worktree——不用查」 | 跑步驟 0。Harness 建的隔離和 submodule 都騙得過眼睛；偵測指令說了算。 |
| 「`git worktree add` 比找原生工具快」 | 原生工具（如 `EnterWorktree`）擁有位置、分支和清理。繞過它是最大錯誤——它產生 harness 看不到的幽靈狀態。 |
| 「worktree 目錄肯定已被 ignore」 | 跑 `git check-ignore`。沒 ignore 的 worktree 目錄會把整棵樹 commit 進 repo。 |
| 「任何目錄名都行」 | 明確指令 > 既有專案內目錄 > `.worktrees/` 預設。 |
| 「工作區是新的——基線測試可以等」 | 髒基線讓之後每個失敗都含糊。現在跑測試；要不要越過失敗是你搭檔的決定。 |

> 改編自 obra/superpowers 的 using-git-worktrees skill（MIT License）。
