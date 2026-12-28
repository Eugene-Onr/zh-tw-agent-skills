# Defense-in-Depth 驗證

## 概觀

當你修一個由無效資料造成的 bug 時，在一個地方加驗證感覺夠了。但那個單一檢查能被不同程式碼路徑、重構或 mock 繞過。

**核心原則：** 在資料經過的*每一層*驗證。讓 bug 在結構上不可能。

## 為什麼多層

單一驗證：「我們修了 bug」
多層：「我們讓 bug 不可能發生」

不同層抓不同案例：
- 入口驗證抓大多數 bug
- 業務邏輯抓邊界案例
- 環境防護防上下文特定危險
- 除錯 log 在其他層失敗時幫助定位

## 四層

### 第 1 層：入口驗證
**用途：** 在 API 邊界拒絕明顯無效輸入

```typescript
function createProject(name: string, workingDirectory: string) {
  if (!workingDirectory || workingDirectory.trim() === '') {
    throw new Error('workingDirectory cannot be empty');
  }
  if (!existsSync(workingDirectory)) {
    throw new Error(`workingDirectory does not exist: ${workingDirectory}`);
  }
  if (!statSync(workingDirectory).isDirectory()) {
    throw new Error(`workingDirectory is not a directory: ${workingDirectory}`);
  }
  // ... proceed
}
```

### 第 2 層：業務邏輯驗證
**用途：** 確保資料對這個操作有意義

```typescript
function initializeWorkspace(projectDir: string, sessionId: string) {
  if (!projectDir) {
    throw new Error('projectDir required for workspace initialization');
  }
  // ... proceed
}
```

### 第 3 層：環境防護
**用途：** 在特定上下文防止危險操作

```typescript
import { tmpdir } from 'node:os';
import { resolve, normalize, sep } from 'node:path';

async function gitInit(directory: string) {
  // In tests, refuse git init outside temp directories
  if (process.env.NODE_ENV === 'test') {
    const normalized = normalize(resolve(directory));
    const tmpDir = normalize(resolve(tmpdir()));
    const prefix = tmpDir.endsWith(sep) ? tmpDir : tmpDir + sep;

    if (normalized !== tmpDir && !normalized.startsWith(prefix)) {
      throw new Error(
        `Refusing git init outside temp dir during tests: ${directory}`
      );
    }
  }
  // ... proceed
}
```

### 第 4 層：除錯插樁
**用途：** 抓取取證上下文

```typescript
async function gitInit(directory: string) {
  const stack = new Error().stack;
  logger.debug('About to git init', {
    directory,
    cwd: process.cwd(),
    stack,
  });
  // ... proceed
}
```

## 套用這個模式

找到 bug 時：

1. **追蹤資料流**——壞值從哪裡來？用在哪？
2. **對映所有檢查點**——列出資料經過的每個點
3. **每層加驗證**——入口、業務、環境、除錯
4. **測試每層**——試繞過第 1 層，驗證第 2 層抓到它

## 來自實際 session 的範例

Bug：空 `projectDir` 導致在原始碼目錄跑 `git init`

**資料流：**
1. 測試設定 → 空字串
2. `Project.create(name, '')`
3. `WorkspaceManager.createWorkspace('')`
4. `git init` 在 `process.cwd()` 跑

**加了四層：**
- 第 1 層：`Project.create()` 驗證非空/存在/可寫
- 第 2 層：`WorkspaceManager` 驗證 projectDir 非空
- 第 3 層：`WorktreeManager` 在測試中拒絕 tmpdir 外的 git init
- 第 4 層：git init 前的 stack trace log

**結果：** 1847 個測試全過，bug 無法重現

## 關鍵洞見

四層都必要。測試期間，每層都抓到其他層漏掉的 bug：
- 不同程式碼路徑繞過入口驗證
- Mock 繞過業務邏輯檢查
- 不同平台的邊界案例需要環境防護
- 除錯 log 識別出結構性誤用

**不要停在一個驗證點。** 在每層加檢查。

> 改編自 obra/superpowers 的 defense-in-depth skill（MIT License）。
