---
name: observability-and-instrumentation
description: "在程式碼中加入觀測性，讓正式環境行為可見且可診斷。在加入 logging、metrics、tracing 或告警時使用。在發佈任何跑在正式環境的功能、且需要證據證明它正常運作時使用。當正式環境問題被回報但現有資料無法判斷發生什麼事時使用。Instruments code so production behavior is visible and diagnosable."
---

# 可觀測性與插樁

## 概觀

你無法觀測的程式碼就是你無法營運的程式碼。可觀測性是在不進入系統內部的情況下，靠程式碼發出的遙測資料回答「系統在做什麼、為什麼」。插樁不是發佈後才補的東西——它和測試一樣，跟功能一起寫。如果功能上線時沒有遙測，第一個使用者回報的 bug 就會變成考古，而不是一個查詢。

## 何時使用

- 建立任何會跑在正式環境的功能
- 新增服務、端點、背景工作或外部整合
- 正式環境事件花太久才診斷出來（「我們說不出發生什麼事」）
- 設定或檢視告警規則
- 審查加了 I/O、重試、佇列或跨服務呼叫的 PR

**不適用於：**

- 診斷正在發生的失敗——用 `debugging-and-error-recovery` skill（可觀測性是讓那個 skill 下次變快的東西）
- 對已量測的慢做 profiling 和最佳化——用 `performance-optimization` skill
- 發佈日監控清單和回滾觸發——見 `shipping-and-launch` skill；本 skill 涵蓋餵給它們的插樁

## 流程

### 1. 插樁之前先定義「正常」

沒有問題的遙測是雜訊。在加任何插樁之前，先寫下值班工程師會對這個功能問的 2–4 個問題：

```
功能：checkout 付款重試
值班會問的問題：
1. 付款第一次嘗試成功 vs 重試後成功的比例是多少？
2. 付款永久失敗時，為什麼？（供應商錯誤？timeout？驗證？）
3. 付款供應商比平常慢嗎？
→ 下面每個訊號都必須幫助回答其中一個。
```

說不出問題的話，你還沒準備好插樁——你會什麼都記，然後什麼都學不到。

### 2. 為每個問題選對的訊號

| 訊號 | 回答 | 成本輪廓 | 範例 |
|------|------|----------|------|
| **結構化 log** | 「這個特定案例發生了什麼？」 | 按事件；隨流量成長 | 帶供應商錯誤碼的 `payment_failed` |
| **Metric** | 「聚合起來多常發生/多快？」 | 每序列固定；查詢便宜 | 供應商呼叫的 p99 延遲 |
| **Trace** | 「跨服務的時間花在哪？」 | 按請求；通常取樣 | 一個慢的 checkout，按 hop 拆解 |

經驗法則：metric 告訴你**有**東西壞了，trace 告訴你**在哪裡**，log 告訴你**為什麼**。

### 3. 結構化日誌

記事件，不記散文。每行 log 都是帶穩定事件名和機器可讀欄位的 JSON 物件：

```typescript
// 壞：字串插值——無法查詢、不一致
logger.info(`Payment ${id} failed for user ${userId} after ${n} retries`);

// 好：穩定事件名 + 結構化欄位
logger.warn({
  event: 'payment_failed',
  paymentId: id,
  provider: 'stripe',
  errorCode: err.code,
  attempt: n,
}, 'payment failed');
```

**Log 層級——一致使用：**

| 層級 | 意義 | 值班動作 |
|------|------|----------|
| `error` | 不變式被破壞；可能有人需要行動 | 調查 |
| `warn` | 降級但已處理（重試成功、用了 fallback） | 觀察趨勢 |
| `info` | 重要商業事件（下單、工作完成） | 無 |
| `debug` | 診斷細節 | 正式環境預設關閉 |

**關聯 ID 是必須的。** 在系統邊界產生（或接受）request ID，附加到每行 log、span 和出站呼叫。沒有它，你無法從交錯的 log 重建單一請求：

```typescript
// Express：每個請求一個 child logger，ID 向下游傳播
app.use((req, res, next) => {
  req.id = req.headers['x-request-id'] ?? crypto.randomUUID();
  req.log = logger.child({ requestId: req.id });
  res.setHeader('x-request-id', req.id);
  next();
});
```

**多個入口寫進同一個 log 時，要指名入口。** 關聯 ID 識別一次執行；它不說是哪段程式碼啟動的。同一個 job 被排程器、replay 端點和手動 CLI 觸發時，會在同一個 sink 產生無法區分的行，於是歸屬只能靠排除法——交叉對照排程器歷史、process table、部署 log——而那個論證只在外部紀錄還存在時才成立。在 run 開始的地方、跟關聯 ID 旁邊蓋入口戳，兩者用同樣方式傳播：

```typescript
// 每個入口共用一個 helper：run 自己的 logger 帶兩個欄位。
// 用 `entryPoint` 不用 `source`——ECS 保留 `source.*` 給網路欄位。
export const runLog = (entryPoint: 'scheduler' | 'replay_endpoint' | 'cli', runId: string) =>
  logger.child({ entryPoint, requestId: runId });

// 排程器 tick        -> runLog('scheduler', crypto.randomUUID())
// POST /jobs/:id/replay -> runLog('replay_endpoint', req.id)
// CLI 呼叫            -> runLog('cli', process.env.RUN_ID ?? crypto.randomUUID())
```

這兩個欄位必須跨越和關聯 ID 相同的邊界——佇列 metadata、HTTP header——否則 worker 會重新推導入口並猜測。一個只是碰巧跟入口相關的欄位是提示，不是歸屬：任何能呼叫這個 job 的東西都能複製它。

**絕不記密鑰、token、密碼或完整 PII。** 這是 `security-and-hardening` skill 的硬性規則——遙測管線是經典的資料外洩路徑。用 allowlist 欄位；不要記整個 request body。

### 4. 指標（Metrics）

對 request-driven 服務，在每個端點和每個外部依賴上插樁 **RED**：**R**ate（請求/秒）、**E**rrors（失敗率）、**D**uration（延遲直方圖，不是平均）。對資源（佇列、連線池、主機）用 **USE**：**U**tilization、**S**aturation、**E**rrors。

和 tracing 一樣，vendor-neutral 路徑是 OpenTelemetry metrics API（同一個 SDK 和 context）。下面範例用 Prometheus 的 `prom-client`——一個常見後端選擇，不是唯一；RED/USE 和 cardinality 規則都一樣。

```typescript
import { Histogram } from 'prom-client';

const httpDuration = new Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration',
  labelNames: ['method', 'route', 'status_class'],  // '2xx'，不是 '200'
  buckets: [0.05, 0.1, 0.25, 0.5, 1, 2.5, 5],
});
```

**Cardinality 是失效模式。** 每個唯一 label 組合都是一條獨立時間序列。Label 必須來自小而固定的集合（route template、status class、provider 名稱）。絕不用使用者 ID、原始 URL、錯誤訊息或其他無界值當 label——那屬於 log 和 trace。

```
可以當 label：    route="/api/tasks/:id"   status_class="5xx"   provider="stripe"
絕不當 label：    user_id、email、request_id、完整 URL、錯誤訊息文字
```

追蹤百分位數，絕不追蹤平均：平均值會藏住那 1% 體驗很糟的使用者。用直方圖讀 p50/p95/p99。

### 5. 分散式追蹤

用 OpenTelemetry——它是 vendor-neutral 標準，自動插樁涵蓋 HTTP、gRPC 和常見 DB client，幾乎零程式碼：

```typescript
// tracing.ts——必須在其他東西之前 import
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';

const sdk = new NodeSDK({
  serviceName: 'checkout-service',
  instrumentations: [getNodeAutoInstrumentations()],
});
sdk.start();
```

手動 span 只加在有意義的內部工作單元上（例如 `applyDiscounts`、`chargeProvider`），附上值班會用來過濾的屬性。跨每個 async 邊界傳播 context——HTTP header、佇列訊息 metadata——否則 trace 會在缺口斷掉。預設用低比率 head-based 取樣；如果後端支援 tail sampling，保留 100% 的錯誤。

### 6. 告警

對**使用者感受到的症狀**告警，不對成因告警：

```
症狀（值得呼叫）：              成因（儀表板，不呼叫）：
錯誤率 > 1% 持續 5 分鐘         CPU 85%
p99 延遲 > 2 秒                 一個 pod 重啟了
佇列年齡 > 10 分鐘              磁碟 70%
```

基於成因的告警在沒事時響、在你沒預測到的失敗時漏掉。基於症狀的告警在使用者受傷時精準響，不管成因是什麼。

你建立的每個告警的規則：

1. **必須可行動。** 如果回應是「忽略它，會自己好」，刪掉這個告警。
2. **連結到 runbook**——哪怕只有三行：它是什麼意思、第一個要跑的查詢、升級路徑。
3. **門檻和持續時間**要由 SLO 或歷史資料證明，不是猜的。
4. 只用兩個嚴重度：**page**（對客戶可見，現在行動）和 **ticket**（降級，本週處理）。第三層會變成訓練大家忽略一切的雜訊。

#### 撰寫 Runbook

上面規則 2 要求每個告警連結到 runbook。Runbook 的工作是不需要讀者思考就回答三個問題：發生什麼事、先查什麼、如果那樣沒用找誰。存在 `docs/runbooks/`，以告警命名。

**最小可用 runbook（三行）：**

```markdown
# Runbook：/api/tasks 高錯誤率
**意思：** DB 連線池可能耗盡，或剛部署了有問題的版本。
**先查：** `SELECT count(*) FROM pg_stat_activity WHERE backend_type = 'client backend';`
  —— 如果數量 > pool 上限，看步驟 2。（換成你資料庫的等價查詢。）
**升級給：** #db-oncall 或工程值班輪值。
```

**什麼時候超過三行：** 只有當第一個檢查不足以決定時才加步驟。一份涵蓋三個最常見成因的五步 runbook，好過一份涵蓋所有邊界情況、被略讀的二十步文件。

**保持 runbook 新鮮。** 每次用到它的事件結案時，把更新 runbook 列為結案的一部分——過時的 runbook 建立虛假信心。如果某步驟錯了或缺了，修好它再把事件標為已解決。

### 7. 驗證遙測本身

插樁是程式碼；它會錯。宣告完成之前，觸發那些路徑並看實際輸出：

- 在 staging 強制一個錯誤 → 用 `requestId` 在 log 裡找到它，確認欄位是結構化的（不是 `[object Object]`）
- 送測試流量 → 確認 metric 序列出現，label 和數值正常
- 在追蹤 UI 跟一個請求跨服務走 → 沒有斷掉的 span
- 每個新告警實際觸發一次（暫時調低門檻）→ 確認它到達正確頻道、runbook 連結能用

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「能動之後再加 log」 | 「之後」變成「第一個事件之後」，那是發現自己瞎掉時最貴的時刻。邊做邊插樁。 |
| 「更多 log = 更多可觀測性」 | 非結構化雜訊讓事件更慢，不是更快。三個可查詢的事件勝過三百行散文。 |
| 「console.log 暫時夠用」 | 非結構化輸出無法過濾、關聯或告警。結構化 logger 只多花五分鐘一次。 |
| 「出事時再看儀表板」 | 沒有定義問題建的儀表板什麼都顯示，除了答案。從值班問題開始。 |
| 「重要的都告警，之後再調」 | 吵的 pager 訓練人們忽略它。調整永遠不會發生；漏掉的真實呼叫會。 |
| 「用使用者 ID 當 metric label 比較好除錯」 | 它也會讓你的 metric 後端垮掉。高 cardinality 查詢屬於 log 和 trace。 |
| 「我們只有兩個服務，tracing 太殺雞用牛刀」 | 兩個服務已經意味著 log 答不了的跨服務延遲問題。自動插樁讓成本微不足道。 |

## 警訊

- 功能 PR 加了重試、佇列或外部呼叫，但零新遙測
- log 行用字串插值而不是結構化欄位
- 沒有關聯/request ID——每行 log 都是孤兒
- 一個 log stream 被排程器、webhook 和手動執行同時寫入，沒有欄位指名是哪個產生的
- metric 用使用者 ID、原始 URL 或錯誤訊息文字當 label（cardinality 炸彈）
- 延遲用平均追蹤、沒有百分位數
- 每天響、被 acknowledge 但沒行動的告警
- 對成因（CPU、記憶體）呼叫人，而對客戶可見的錯誤率沒監控
- 密鑰、token 或完整 request body 出現在 log 裡
- 「在我電腦上能動」是正式功能健康的唯一證據

## 驗證

插樁一個功能之後，確認：

- [ ] 這個功能的值班問題寫下來了，每個訊號對應一個
- [ ] 所有 log 輸出是結構化的（JSON），穩定事件名，每行都有關聯 ID
- [ ] 每個被多個入口寫入的 log sink 都帶入口欄位，在 run 開始處設定並跟關聯 ID 一起傳播，而不是在下游推斷
- [ ] 任何 log 行都沒有密鑰、token 或未遮蔽的 PII（抽查實際輸出）
- [ ] 每個新端點和每個外部依賴都有 RED metric，label 集合有界
- [ ] 延遲是直方圖；p95/p99 可查詢
- [ ] 單一請求能在追蹤 UI 端到端跟完，中間沒有斷掉的 span
- [ ] 每個新告警都是基於症狀、有 runbook 連結、實際觸發過一次
- [ ] 在 staging 製造的失敗只靠遙測就定位到了，不用讀原始碼

速查版清單（含發佈前插樁閘門）見上游
`references/shared/observability-checklist.md`。

> 改編自 addyosmani/agent-skills 的 observability-and-instrumentation skill（MIT License）。
