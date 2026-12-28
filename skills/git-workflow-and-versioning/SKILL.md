---
name: git-workflow-and-versioning
description: "組織 git 工作流程。做任何程式碼變更時使用。commit、分支、解衝突、把髒工作樹的未 commit 工作拆成乾淨原子 commit、開或審 pull request、推到遠端、或需要跨多個平行串流組織工作時使用。切 release、選 semantic version bump、打 tag、寫 changelog 時使用。被要求為變更寫 commit 訊息或 changelog 條目、或把變更拆成 commits 時使用，即使 diff 是內嵌貼上的、訊息看起來很容易從它寫出來。Structures git workflow practices."
---

# Git 工作流程與版本控制

## 概觀

Git 是你的安全網。把 commit 當存檔點、分支當沙盒、歷史當文件。AI agent 高速產生程式碼的時代，有紀律的版本控制是讓變更可管理、可審查、可逆的機制。

## 何時使用

永遠。每個程式碼變更都走 git。

## 核心原則

### Trunk-Based 開發（推薦）

讓 `main` 永遠可部署。在短命 feature 分支工作，1–3 天內 merge 回來。長命開發分支是隱藏成本——它們分歧、製造 merge 衝突、延遲整合。DORA 研究一致顯示 trunk-based 開發與高效能工程團隊相關。

```
main ──●──●──●──●──●──●──●──●──●──  (always deployable)
        ╲      ╱  ╲    ╱
         ●──●─╱    ●──╱    ← short-lived feature branches (1-3 days)
```

這是推薦的預設。用 gitflow 或長命分支的團隊可以把原則（原子 commit、小變更、描述性訊息）適配到它們的分支模型——commit 紀律比特定分支策略更重要。

- **Dev 分支是成本。** 分支活一天就累積一天 merge 風險。
- **Release 分支可接受。** 需要在 main 前進時穩定 release 時。
- **Feature flag > 長分支。** 寧可把未完成工作部署在 flag 後面，也不要讓它在分支上掛數週。

### 1. 早 commit、勤 commit

每個成功增量各自一個 commit。不要累積大量未 commit 變更。

```
工作模式：
  實作切片 → 測試 → 驗證 → Commit → 下一個切片

不是這樣：
  全部實作 → 祈禱能用 → 巨型 commit
```

Commit 是存檔點。如果下一個變更弄壞東西，你能立刻回到最後已知好的狀態。

### 2. 原子 Commit

每個 commit 做一個邏輯單位：

```
# 好：每個 commit 自足
git log --oneline
a1b2c3d Add task creation endpoint with validation
d4e5f6g Add task creation form component
h7i8j9k Connect form to API and add loading state
m1n2o3p Add task creation tests (unit + integration)

# 壞：全部混在一起
git log --oneline
x1y2z3a Add task feature, fix sidebar, update deps, refactor utils
```

### 3. 描述性訊息

Commit 訊息解釋*為什麼*，不只是*什麼*：

```
# 好：解釋意圖
feat: add email validation to registration endpoint

Prevents invalid email formats from reaching the database.
Uses Zod schema validation at the route handler level,
consistent with existing validation patterns in auth.ts.

# 壞：描述 diff 一眼看得出的東西
update auth.ts
```

**格式：**
```
<type>: <short description>

<optional body explaining why, not what>
```

**類型：**
- `feat` — 新功能
- `fix` — Bug 修復
- `refactor` — 既不修 bug 也不加功能的程式碼變更
- `test` — 加或更新測試
- `docs` — 只文件
- `chore` — 工具、依賴、設定

### 4. 分開關切

不要把格式變更和行為變更混在一起。不要把重構和功能混在一起。每種變更應該是獨立 commit——理想是獨立 PR：

```
# 好：分開關切
git commit -m "refactor: extract validation logic to shared utility"
git commit -m "feat: add phone number validation to registration"

# 壞：混合關切
git commit -m "refactor validation and add phone number field"
```

**重構和功能工作分開。** 重構變更和功能變更是兩個不同變更——分開提交。這讓每個變更更易審查、更易 revert、歷史更易懂。小清理（改變數名）可由 reviewer 裁量併入功能 commit。

### 5. 控制變更大小

目標每 commit/PR 約 100 行。超過約 1000 行的變更應拆開。大變更怎麼拆見 `code-review-and-quality` 的拆解策略。

```
~100 行   → 易審查、易回滾
~300 行   → 單一邏輯變更可接受
~1000 行  → 拆成更小變更
```

## 分支策略

### Feature 分支

```
main (always deployable)
  │
  ├── feature/task-creation    ← One feature per branch
  ├── feature/user-settings    ← Parallel work
  └── fix/duplicate-tasks      ← Bug fixes
```

- 從 `main`（或團隊預設分支）分出
- 保持短命（1–3 天內 merge）——長命分支是隱藏成本
- merge 後刪分支
- 未完成功能偏好 feature flag 而非長命分支

### 分支命名

```
feature/<short-description>   → feature/task-creation
fix/<short-description>       → fix/duplicate-tasks
chore/<short-description>     → chore/update-deps
refactor/<short-description>  → refactor/auth-module
```

## 用 Worktree 工作

平行 AI agent 工作用 git worktree 同時跑多個分支：

```bash
# 在新 feature 分支上建 worktree
git worktree add -b feature/task-creation ../project-feature-a
git worktree add -b feature/user-settings ../project-feature-b

# 對既有分支，路徑放前面：
# git worktree add ../project-feature-a feature/task-creation

# 每個 worktree 是獨立目錄有自己的分支
# Agent 可以平行工作互不干擾
ls ../
  project/              ← main branch
  project-feature-a/    ← task-creation branch
  project-feature-b/    ← user-settings branch

# 完成後 merge 並清理
git worktree remove ../project-feature-a
```

好處：
- 多個 agent 可同時在不同功能工作
- 不需切分支（每個目錄有自己的分支）
- 實驗失敗就刪 worktree——什麼都不丟
- 變更被隔離直到明確 merge

## 存檔點模式

```
Agent 開始工作
    │
    ├── 做一個變更
    │   ├── 測試過？→ Commit → 繼續
    │   └── 測試敗？→ 回到最後 commit → 調查
    │
    ├── 做另一個變更
    │   ├── 測試過？→ Commit → 繼續
    │   └── 測試敗？→ 回到最後 commit → 調查
    │
    └── 功能完成 → 所有 commit 形成乾淨歷史
```

這模式意味著你最多只丟一個增量的工作。Agent 跑偏時，`git reset --hard HEAD` 帶你回最後成功狀態。

## 變更摘要

任何修改後，提供結構化摘要。這讓審查更容易、記錄範圍紀律、攤開非預期變更：

```
CHANGES MADE:
- src/routes/tasks.ts: Added validation middleware to POST endpoint
- src/lib/validation.ts: Added TaskCreateSchema using Zod

THINGS I DIDN'T TOUCH (intentionally):
- src/routes/auth.ts: Has similar validation gap but out of scope
- src/middleware/error.ts: Error format could be improved (separate task)

POTENTIAL CONCERNS:
- The Zod schema is strict — rejects extra fields. Confirm this is desired.
- Added zod as a dependency (72KB gzipped) — already in package.json
```

這模式早期抓錯誤假設，給 reviewer 清楚的變更地圖。「DIDN'T TOUCH」段尤其重要——它顯示你行使了範圍紀律，沒去擅自翻新。

## Commit 前衛生

給機器消費的 status、diff 和歷史輸出，用上游 `references/shared/agent-first-clis.md` 的穩定 Git 格式和安全邊界。

每次 commit 前：

```bash
# 1. 檢查你要 commit 什麼
git diff --staged

# 2. 確保沒有秘密（只列匹配的檔名——有輸出就檢查它們）
git diff --staged -i -G'password|secret|api_key|token' --name-only

# 3. 跑測試
npm test

# 4. 跑 lint
npm run lint

# 5. 跑型別檢查
npx tsc --noEmit
```

用 git hook 自動化：

```json
// package.json (using lint-staged + husky)
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md}": ["prettier --write"]
  }
}
```

## 處理產生檔

- **Commit 產生檔**只在專案預期時（如 `package-lock.json`、Prisma migrations）
- **不 commit**建置輸出（`dist/`、`.next/`）、環境檔（`.env`）或 IDE 設定（`.vscode/settings.json` 除非共享）
- **有 `.gitignore`** 涵蓋：`node_modules/`、`dist/`、`.env`、`.env.local`、`*.pem`

## 用 Git 除錯

```bash
# 找是哪個 commit 引入 bug
git bisect start
git bisect bad HEAD
git bisect good <known-good-commit>
# Git 在中點 checkout；每點跑你的測試收窄範圍

# 看最近改了什麼
git log --oneline -20
git diff HEAD~5..HEAD -- src/

# 找誰最後改了某行
git blame src/services/task.ts

# 搜 commit 訊息關鍵字
git log --grep="validation" --oneline
```

## Release 與版本控制

Commit 是*你*追蹤變更的方式；**版本**是你的*消費者*追蹤它的方式。當任何其他東西依賴你的程式碼——另一個團隊、已發佈套件、已部署客戶端——「main 上最新」就不再是「我跑的是什麼、升級安不安全」的足夠答案。版本號和 changelog 是回答它的契約。

### Semantic Versioning

對有消費者的東西，版本 `MAJOR.MINOR.PATCH`，讓數字承載意義：

```
  MAJOR  breaking change — 消費者必須改程式碼才能升級
  MINOR  新功能，向後相容——安全升級
  PATCH  bug 修復，向後相容——安全升級
```

數字是承諾，所以讓程式碼匹配它。改變消費者依賴行為的「patch」是披著 disguise 的 major 變更（Hyrum 定律——見 `api-and-interface-design` skill）。不確定變更是不是 breaking 時，假設它是；意外的 major 遠比弄壞的消費者便宜。

### Tag release，讓 tag 是真相來源

Release 是歷史的不可變點，不是移動的分支。Tag 它讓它永遠可重現：

```bash
git tag -a v1.4.0 -m "Release 1.4.0"
git push origin v1.4.0
```

從 tag 推導版本，而不是在散落檔案手改，讓產物、tag 和 changelog 永不分歧。

### 寫給人類看的 changelog

Changelog 不是 `git log`。它是策劃過的、面向消費者的「什麼變了、我該在意嗎？」的回答——按 `Added / Changed / Fixed / Deprecated / Removed / Security` 分組，新的在上，每條以使用者影響而非內部機制措辭。

```markdown
## [1.4.0] - 2025-06-12
### Added
- Bulk task import via CSV
### Fixed
- Timezone drift in recurring task due dates
### Deprecated
- `GET /v1/tasks/all` — use the paginated `GET /v1/tasks` (removal in 2.0)
```

在做出變更的同一個變更裡寫條目，在影響還新鮮時——不是 release 時從 commit 考古重建。Breaking change 附遷移說明和棄用窗口（遵循 `deprecation-and-migration` skill）；實際出貨 release 是 `shipping-and-launch` skill 的工作——本節是餵給它的版本契約。

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「功能完成再 commit」 | 一個巨型 commit 無法審查、除錯或回滾。每個切片都 commit。 |
| 「訊息不重要」 | 訊息是文件。未來的你（和未來的 agent）需要理解什麼變了、為什麼。 |
| 「之後再 squash」 | Squash 摧毀開發敘事。從一開始就偏好乾淨增量 commit。 |
| 「分支增加開銷」 | 短命分支免費且防衝突工作碰撞。長命分支才是問題——1–3 天內 merge。 |
| 「之後再拆這個變更」 | 大變更更難審查、更危險部署、更難回滾。提交前拆，不是之後。 |
| 「不需要 .gitignore」 | 直到 `.env` 裝著正式秘密被 commit。立刻設好。 |
| 「只是小修，bump patch」 | 檢查消費者能觀察到什麼。他們依賴的行為變更是 major，不管 diff 多小。 |
| 「changelog 就是 commit log」 | Commit 是給你的；changelog 是給消費者的，按影響策劃。從原始 commit 產生會埋掉重點。 |
| 「release 時再寫 changelog」 | 到那時影響從記憶重建，一半都缺了。隨變更一起寫條目。 |

## 警訊

- 大量未 commit 變更累積
- 「fix」、「update」、「misc」這類 commit 訊息
- 格式變更和行為變更混在一起
- 專案沒有 `.gitignore`
- Commit `node_modules/`、`.env` 或建置產物
- 與 main 顯著分歧的長命分支
- 對共享分支 force-push
- breaking change 用 minor 或 patch 版本 bump 出貨
- 沒 tag 的 release，或版本號手改得和 tag 不同步
- 面向使用者的 release 沒 changelog 條目，或 changelog 只是倒出 commit 訊息

## 驗證

每個 commit：

- [ ] Commit 做一個邏輯單位
- [ ] 訊息解釋為什麼，遵循類型慣例
- [ ] Commit 前測試通過
- [ ] diff 裡沒有秘密
- [ ] 沒有格式變更和行為變更混在一起
- [ ] `.gitignore` 涵蓋標準排除

每個 release（有消費者的東西）：

- [ ] 版本 bump 匹配變更：breaking → major、additive → minor、fix → patch
- [ ] Release 有 tag，版本從 tag 推導，不是手改不同步
- [ ] Changelog 對此版本有策劃過、人可讀、按影響分組的條目

> 改編自 addyosmani/agent-skills 的 git-workflow-and-versioning skill（MIT License）。
