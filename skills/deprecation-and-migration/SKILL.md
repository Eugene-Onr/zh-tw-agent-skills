---
name: deprecation-and-migration
description: "管理棄用和遷移。移除舊系統、API 或功能時使用。把使用者從一個實作遷移到另一個時使用。遷移 production 資料庫 schema 時使用，例如不 downtime 地改名或刪欄位（expand/contract）。決定維護或淘汰既有程式碼時使用。Manages deprecation and migration."
---

# 棄用與遷移

## 概觀

程式碼是負債，不是資產。每一行程式碼都有持續維護成本——要修的 bug、要更新的依賴、要套的安全補丁、要 onboard 的新工程師。棄用是移除不再值得保留的程式碼的紀律，遷移是把使用者安全地從舊帶到新的過程。

大多數工程組織擅長建東西。很少擅長移除它們。這個 skill 補上那個缺口。

## 何時使用

- 用新系統、API 或函式庫取代舊的
- 淘汰不再需要的功能
- 合併重複實作
- 移除沒人擁有但人人依賴的死程式碼
- 規劃新系統生命週期（棄用規劃從設計時開始）
- 決定維護 legacy 系統還是投資遷移

## 核心原則

### 程式碼是負債

每行程式碼都有持續成本：需要測試、文件、安全補丁、依賴更新、和在附近工作者的心智負擔。程式碼的價值是它提供的功能，不是程式碼本身。當同樣功能能用更少程式碼、更少複雜度或更好的抽象提供時——舊程式碼該走。

### Hyrum 定律讓移除變難

使用者夠多時，每個可觀察行為都被依賴——包括 bug、時序怪癖和未文件副作用。這就是棄用需要主動遷移而不只是公告的原因。當使用者依賴替代品不複製的行為時，他們無法「直接換」。

### 棄用規劃從設計時開始

建新東西時問：「三年後我們怎麼移除它？」用乾淨介面、feature flag 和最小表面積設計的系統，比到處洩漏實作細節的系統容易棄用。

## 棄用決策

棄用任何東西之前，回答這些問題：

```
1. 這個系統還提供獨特價值嗎？
   → 有就維護。沒有就繼續。

2. 多少使用者/消費者依賴它？
   → 量化遷移範圍。

3. 有替代品嗎？
   → 沒有先建替代品。沒有替代方案不要棄用。

4. 每個消費者的遷移成本？
   → 能自動化就做。手動且高成本時，和維護成本權衡。

5. 不棄用的持續維護成本？
   → 安全風險、工程師時間、複雜度的機會成本。
```

## 建議性 vs 強制性棄用

| 類型 | 何時用 | 機制 |
|------|--------|------|
| **建議性** | 遷移可選、舊系統穩定 | 警告、文件、提醒。使用者按自己的時間遷移。 |
| **強制性** | 舊系統有安全問題、阻塞進展或維護成本不可持續 | 硬性截止。舊系統 X 日移除。提供遷移工具。 |

**預設建議性。** 只在維護成本或風險證明強制遷移時用強制性。強制棄用需要提供遷移工具、文件和支援——不能只公告截止日。

## 遷移流程

### 步驟 1：建替代品

沒有可運作替代品不要棄用。替代品必須：

- 涵蓋舊系統所有關鍵用例
- 有文件和遷移指南
- 在 production 驗證過（不只是「理論上更好」）

### 步驟 2：公告並文件化

```markdown
## Deprecation Notice: OldService

**Status:** Deprecated as of 2025-03-01
**Replacement:** NewService (see migration guide below)
**Removal date:** Advisory — no hard deadline yet
**Reason:** OldService requires manual scaling and lacks observability.
            NewService handles both automatically.

### Migration Guide
1. Replace `import { client } from 'old-service'` with `import { client } from 'new-service'`
2. Update configuration (see examples below)
3. Run the migration verification script: `<your migration check command>`
```

### 步驟 3：增量遷移

一次遷一個消費者，不是全部。每個消費者：

```
1. 識別與棄用系統的所有接觸點
2. 更新使用替代品
3. 驗證行為匹配（測試、整合檢查）
4. 移除舊系統參照
5. 確認無回歸
```

**Churn Rule：** 如果你擁有被棄用的基礎設施，你有責任遷移你的使用者——或提供不需遷移的向後相容更新。不要公告棄用然後讓使用者自己想辦法。

### 步驟 4：移除舊系統

所有消費者遷完之後：

```
1. 驗證零活躍使用（指標、log、依賴分析）
2. 移除程式碼
3. 移除關聯測試、文件和設定
4. 移除棄用公告
5. 慶祝——移除程式碼是成就
```

## 遷移模式

### Strangler 模式

新舊系統平行跑。流量增量從舊路由到新。舊系統處理 0% 流量時移除它。

```
Phase 1: New system handles 0%, old handles 100%
Phase 2: New system handles 10% (canary)
Phase 3: New system handles 50%
Phase 4: New system handles 100%, old system idle
Phase 5: Remove old system
```

### Adapter 模式

建 adapter 把舊介面的呼叫轉譯到新實作。消費者繼續用舊介面，你遷移後端。

```typescript
// Adapter: old interface, new implementation
class LegacyTaskService implements OldTaskAPI {
  constructor(private newService: NewTaskService) {}

  // Old method signature, delegates to new implementation
  getTask(id: number): OldTask {
    const task = this.newService.findById(String(id));
    return this.toOldFormat(task);
  }

  // Translate the new shape back into what old consumers expect
  private toOldFormat(task: Task): OldTask {
    return { id: Number(task.id), title: task.title, done: task.status === 'done' };
  }
}
```

### Feature Flag 遷移

用 feature flag 一次一個把消費者從舊系統切到新系統：

```typescript
function getTaskService(userId: string): TaskService {
  if (featureFlags.isEnabled('new-task-service', { userId })) {
    return new NewTaskService();
  }
  return new OldTaskService();
}
```

### 資料庫 Schema 遷移（Expand/Contract）

Schema 變更是最危險的遷移，因為資料是你無法靠 revert 部署回滾的唯一東西。失敗模式是把 schema 變更和程式碼變更耦合：在同一個 release 裡改欄位名並開始用新名，rollout 窗口期間——新舊程式碼同時跑——其中一個在查不存在的欄位。解法是**絕不原地改欄位**。用加法階段遷移，讓新舊程式碼在每步都有效。

```
EXPAND ──────────────→ MIGRATE ──────────────→ CONTRACT
add the new column,    backfill existing rows,  once no code reads the
nullable, alongside    dual-write old+new from  old column, drop it in
the old one            the app                  a later, separate deploy
```

**實例——把 `name` 改名 `full_name`：**

1. **Expand。** 加 `full_name` 可空。部署。（舊程式碼忽略它；什麼都不壞。）
2. **雙寫。** App 在每次 insert/update 寫 `name` 和 `full_name`。部署。
3. **回填。** 把 `name → full_name` 複製給既有列，分批，不鎖表。
4. **切讀取。** 把 app 指向 `full_name`，繼續寫兩個。部署並 bake。
5. **Contract。** 停寫 `name`，然後——在*獨立的、較晚的*部署——刪欄位。如果 `name` 是 `NOT NULL`，在 app 停寫它之前先改可空；否則每個 insert 在刪除前都失敗。

步驟 1–4 各自可獨立部署和回滾：如果步驟 4 行為異常，把程式碼回滾，`full_name` 還在被填。步驟 5 不是：app 停寫 `name` 後寫入的列那裡沒有值，刪除會刪掉剩下的。把每階段當薄垂直切片——見 `incremental-implementation` skill。

**規則：**
- **加法在前，破壞性在最後且獨立。** 新增（新可空欄位、新表、新索引）在任何部署都安全；刪除和改名在沒有程式碼參照舊形狀*之後*各自部署。
- **每個遷移有已測試的 down 路徑。** 無法反轉的遷移是無法回滾的部署。merge 前寫並跑 `down`。`down` 還原形狀不是資料：刪除後它重加空欄位，所以備份刪除刪掉的東西並測試還原。
- **回填分批，離開熱路徑。** 對百萬列的一次 `UPDATE` 鎖表；切塊並節流。
- **建大索引不阻塞寫入**（如 Postgres `CREATE INDEX CONCURRENTLY`）。
- **切換高風險時用 feature flag 與程式碼解耦**，同上面的 Feature Flag 遷移模式。

## 殭屍程式碼

殭屍程式碼是沒人擁有但人人依賴的程式碼。它不被主動維護、沒有明確 owner、累積安全漏洞和相容性問題。徵兆：

- 6+ 個月沒有 commit 但有活躍消費者
- 沒有指派維護者或團隊
- 沒人修的失敗測試
- 沒人更新的已知漏洞依賴
- 參照已不存在系統的文件

**回應：** 要嘛指派 owner 並好好維護，要嘛用具體遷移計畫棄用。殭屍程式碼不能留在 limbo——它要嘛得到投資要嘛被移除。

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「還能用，幹嘛移除」 | 沒人維護的可運作程式碼累積安全債和複雜度。維護成本靜默成長。 |
| 「之後可能有人需要」 | 需要的話可以重建。為了「以防萬一」留不用的程式碼比重建更貴。 |
| 「遷移太貴」 | 把遷移成本和 2–3 年持續維護成本比。長期來看遷移通常更便宜。 |
| 「新系統完工後再棄用」 | 棄用規劃從設計時開始。新系統完工時你會有新優先事項。現在規劃。 |
| 「使用者會自己遷移」 | 不會。提供工具、文件和誘因——或自己遷移（Churn Rule）。 |
| 「兩個系統可以無限期並存」 | 兩個做同樣事的系統是雙倍維護、測試、文件和 onboard 成本。 |
| 「就改名欄位，一行而已」 | Rollout 期間新舊程式碼一起跑——一個會查不存在的欄位。Expand/contract，絕不原地改名。 |
| 「同一個遷移裡加欄位又刪舊的」 | 那把安全的新增和破壞性的刪除耦合。刪除在沒有程式碼參照舊形狀後各自部署。 |
| 「需要時再寫 rollback」 | 沒有 down 路徑的遷移是無法回滾的部署。merge 前寫並跑 `down`。 |

## 警訊

- 棄用系統沒有可用替代品
- 棄用公告沒有遷移工具或文件
- 多年「軟」棄用沒有進展
- 沒有 owner 但有活躍消費者的殭屍程式碼
- 向棄用系統加新功能（投資替代品）
- 沒量測當前使用就棄用
- 沒驗證零活躍消費者就移除程式碼
- schema 變更和依賴它的程式碼在同一部署出貨
- 欄位原地改名或刪除而非 expand/contract
- merge 了沒有已測試 down 路徑的遷移，或鎖表的回填

## 驗證

棄用完成後：

- [ ] 替代品在 production 驗證且涵蓋所有關鍵用例
- [ ] 遷移指南存在，含具體步驟和範例
- [ ] 所有活躍消費者已遷移（用指標/log 驗證）
- [ ] 舊程式碼、測試、文件和設定完全移除
- [ ] 程式碼庫沒有棄用系統的殘留參照
- [ ] 棄用公告已移除（它們完成使命了）

資料庫 schema 遷移後：

- [ ] 變更以加法階段出貨（expand → backfill → contract），不是單一原地編輯
- [ ] 每個部署步驟新舊程式碼對 schema 都有效
- [ ] 每個遷移有已測試 down 路徑；回填分批節流跑
- [ ] 破壞性步驟（drop/rename）在沒有程式碼參照舊形狀後各自部署

> 改編自 addyosmani/agent-skills 的 deprecation-and-migration skill（MIT License）。
