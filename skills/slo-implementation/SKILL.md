---
name: slo-implementation
description: "定義並實作 SLI（服務等級指標）與 SLO（服務等級目標），包含錯誤預算和告警。在建立可靠性目標、實作 SRE 實務或衡量服務效能時使用。Define and implement Service Level Indicators (SLIs) and Service Level Objectives (SLOs) with error budgets and alerting."
---

# SLO 實作

定義並實作 SLI、SLO 和錯誤預算的框架，在可靠性與創新速度之間取得平衡。

## 目的

用 SLI、SLO 和錯誤預算實作可衡量的可靠性目標。

## 何時使用

- 定義服務可靠性目標
- 衡量使用者感知的可靠性
- 實作錯誤預算
- 建立基於 SLO 的告警
- 追蹤可靠性目標

## SLI/SLO/SLA 層級

```
SLA（服務等級協議）
  ↓ 與客戶的合約
SLO（服務等級目標）
  ↓ 內部可靠性目標
SLI（服務等級指標）
  ↓ 實際測量值
```

## 定義 SLI

### 常見 SLI 類型

#### 1. 可用性 SLI

```promql
# 成功請求 / 總請求
sum(rate(http_requests_total{status!~"5.."}[28d]))
/
sum(rate(http_requests_total[28d]))
```

#### 2. 延遲 SLI

```promql
# 低於延遲門檻的請求 / 總請求
sum(rate(http_request_duration_seconds_bucket{le="0.5"}[28d]))
/
sum(rate(http_request_duration_seconds_count[28d]))
```

#### 3. 持久性 SLI

```
# 成功寫入 / 總寫入
sum(storage_writes_successful_total)
/
sum(storage_writes_total)
```

## 設定 SLO 目標

### 可用性 SLO 範例

| SLO % | 每月停機 | 每年停機 |
|-------|----------|----------|
| 99% | 7.2 小時 | 3.65 天 |
| 99.9% | 43.2 分鐘 | 8.76 小時 |
| 99.95% | 21.6 分鐘 | 4.38 小時 |
| 99.99% | 4.32 分鐘 | 52.56 分鐘 |

### 選擇適當的 SLO

**考量：**

- 使用者期待
- 商業需求
- 目前效能
- 可靠性的成本
- 競品基準

把「量到的值」「提議的目標」「核准的目標」分開記。目標只有在
文件或 review 同意了那個數字時才算核准；沉默不是核准。否則
記下目前 SLI 值、把任何目標標為「提議中」、把錯誤預算、
burn-rate 告警和呼叫標為「待定」。絕不把範例數字
（99.9% 可用性、99% 請求低於 500ms）或從目前效能推斷出的
數字當成 SLO。實例見上游 `references/acceptance-examples.md`。

## 錯誤預算計算

### 錯誤預算公式

```
錯誤預算 = 1 - SLO 目標
```

**範例：**

- SLO：99.9% 可用性
- 錯誤預算：0.1% = 每月 43.2 分鐘
- 目前錯誤：0.05% = 每月 21.6 分鐘
- 剩餘預算：50%

### 錯誤預算政策

```yaml
error_budget_policy:
  - remaining_budget: 100%
    action: 正常開發速度
  - remaining_budget: 50%
    action: 考慮延後高風險變更
  - remaining_budget: 10%
    action: 凍結非關鍵變更
  - remaining_budget: 0%
    action: 功能凍結，專注可靠性
```

## SLO 實作

### Prometheus Recording Rules

```yaml
# SLI Recording Rules
groups:
  - name: sli_rules
    interval: 30s
    rules:
      # 可用性 SLI
      - record: sli:http_availability:ratio
        expr: |
          sum(rate(http_requests_total{status!~"5.."}[28d]))
          /
          sum(rate(http_requests_total[28d]))

      # 延遲 SLI（請求 < 500ms）
      - record: sli:http_latency:ratio
        expr: |
          sum(rate(http_request_duration_seconds_bucket{le="0.5"}[28d]))
          /
          sum(rate(http_request_duration_seconds_count[28d]))

  - name: slo_rules
    interval: 5m
    rules:
      # SLO 達成度（1 = 達標，0 = 未達標）
      - record: slo:http_availability:compliance
        expr: sli:http_availability:ratio >= bool 0.999

      - record: slo:http_latency:compliance
        expr: sli:http_latency:ratio >= bool 0.99

      # 剩餘錯誤預算（百分比）
      - record: slo:http_availability:error_budget_remaining
        expr: |
          (sli:http_availability:ratio - 0.999) / (1 - 0.999) * 100

      # 各告警視窗的錯誤預算燃燒率
      - record: slo:http_availability:burn_rate_5m
        expr: |
          (1 - (
            (sum(rate(http_requests_total{status!~"5.."}[5m])) or vector(0))
            /
            sum(rate(http_requests_total[5m]))
          )) / (1 - 0.999)

      - record: slo:http_availability:burn_rate_30m
        expr: |
          (1 - (
            (sum(rate(http_requests_total{status!~"5.."}[30m])) or vector(0))
            /
            sum(rate(http_requests_total[30m]))
          )) / (1 - 0.999)

      - record: slo:http_availability:burn_rate_1h
        expr: |
          (1 - (
            (sum(rate(http_requests_total{status!~"5.."}[1h])) or vector(0))
            /
            sum(rate(http_requests_total[1h]))
          )) / (1 - 0.999)

      - record: slo:http_availability:burn_rate_6h
        expr: |
          (1 - (
            (sum(rate(http_requests_total{status!~"5.."}[6h])) or vector(0))
            /
            sum(rate(http_requests_total[6h]))
          )) / (1 - 0.999)
```

### SLO 告警規則

```yaml
groups:
  - name: slo_alerts
    interval: 1m
    rules:
      # 快速燃燒：14.4x 速率，1 小時視窗
      # 1 小時消耗 2% 錯誤預算
      - alert: SLOErrorBudgetBurnFast
        expr: |
          slo:http_availability:burn_rate_1h > 14.4
          and
          slo:http_availability:burn_rate_5m > 14.4
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "偵測到快速錯誤預算燃燒"
          description: "錯誤預算以 {{ $value }}x 速率燃燒"

      # 緩慢燃燒：6x 速率，6 小時視窗
      # 6 小時消耗 5% 錯誤預算
      - alert: SLOErrorBudgetBurnSlow
        expr: |
          slo:http_availability:burn_rate_6h > 6
          and
          slo:http_availability:burn_rate_30m > 6
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "偵測到緩慢錯誤預算燃燒"
          description: "錯誤預算以 {{ $value }}x 速率燃燒"

      # 錯誤預算耗盡
      - alert: SLOErrorBudgetExhausted
        expr: slo:http_availability:error_budget_remaining < 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "SLO 錯誤預算耗盡"
          description: "剩餘錯誤預算：{{ $value }}%"
```

## SLO 儀表板

**Grafana 儀表板結構：**

```
┌────────────────────────────────────┐
│ SLO 達成度（目前）                    │
│ ✓ 99.95%（目標：99.9%）              │
├────────────────────────────────────┤
│ 剩餘錯誤預算：65%                     │
│ ████████░░ 65%                       │
├────────────────────────────────────┤
│ SLI 趨勢（28 天）                    │
│ [Time series 圖]                     │
├────────────────────────────────────┤
│ 燃燒率分析                           │
│ [各時間視窗的燃燒率]                   │
└────────────────────────────────────┘
```

**範例查詢：**

```promql
# 目前 SLO 達成度
sli:http_availability:ratio * 100

# 剩餘錯誤預算
slo:http_availability:error_budget_remaining

# 以目前燃燒率算，錯誤預算還能撐幾天
(slo:http_availability:error_budget_remaining / 100)
*
28
/
(1 - sli:http_availability:ratio) * (1 - 0.999)
```

## 更多模式與模板

更詳細的模板和實例在上游 `references/details.md`
（wshobson/agents `plugins/observability-monitoring/skills/slo-implementation/`），
含 SLO 定義範例、burn-rate 視窗選擇依據等。

> 改編自 wshobson/agents 的 slo-implementation skill（MIT License）。
