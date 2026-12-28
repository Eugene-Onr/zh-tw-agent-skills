---
name: grafana-dashboards
description: "建立和管理正式環境 Grafana 儀表板，即時視覺化系統和應用程式指標。在建立監控儀表板、視覺化指標、或建立營運可觀測性介面時使用。Create and manage production Grafana dashboards for real-time visualization of system and application metrics."
---

# Grafana 儀表板

建立和管理正式環境等級的 Grafana 儀表板，提供全面的系統可觀測性。

## 目的

設計有效的 Grafana 儀表板，監控應用程式、基礎設施和商業指標。

## 何時使用

- 視覺化 Prometheus 指標
- 建立自訂儀表板
- 實作 SLO 儀表板
- 監控基礎設施
- 追蹤商業 KPI

## 儀表板設計原則

### 1. 資訊階層

```
┌─────────────────────────────────────┐
│  關鍵指標（大數字）                   │
├─────────────────────────────────────┤
│  主要趨勢（時間序列）                 │
├─────────────────────────────────────┤
│  詳細指標（表格/熱力圖）              │
└─────────────────────────────────────┘
```

### 2. RED 方法（服務）

- **Rate**——每秒請求數
- **Errors**——錯誤率
- **Duration**——延遲/回應時間

### 3. USE 方法（資源）

- **Utilization**——資源忙碌時間百分比
- **Saturation**——佇列長度/等待時間
- **Errors**——錯誤數

## 儀表板結構

### API 監控儀表板

```json
{
  "dashboard": {
    "title": "API Monitoring",
    "tags": ["api", "production"],
    "timezone": "browser",
    "refresh": "30s",
    "panels": [
      {
        "title": "Request Rate",
        "type": "timeseries",
        "targets": [
          {
            "expr": "sum(rate(http_requests_total[5m])) by (service)",
            "legendFormat": "{{service}}"
          }
        ],
        "gridPos": { "x": 0, "y": 0, "w": 12, "h": 8 }
      },
      {
        "title": "Error Rate %",
        "type": "timeseries",
        "targets": [
          {
            "expr": "(sum(rate(http_requests_total{status=~\"5..\"}[5m])) / sum(rate(http_requests_total[5m]))) * 100",
            "legendFormat": "Error Rate"
          }
        ],
        "fieldConfig": { "defaults": { "unit": "percent" } },
        "gridPos": { "x": 12, "y": 0, "w": 12, "h": 8 }
      },
      {
        "title": "P95 Latency",
        "type": "timeseries",
        "fieldConfig": { "defaults": { "unit": "s" } },
        "targets": [
          {
            "expr": "histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))",
            "legendFormat": "{{service}}"
          }
        ],
        "gridPos": { "x": 0, "y": 8, "w": 24, "h": 8 }
      }
    ]
  }
}
```

## Panel 類型

### 1. Stat Panel（單一數值）

```json
{
  "type": "stat",
  "title": "Total Requests",
  "targets": [
    {
      "expr": "sum(http_requests_total)"
    }
  ],
  "options": {
    "reduceOptions": {
      "values": false,
      "calcs": ["lastNotNull"]
    },
    "orientation": "auto",
    "textMode": "auto",
    "colorMode": "value"
  },
  "fieldConfig": {
    "defaults": {
      "thresholds": {
        "mode": "absolute",
        "steps": [
          { "value": 0, "color": "green" },
          { "value": 80, "color": "yellow" },
          { "value": 90, "color": "red" }
        ]
      }
    }
  }
}
```

### 2. 時間序列圖

```json
{
  "type": "timeseries",
  "title": "CPU Usage",
  "targets": [
    {
      "expr": "100 - (avg by (instance) (rate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)"
    }
  ],
  "fieldConfig": {
    "defaults": { "unit": "percent", "min": 0, "max": 100 }
  }
}
```

### 3. 表格 Panel

```json
{
  "type": "table",
  "title": "Service Status",
  "targets": [
    {
      "expr": "up",
      "format": "table",
      "instant": true
    }
  ],
  "transformations": [
    {
      "id": "organize",
      "options": {
        "excludeByName": { "Time": true },
        "indexByName": {},
        "renameByName": {
          "instance": "Instance",
          "job": "Service",
          "Value": "Status"
        }
      }
    }
  ]
}
```

### 4. 熱力圖

```json
{
  "type": "heatmap",
  "title": "Latency Heatmap",
  "targets": [
    {
      "expr": "sum(rate(http_request_duration_seconds_bucket[5m])) by (le)",
      "format": "heatmap"
    }
  ],
  "options": {
    "calculate": false,
    "yAxis": { "unit": "s" }
  }
}
```

## 變數

### 查詢變數

```json
{
  "templating": {
    "list": [
      {
        "name": "namespace",
        "type": "query",
        "datasource": "Prometheus",
        "query": "label_values(kube_pod_info, namespace)",
        "refresh": 1,
        "multi": false
      },
      {
        "name": "service",
        "type": "query",
        "datasource": "Prometheus",
        "query": "label_values(kube_service_info{namespace=\"$namespace\"}, service)",
        "refresh": 1,
        "multi": true
      }
    ]
  }
}
```

### 在查詢中使用變數

```
sum(rate(http_requests_total{namespace="$namespace", service=~"$service"}[5m]))
```

## 儀表板中的告警

Grafana 11 移除了 panel 上舊的 `alert` 區塊。改用 Grafana 管理的告警規則。這個檔案放在 `provisioning/alerting/`，`datasourceUid` 是 Prometheus 資料來源的 UID。

**alerts.yml：**

```yaml
apiVersion: 1

groups:
  - orgId: 1
    name: api-alerts
    folder: Production Monitoring
    interval: 1m
    rules:
      - uid: high-error-rate
        title: High Error Rate
        condition: B
        data:
          - refId: A
            relativeTimeRange: { from: 300, to: 0 }
            datasourceUid: prometheus
            model:
              refId: A
              expr: ((sum(rate(http_requests_total{status=~"5.."}[5m])) or vector(0)) / sum(rate(http_requests_total[5m]))) * 100
              instant: true
          - refId: B
            datasourceUid: __expr__
            model:
              refId: B
              type: threshold
              expression: A
              conditions:
                - evaluator: { type: gt, params: [5] }
        for: 5m
        noDataState: NoData
        execErrState: Alerting
        annotations:
          summary: Error rate is above 5%
```

## 儀表板 Provisioning

**dashboards.yml：**

```yaml
apiVersion: 1

providers:
  - name: "default"
    orgId: 1
    folder: "General"
    type: file
    disableDeletion: false
    updateIntervalSeconds: 10
    allowUiUpdates: true
    options:
      path: /etc/grafana/dashboards
```

## 常見儀表板模式

### 基礎設施儀表板

**關鍵 Panels：**

- 每節點 CPU 使用率
- 每節點記憶體用量
- 磁碟 I/O
- 網路流量
- 每 namespace 的 pod 數
- 節點狀態

### 資料庫儀表板

**關鍵 Panels：**

- 每秒查詢數
- 連線池使用率
- 查詢延遲（P50、P95、P99）
- 活躍連線數
- 資料庫大小
- Replication lag
- 慢查詢

### 應用程式儀表板

**關鍵 Panels：**

- 請求速率
- 錯誤率
- 回應時間（百分位數）
- 活躍使用者/session
- 快取命中率
- 佇列長度

## 最佳實務

1. **從模板開始**（Grafana 社群儀表板）
2. **Panel 和變數命名保持一致**
3. **相關指標用列分組**
4. **設適當的時間範圍**（預設：最近 6 小時）
5. **用變數增加彈性**
6. **加 panel 描述提供上下文**
7. **正確設定單位**
8. **為顏色設有意義的門檻**
9. **跨儀表板保持一致的顏色**
10. **用不同時間範圍測試**

## 儀表板即程式碼

### Terraform Provisioning

```hcl
resource "grafana_dashboard" "api_monitoring" {
  config_json = file("${path.module}/dashboards/api-monitoring.json")
  folder      = grafana_folder.monitoring.id
}

resource "grafana_folder" "monitoring" {
  title = "Production Monitoring"
}
```

### Ansible Provisioning

```yaml
- name: Deploy Grafana dashboards
  copy:
    src: "{{ item }}"
    dest: /etc/grafana/dashboards/
  with_fileglob:
    - "dashboards/*.json"
  notify: restart grafana
```

## 相關 Skills

- `prometheus-configuration`——指標收集
- `slo-implementation`——SLO 儀表板

> 改編自 wshobson/agents 的 grafana-dashboards skill（MIT License）。
