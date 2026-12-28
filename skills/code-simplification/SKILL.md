---
name: code-simplification
description: "在不改變行為的前提下簡化程式碼提升可讀性。重構程式碼提升清晰度時使用。程式碼能用但比應該的更難讀、難維護、難擴充時使用。審查累積不必要複雜度的程式碼時使用。被要求簡化、清理或降低一個已能運作函式或模組的巢狀層級時使用，即使程式碼是內嵌貼上的、其他什麼都不用改。Simplifies code for clarity without changing behavior."
---

# 程式碼簡化

> 靈感來自 [Claude Code Simplifier plugin](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md)。在此改編為模型無關、流程驅動的 skill，適用任何 AI coding agent。

## 概觀

透過降低複雜度簡化程式碼，同時精確保留行為。目標不是更少行數——是更容易讀、理解、修改和除錯的程式碼。每個簡化必須通過一個簡單測試：「新隊友會比原版更快看懂嗎？」

## 何時使用

- 功能做完測試過了，但實作感覺比需要的更重
- Code review 時可讀性或複雜度被標記
- 遇到深巢狀邏輯、長函式或不清楚的名字
- 重構趕工寫出來的程式碼
- 合併散落多檔的相關邏輯
- 合併引入重複或不一致的變更後

**何時不用：**

- 程式碼已乾淨可讀——不要為簡化而簡化
- 你還不懂程式碼在做什麼——先理解再簡化
- 程式碼是效能關鍵且「更簡單」版本會明顯更慢
- 你正要整個重寫模組——簡化拋棄式程式碼浪費力氣

## 五個原則

### 1. 精確保留行為

不改程式碼做什麼——只改它表達的方式。所有輸入、輸出、副作用、錯誤行為和邊界案例必須完全一致。不確定簡化保留行為就別做。

```
每個變更前問：
→ 這對每個輸入產生相同輸出嗎？
→ 這保持相同錯誤行為嗎？
→ 這保留相同副作用和順序嗎？
→ 所有既有測試不用修改仍通過嗎？
```

### 2. 遵循專案慣例

簡化意味著讓程式碼更一致於程式碼庫，不是強加外部偏好。簡化前：

```
1. 讀 CLAUDE.md / 專案慣例
2. 研究鄰近程式碼如何處理類似模式
3. 匹配專案風格：
   - Import 排序和模組系統
   - 函式宣告風格
   - 命名慣例
   - 錯誤處理模式
   - 型別標註深度
```

破壞專案一致性的簡化不是簡化——是 churn。

### 3. 偏好清晰勝過聰明

需要心智暫停才能解析的緊湊版時，明確程式碼更好。

```typescript
// UNCLEAR: Dense ternary chain
const label = isNew ? 'New' : isUpdated ? 'Updated' : isArchived ? 'Archived' : 'Active';

// CLEAR: Readable mapping
function getStatusLabel(item: Item): string {
  if (item.isNew) return 'New';
  if (item.isUpdated) return 'Updated';
  if (item.isArchived) return 'Archived';
  return 'Active';
}
```

```typescript
// UNCLEAR: Chained reduces with inline logic
const result = items.reduce((acc, item) => ({
  ...acc,
  [item.id]: { ...acc[item.id], count: (acc[item.id]?.count ?? 0) + 1 }
}), {});

// CLEAR: Named intermediate step
const countById = new Map<string, number>();
for (const item of items) {
  countById.set(item.id, (countById.get(item.id) ?? 0) + 1);
}
```

### 4. 保持平衡

簡化有失敗模式：過度簡化。留意這些陷阱：

- **過度積極內聯**——移除給概念命名的 helper 讓呼叫點更難讀
- **合併不相關邏輯**——兩個簡單函式合成一個複雜函式不是更簡單
- **移除「不必要」抽象**——有些抽象為可擴充性或可測試性存在，不是複雜度
- **為行數最佳化**——更少行數不是目標；更快理解才是

### 5. 範圍限於變更的

預設簡化最近修改的程式碼。除非明確要求擴大範圍，避免順手重構不相關程式碼。無範圍簡化在 diff 製造雜訊並冒非預期回歸風險。

## 簡化流程

### 步驟 1：先理解再動手（切斯特頓柵欄）

改或移除任何東西前，先理解它為什麼存在。這是切斯特頓柵欄：如果你看到路中間的柵欄不懂為什麼在那，別拆。先理解理由，再決定理由是否仍適用。

```
簡化前回答：
- 這段程式碼的職責是什麼？
- 誰呼叫它？它呼叫誰？
- 邊界案例和錯誤路徑是什麼？
- 有定義預期行為的測試嗎？
- 為什麼可能這樣寫？（效能？平台限制？歷史原因？）
- 查 git blame：這段程式碼的原始上下文是什麼？
```

答不出這些你就沒準備好簡化。先讀更多上下文。

### 步驟 2：識別簡化機會

掃這些模式——每個都是具體訊號，不是模糊氣味：

**結構複雜度：**

| 模式 | 訊號 | 簡化 |
|------|------|------|
| 深巢狀（3+ 層） | 控制流難跟 | 抽條件成 guard clause 或 helper 函式 |
| 長函式（50+ 行） | 多重職責 | 拆成帶描述性名字的聚焦函式 |
| 巢狀三元 | 需要心智堆疊解析 | 換成 if/else 鏈、switch 或查表物件 |
| 布林參數旗標 | `doThing(true, false, true)` | 換成 options 物件或獨立函式 |
| 重複條件式 | 多處相同 `if` 檢查 | 抽成命名良好的 predicate 函式 |

**命名和可讀性：**

| 模式 | 訊號 | 簡化 |
|------|------|------|
| 通用名字 | `data`、`result`、`temp`、`val`、`item` | 改名描述內容：`userProfile`、`validationErrors` |
| 縮寫名字 | `usr`、`cfg`、`btn`、`evt` | 用全詞，除非縮寫是通用的（`id`、`url`、`api`） |
| 誤導名字 | 叫 `get` 卻也改狀態的函式 | 改名反映實際行為 |
| 解釋「是什麼」的註解 | `count++` 上方 `// increment counter` | 刪註解——程式碼夠清楚 |
| 解釋「為什麼」的註解 | `// Retry because the API is flaky under load` | 留著——它們帶程式碼表達不了的意圖 |

**冗餘：**

| 模式 | 訊號 | 簡化 |
|------|------|------|
| 重複邏輯 | 多處相同 5+ 行 | 抽成共享函式 |
| 死程式碼 | 不可達分支、未用變數、註解掉的區塊 | 移除（確認真死後） |
| 不必要抽象 | 不加價值的 wrapper | 內聯 wrapper，直接呼叫底層函式 |
| 過度工程模式 | 工廠的工廠、只有一個策略的 strategy | 換成簡單直接做法 |
| 冗餘型別斷言 | 斷言成已推斷的型別 | 移除斷言 |

### 步驟 3：增量套用變更

一次一個簡化。每個變更後跑測試。**重構變更和功能或 bug 修復變更分開提交。** 同時重構又加功能的 PR 是兩個 PR——拆開。

```
每個簡化：
1. 做變更
2. 跑測試套件
3. 測試過 → commit（或繼續下一個簡化）
4. 測試敗 → revert 並重新考慮
```

避免把多個簡化打包成單一未測變更。如果壞了，你需要知道是哪個簡化造成的。

**500 規則：** 如果重構會碰超過 500 行，投資自動化（codemod、sed 腳本、AST 轉換）而不是手改。那種規模的手動編輯容易出錯且審查累人。

### 步驟 4：驗證結果

所有簡化後，退一步評估整體：

```
前後對比：
- 簡化版真的更好懂嗎？
- 有引入與程式碼庫不一致的新模式嗎？
- diff 乾淨可審查嗎？
- 隊友會核准這個變更嗎？
```

如果「簡化」版比原版更難懂或難審，revert。不是每次簡化嘗試都成功。

## 語言特定指引

### TypeScript / JavaScript

```typescript
// SIMPLIFY: Unnecessary async wrapper
// Before
async function getUser(id: string): Promise<User> {
  return await userService.findById(id);
}
// After
function getUser(id: string): Promise<User> {
  return userService.findById(id);
}

// SIMPLIFY: Verbose conditional assignment
// Before
let displayName: string;
if (user.nickname) {
  displayName = user.nickname;
} else {
  displayName = user.fullName;
}
// After
const displayName = user.nickname || user.fullName;

// SIMPLIFY: Manual array building
// Before
const activeUsers: User[] = [];
for (const user of users) {
  if (user.isActive) {
    activeUsers.push(user);
  }
}
// After
const activeUsers = users.filter((user) => user.isActive);

// SIMPLIFY: Redundant boolean return
// Before
function isValid(input: string): boolean {
  if (input.length > 0 && input.length < 100) {
    return true;
  }
  return false;
}
// After
function isValid(input: string): boolean {
  return input.length > 0 && input.length < 100;
}
```

### Python

```python
# SIMPLIFY: Verbose dictionary building
# Before
result = {}
for item in items:
    result[item.id] = item.name
# After
result = {item.id: item.name for item in items}

# SIMPLIFY: Nested conditionals with early return
# Before
def process(data):
    if data is not None:
        if data.is_valid():
            if data.has_permission():
                return do_work(data)
            else:
                raise PermissionError("No permission")
        else:
            raise ValueError("Invalid data")
    else:
        raise TypeError("Data is None")
# After
def process(data):
    if data is None:
        raise TypeError("Data is None")
    if not data.is_valid():
        raise ValueError("Invalid data")
    if not data.has_permission():
        raise PermissionError("No permission")
    return do_work(data)
```

### React / JSX

```tsx
// SIMPLIFY: Verbose conditional rendering
// Before
function UserBadge({ user }: Props) {
  if (user.isAdmin) {
    return <Badge variant="admin">Admin</Badge>;
  } else {
    return <Badge variant="default">User</Badge>;
  }
}
// After
function UserBadge({ user }: Props) {
  const variant = user.isAdmin ? 'admin' : 'default';
  const label = user.isAdmin ? 'Admin' : 'User';
  return <Badge variant={variant}>{label}</Badge>;
}

// SIMPLIFY: Prop drilling through intermediate components
// Before — consider whether context or composition solves this better.
// This is a judgment call — flag it, don't auto-refactor.
```

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「能用，不用碰」 | 難讀的可運作程式碼壞掉時難修。現在簡化讓每次未來變更省時間。 |
| 「行數少總是更簡單」 | 一行巢狀三元不比五行 if/else 簡單。簡單關乎理解速度，不是行數。 |
| 「我順便簡化這段無關程式碼」 | 無範圍簡化製造雜訊 diff 並在你沒打算改的程式碼冒回歸。保持聚焦。 |
| 「型別讓它自我文件化」 | 型別記錄結構，不是意圖。命名良好的函式比型別簽名更好解釋*為什麼*。 |
| 「這個抽象之後可能有用」 | 不要保留投機抽象。現在沒用就是沒有價值的複雜度。移除，需要時再加。 |
| 「原作者一定有理由」 | 也許。查 git blame——套用切斯特頓柵欄。但累積的複雜度常沒有理由；它只是壓力下迭代的殘渣。 |
| 「加這功能時順便重構」 | 重構和功能工作分開。混合變更更難審查、revert 和在歷史裡理解。 |

## 警訊

- 簡化需要修改測試才能過（你可能改了行為）
- 「簡化」程式碼比原版更長更難跟
- 把東西改名成你的偏好而非專案慣例
- 因為「讓程式碼更乾淨」而移除錯誤處理
- 簡化你不完全懂的程式碼
- 把多個簡化打包成一個大而難審的 commit
- 沒被要求就重構當前任務範圍外的程式碼

## 驗證

完成一輪簡化後：

- [ ] 所有既有測試不修改仍通過
- [ ] 建置成功無新警告
- [ ] Linter/formatter 通過（無風格回歸）
- [ ] 每個簡化是可審查的增量變更
- [ ] Diff 乾淨——沒有混入不相關變更
- [ ] 簡化程式碼遵循專案慣例（對照 CLAUDE.md 或等效物檢查）
- [ ] 沒有移除或削弱錯誤處理
- [ ] 沒有留下死程式碼（未用 import、不可達分支）
- [ ] 隊友或審查 agent 會核准這個變更是淨改善

> 改編自 addyosmani/agent-skills 的 code-simplification skill（MIT License），本身靈感來自 Anthropic 官方 code-simplifier plugin。
