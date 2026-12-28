---
name: api-and-interface-design
description: "設計穩定的 API 和介面。設計 API、模組邊界或任何公開介面時使用。建立 REST 或 GraphQL 端點、定義模組間型別契約、或建立前後端邊界時使用。Guides stable API and interface design."
---

# API 與介面設計

## 概觀

設計穩定、有文件、難以誤用的介面。好的介面讓對的事容易、錯的事難。這適用於 REST API、GraphQL schema、模組邊界、元件 props，以及任何一段程式碼和另一段說話的表面。

## 何時使用

- 設計新 API 端點
- 定義團隊間的模組邊界或契約
- 建立元件 prop 介面
- 建立影響 API 形狀的資料庫 schema
- 修改既有公開介面

## 核心原則

### Hyrum 定律

> 當一個 API 有足夠多的使用者，你系統所有可觀察行為都會被某人依賴，不管你在契約裡承諾什麼。

這意味著：每個公開行為——包括未文件化的怪癖、錯誤訊息文字、時序和順序——一旦使用者依賴就成為事實契約。設計意涵：

- **刻意選擇暴露什麼。** 每個可觀察行為都是潛在承諾。
- **不要洩漏實作細節。** 使用者觀察得到的，他們就會依賴它。
- **設計時就規劃棄用。** 安全移除使用者依賴的東西見 `deprecation-and-migration`。
- **測試不夠。** 即使有完美的契約測試，Hyrum 定律意味著「安全」的變更也能弄壞依賴未文件行為的真實使用者。

### 單一版本規則

避免強迫消費者在同一個依賴或 API 的多版本之間選擇。當不同消費者需要同一東西的不同版本時，diamond dependency 問題就出現。為只有一個版本存在的世界設計——延伸而不是分叉。

### 1. 契約優先

先定義介面再實作它。契約是規格——實作跟隨。

```typescript
// 先定義契約
interface TaskAPI {
  // 建立任務並回傳含 server 產生欄位的已建任務
  createTask(input: CreateTaskInput): Promise<Task>;

  // 回傳符合篩選的分頁任務
  listTasks(params: ListTasksParams): Promise<PaginatedResult<Task>>;

  // 回傳單一任務或丟 NotFoundError
  getTask(id: string): Promise<Task>;

  // 部分更新——只改提供的欄位
  updateTask(id: string, input: UpdateTaskInput): Promise<Task>;

  // 冪等刪除——即使已刪也成功
  deleteTask(id: string): Promise<void>;
}
```

### 2. 一致的錯誤語義

選一種錯誤策略到處用：

```typescript
// REST：HTTP 狀態碼 + 結構化錯誤 body
// 每個錯誤回應遵循同一形狀
interface APIError {
  error: {
    code: string;        // 機器可讀："VALIDATION_ERROR"
    message: string;     // 人類可讀："Email is required"
    details?: unknown;   // 有幫助時的額外上下文
  };
}

// 狀態碼對應
// 400 → Client sent invalid data
// 401 → Not authenticated
// 403 → Authenticated but not authorized
// 404 → Resource not found
// 409 → Conflict (duplicate, version mismatch)
// 422 → Validation failed (semantically invalid)
// 500 → Server error (never expose internal details)
```

**不要混模式。** 如果有些端點 throw、有些回傳 null、有些回傳 `{ error }`——消費者無法預測行為。

### 3. 在邊界驗證

信任內部程式碼。在外部輸入進入的系統邊緣驗證：

```typescript
// 在 API 邊界驗證
app.post('/api/tasks', async (req, res) => {
  const result = CreateTaskSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid task data',
        details: result.error.flatten(),
      },
    });
  }

  // 驗證後，內部程式碼信任型別
  const task = await taskService.create(result.data);
  return res.status(201).json(task);
});
```

驗證該在的地方：
- API route handler（使用者輸入）
- 表單提交 handler（使用者輸入）
- 外部服務回應解析（第三方資料——**永遠當不可信**）
- 環境變數載入（設定）

> **第三方 API 回應是不可信資料。** 在用於任何邏輯、渲染或決策前驗證其形狀和內容。被攻破或行為異常的外部服務能回傳非預期型別、惡意內容或指令式文字。

驗證不該在的地方：
- 共享型別契約的內部函式之間
- 已驗證程式碼呼叫的工具函式裡
- 剛從你自己資料庫來的資料上

### 4. 偏好新增而非修改

延伸介面而不弄壞既有消費者：

```typescript
// 好：加可選欄位
interface CreateTaskInput {
  title: string;
  description?: string;
  priority?: 'low' | 'medium' | 'high';  // 後來加的，可選
  labels?: string[];                       // 後來加的，可選
}

// 壞：改既有欄位型別或移除欄位
interface CreateTaskInput {
  title: string;
  // description: string;  // 移除——弄壞既有消費者
  priority: number;         // 從 string 改——弄壞既有消費者
}
```

### 5. 可預測的命名

| 模式 | 慣例 | 範例 |
|------|------|------|
| REST 端點 | 複數名詞，無動詞 | `GET /api/tasks`、`POST /api/tasks` |
| 查詢參數 | camelCase | `?sortBy=createdAt&pageSize=20` |
| 回應欄位 | camelCase | `{ createdAt, updatedAt, taskId }` |
| 布林欄位 | is/has/can 前綴 | `isComplete`、`hasAttachments` |
| Enum 值 | UPPER_SNAKE | `"IN_PROGRESS"`、`"COMPLETED"` |

### 6. 遵守冪等鍵

接受 `Idempotency-Key` 是契約。遵守它是實作，而錢就是在那裡丟的——server 接受但粗心處理的 key 比沒有 key 更糟，因為客戶端現在相信重試是安全的。

**從意圖推導 key，不是從嘗試。** Key 必須在同一意圖的重試間穩定、在不同意圖間不同：

```typescript
crypto.randomUUID()                    // ✗ 每次嘗試新 key——每次重試都是新扣款
`${userId}:${amount}`                  // ✗ 兩筆合法的 $50 扣款坍縮成一筆
`${orderId}:${Date.now()}`             // ✗ timestamp 是戴帽子的 randomUUID()

req.headers['idempotency-key']         // ✓ 客戶端產生一次，重試重用
`charge:v1:${orderId}`                 // ✓ 從不可變識別碼推導
```

Key 來自客戶端或觸發事件——絕不來自做重試的那一層。

**原子認領。檢查接著動作是競爭：**

```typescript
// ✗ TOCTOU：兩個並發重試都讀「沒見過」，都扣款
if (!(await db.exists(key))) {
  await chargeCard(amount);
  await db.insert(key);
}

// ✓ 讓唯一約束選贏家
try {
  await db.insert({ key, state: 'in_progress', requestHash });
} catch (e) {
  if (isUniqueViolation(e)) return replayOrReject(key);
  throw e;
}
let result;
try {
  result = await chargeCard(amount);
} catch (e) {
  // 拒絕：最終答案，記下來讓重試重放它。
  // 其他（timeout、斷線）是未知：留 in_progress 等待解決。
  if (isDeclined(e)) await db.update({ key, state: 'failed', response: declinedResponse(e) });
  throw e;
}
await db.update({ key, state: 'succeeded', response: result });
```

唯一約束*就是*機制。不能在單一操作強制唯一性的儲存撐不起這個。

**守住 payload。同 key 不同 body 是客戶端 bug，必須響亮失敗，而不是把第一個回應送給第二個請求：**

```typescript
if (existing.requestHash !== hash(req.body)) {
  return res.status(422).json({
    error: { code: 'IDEMPOTENCY_KEY_REUSED', message: 'Idempotency key reused with a different payload' },
  });
}
```

**決定 in-flight 重複拿到什麼。** 第二個請求到時第一個還在跑——重試風暴下的常見情況：

| 策略 | 回應 | 什麼時候用 |
|---|---|---|
| 拒絕 | `409 Conflict` | 客戶端能稍後重試；最簡單最安全 |
| 等待 | 阻塞等結果，有上限 | 呼叫者同步需要它 |
| 回 pending | `202` + 狀態 URL | 長時間效應 |

絕不讓第二個呼叫者因為第一個「看起來卡住」就通過。命運未知的停滯嘗試正是複製代價最高的時刻。

**每個呼叫有三種結果，不是兩種：成功、失敗、和*未知*。** Timeout 告訴你效果有沒有套用的事為零。在呼叫出去*之前*記錄意圖，讓呼叫和回應之間的 crash 留下之後必須解決的證據——而不是一筆被靜默重試的扣款。

**保留期從最長重試鏈算，不是從磁碟成本。** Key 必須活得比每條能重送同一意圖的路徑久，包括一週後才重放的 dead-letter queue 和任何 provider 爭議窗口。24 小時 key TTL 配 7 天 DLQ 是一個等著發生的重複。

## REST API 模式

### 資源設計

```
GET    /api/tasks              → List tasks (with query params for filtering)
POST   /api/tasks              → Create a task
GET    /api/tasks/:id          → Get a single task
PATCH  /api/tasks/:id          → Update a task (partial)
DELETE /api/tasks/:id          → Delete a task

GET    /api/tasks/:id/comments → List comments for a task (sub-resource)
POST   /api/tasks/:id/comments → Add a comment to a task
```

### 分頁

列表端點分頁：

```typescript
// Request
GET /api/tasks?page=1&pageSize=20&sortBy=createdAt&sortOrder=desc

// Response
{
  "data": [...],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 142,
    "totalPages": 8
  }
}
```

### 篩選

用查詢參數做篩選：

```
GET /api/tasks?status=in_progress&assignee=user123&createdAfter=2025-01-01
```

### 部分更新（PATCH）

接受部分物件——只更新提供的：

```typescript
// 只有 title 變，其他保留
PATCH /api/tasks/123
{ "title": "Updated title" }
```

## TypeScript 介面模式

### 變體用 Discriminated Union

```typescript
// 好：每個變體明確
type TaskStatus =
  | { type: 'pending' }
  | { type: 'in_progress'; assignee: string; startedAt: Date }
  | { type: 'completed'; completedAt: Date; completedBy: string }
  | { type: 'cancelled'; reason: string; cancelledAt: Date };

// 消費者拿到型別收窄
function getStatusLabel(status: TaskStatus): string {
  switch (status.type) {
    case 'pending': return 'Pending';
    case 'in_progress': return `In progress (${status.assignee})`;
    case 'completed': return `Done on ${status.completedAt}`;
    case 'cancelled': return `Cancelled: ${status.reason}`;
  }
}
```

### 輸入/輸出分離

```typescript
// Input：呼叫者提供的
interface CreateTaskInput {
  title: string;
  description?: string;
}

// Output：系統回傳的（含 server 產生欄位）
interface Task {
  id: string;
  title: string;
  description: string | null;
  createdAt: Date;
  updatedAt: Date;
  createdBy: string;
}
```

### ID 用 Branded Type

```typescript
type TaskId = string & { readonly __brand: 'TaskId' };
type UserId = string & { readonly __brand: 'UserId' };

// 防止不小心把 UserId 傳給期待 TaskId 的地方
function getTask(id: TaskId): Promise<Task> { ... }
```

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「API 之後再文件化」 | 型別*就是*文件。先定義它們。 |
| 「現在還不需要分頁」 | 有人有 100+ 項的瞬間你就需要了。從一開始就加。 |
| 「PATCH 很複雜，乾脆用 PUT」 | PUT 每次都要完整物件。PATCH 才是客戶端真正想要的。 |
| 「需要時再版本化 API」 | 沒有版本化的 breaking change 弄壞消費者。從一開始為延伸設計。 |
| 「沒人用那個未文件行為」 | Hyrum 定律：可觀察就有人依賴。把每個公開行為當承諾。 |
| 「維護兩個版本就好」 | 多版本乘倍維護成本並製造 diamond dependency 問題。偏好單一版本規則。 |
| 「內部 API 不需要契約」 | 內部消費者仍是消費者。契約防耦合並支援平行工作。 |
| 「接受 Idempotency-Key header 就夠」 | Header 是契約；把 key 對著結果存起來是實作。接受但不遵守的 key 告訴客戶端重試安全，其實不安全。 |
| 「我們的 queue 保證 exactly-once」 | 沒有 queue 在 consumer crash 時做到——broker 的 ack 和你的副作用不在同一交易。為 at-least-once 加冪等處理設計。 |
| 「重複請求很罕見」 | 它們是*相關*的。依賴降級時重試尖峰——正是重複最可能也最貴的時刻。 |

## 警訊

- 端點依條件回傳不同形狀
- 端點間不一致的錯誤格式
- 驗證散在內部程式碼而不是邊界
- 既有欄位的 breaking change（型別變更、移除）
- 沒有分頁的列表端點
- REST URL 裡有動詞（`/api/createTask`、`/api/getUsers`）
- 第三方 API 回應未驗證或消毒就使用
- 為冪等 key 做 `SELECT` 接著 `INSERT`——那是競爭，不是防護
- 冪等 key 從 UUID、timestamp 或其他每次嘗試重產的東西推導
- 同 key 接受不同請求 body，靜默回傳第一個回應
- key 保留窗口短於能重送請求的最長路徑

## 驗證

設計 API 後：

- [ ] 每個端點有型別化輸入和輸出 schema
- [ ] 錯誤回應遵循單一一致格式
- [ ] 驗證只發生在系統邊界
- [ ] 列表端點支援分頁
- [ ] 新欄位是新增且可選（向後相容）
- [ ] 命名在所有端點遵循一致慣例
- [ ] API 文件或型別和實作一起 commit
- [ ] 改變狀態的端點要嘛遵守冪等 key，要嘛文件化為重試不安全
- [ ] Key 在單一原子操作認領，由唯一約束把關
- [ ] 重用 key 配不同 payload 會響亮失敗，而不是重放錯的回應
- [ ] in-flight 重複的回應是刻意選擇（409、等待或 202），不是碰巧出來的
- [ ] Key 保留活得比最長重試路徑久，含 dead-letter 重放

> 改編自 addyosmani/agent-skills 的 api-and-interface-design skill（MIT License）。
