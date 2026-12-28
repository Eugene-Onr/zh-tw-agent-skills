# 根因追溯

## 概觀

Bug 常在呼叫堆疊深處顯現（在錯誤目錄 git init、檔案建在錯誤位置、用錯路徑開資料庫）。你的直覺是修錯誤出現的地方，但那是在治療症狀。

**核心原則：** 沿呼叫鏈往回追直到找到原始觸發點，然後在源頭修。

## 何時使用

```
Bug 出現在堆疊深處？
├── 能往回追？
│   ├── 是 → 追到原始觸發點 → 更好：也加 defense-in-depth
│   └── 否（死路）→ 修症狀點
└── 否 → 不適用
```

**何時用：**
- 錯誤在執行深處發生（不是入口點）
- Stack trace 顯示長呼叫鏈
- 不清楚無效資料從哪來
- 需要找是哪個測試/程式碼觸發問題

## 追溯流程

### 1. 觀察症狀
```
Error: git init failed in ~/project/packages/core
```

### 2. 找直接成因
**哪段程式碼直接造成這個？**
```typescript
await execFileAsync('git', ['init'], { cwd: projectDir });
```

### 3. 問：是誰呼叫這個？
```typescript
WorktreeManager.createSessionWorktree(projectDir, sessionId)
  → called by Session.initializeWorkspace()
  → called by Session.create()
  → called by test at Project.create()
```

### 4. 繼續往上追
**傳了什麼值？**
- `projectDir = ''`（空字串！）
- 空字串當 `cwd` 解析成 `process.cwd()`
- 那就是原始碼目錄！

### 5. 找原始觸發點
**空字串從哪來？**
```typescript
const context = setupCoreTest(); // Returns { tempDir: '' }
Project.create('name', context.tempDir); // Accessed before beforeEach!
```

## 加 Stack Trace

無法手動追時，加插樁：

```typescript
// Before the problematic operation
async function gitInit(directory: string) {
  const stack = new Error().stack;
  console.error('DEBUG git init:', {
    directory,
    cwd: process.cwd(),
    nodeEnv: process.env.NODE_ENV,
    stack,
  });

  await execFileAsync('git', ['init'], { cwd: directory });
}
```

**關鍵：** 測試裡用 `console.error()`（不是 logger——可能不顯示）

**跑並抓取：**
```bash
npm test 2>&1 | grep 'DEBUG git init'
```

**分析 stack trace：**
- 找測試檔名
- 找觸發呼叫的行號
- 識別模式（同一測試？同一參數？）

## 找是哪個測試造成污染

如果東西在測試中出現但不知道是哪個測試：

用這個目錄的 `find-polluter.sh` 二分腳本：

```bash
bash ./find-polluter.sh '.git' 'src/**/*.test.ts'
```

逐個跑測試，停在第一個污染者。用法見腳本。

## 真實範例：空 projectDir

**症狀：** `.git` 建在 `packages/core/`（原始碼）

**追溯鏈：**
1. `git init` 在 `process.cwd()` 跑 ← 空的 cwd 參數
2. WorktreeManager 收到空 projectDir
3. Session.create() 傳了空字串
4. 測試在 beforeEach 前取 `context.tempDir`
5. setupCoreTest() 初始回傳 `{ tempDir: '' }`

**根因：** 頂層變數初始化取了空值

**修法：** 把 tempDir 改成在 beforeEach 前取用會 throw 的 getter

**也加了 defense-in-depth：**
- 第 1 層：Project.create() 驗證目錄
- 第 2 層：WorkspaceManager 驗證非空
- 第 3 層：NODE_ENV 防護拒絕 tmpdir 外 git init
- 第 4 層：git init 前 stack trace log

## 關鍵原則

```
找到直接成因 → 能再往上一層追？
├── 能 → 往回追 → 是源頭？
│         ├── 否 → 繼續追
│         └── 是 → 在源頭修 → 每層加驗證 → bug 不可能
└── 不能 → 絕不只修症狀
```

**絕不只修錯誤出現的地方。** 往回追找原始觸發點。

## Stack Trace 技巧

**在測試中：** 用 `console.error()` 不用 logger——logger 可能被壓制
**在操作前：** 在危險操作*前* log，不是在它失敗後
**含上下文：** 目錄、cwd、環境變數、時間戳
**抓 stack：** `new Error().stack` 顯示完整呼叫鏈

## 實際影響

來自除錯 session（2025-10-03）：
- 透過 5 層追溯找到根因
- 在源頭修（getter 驗證）
- 加了 4 層防護
- 1847 個測試通過，零污染

> 改編自 obra/superpowers 的 root-cause-tracing skill（MIT License）。
