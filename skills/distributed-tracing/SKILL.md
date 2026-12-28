---
name: distributed-tracing
description: "用 Jaeger 和 Tempo 實作分散式追蹤，追蹤跨 microservice 的請求並找出效能瓶頸。在除錯 microservices、分析請求流程、或為分散式系統實作可觀測性時使用。Implement distributed tracing with Jaeger and Tempo to track requests across microservices."
---

# 分散式追蹤

用 Jaeger 和 Tempo 實作分散式追蹤，為跨 microservice 的請求流程提供可見性。

## 目的

追蹤分散式系統中的請求，理解延遲、依賴關係和失敗點。

## 何時使用

- 除錯延遲問題
- 了解服務依賴
- 找出瓶頸
- 追蹤錯誤傳播
- 分析請求路徑

## 追蹤概念

### Trace 結構

```
Trace（Request ID: abc123）
  ↓
Span（frontend）[100ms]
  ↓
Span（api-gateway）[80ms]
  ├→ Span（auth-service）[10ms]
  └→ Span（user-service）[60ms]
      └→ Span（database）[40ms]
```

### 關鍵元件

- **Trace**——端到端請求旅程
- **Span**——trace 內的單一操作
- **Context**——服務間傳播的 metadata
- **Tags**——用於過濾的 key-value 對
- **Logs**——span 內的時間戳事件

## Jaeger 設定

### Kubernetes 部署

```bash
# 部署 Jaeger Operator
kubectl create namespace observability
kubectl create -f https://github.com/jaegertracing/jaeger-operator/releases/download/v1.51.0/jaeger-operator.yaml -n observability

# 部署 Jaeger 實例
kubectl apply -f - <<EOF
apiVersion: jaegertracing.io/v1
kind: Jaeger
metadata:
  name: jaeger
  namespace: observability
spec:
  strategy: production
  storage:
    type: elasticsearch
    options:
      es:
        server-urls: http://elasticsearch:9200
  ingress:
    enabled: true
EOF
```

### Docker Compose

```yaml
version: "3.8"
services:
  jaeger:
    image: jaegertracing/all-in-one:1.62
    ports:
      - "5775:5775/udp"
      - "6831:6831/udp"
      - "6832:6832/udp"
      - "5778:5778"
      - "16686:16686" # UI
      - "14268:14268" # Collector
      - "14250:14250" # gRPC
      - "9411:9411" # Zipkin
    environment:
      - COLLECTOR_ZIPKIN_HOST_PORT=:9411
```

## 應用程式插樁

### OpenTelemetry（建議）

#### Python（Flask）

```python
from opentelemetry import trace
from opentelemetry.exporter.jaeger.thrift import JaegerExporter
from opentelemetry.sdk.resources import SERVICE_NAME, Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.instrumentation.flask import FlaskInstrumentor
from flask import Flask

# 初始化 tracer
resource = Resource(attributes={SERVICE_NAME: "my-service"})
provider = TracerProvider(resource=resource)
processor = BatchSpanProcessor(JaegerExporter(
    agent_host_name="jaeger",
    agent_port=6831,
))
provider.add_span_processor(processor)
trace.set_tracer_provider(provider)

# 插樁 Flask
app = Flask(__name__)
FlaskInstrumentor().instrument_app(app)

@app.route('/api/users')
def get_users():
    tracer = trace.get_tracer(__name__)

    with tracer.start_as_current_span("get_users") as span:
        span.set_attribute("user.count", 100)
        users = fetch_users_from_db()
        return {"users": users}

def fetch_users_from_db():
    tracer = trace.get_tracer(__name__)

    with tracer.start_as_current_span("database_query") as span:
        span.set_attribute("db.system", "postgresql")
        span.set_attribute("db.statement", "SELECT * FROM users")
        return query_database()
```

#### Node.js（Express）

```javascript
const { NodeTracerProvider } = require("@opentelemetry/sdk-trace-node");
const { JaegerExporter } = require("@opentelemetry/exporter-jaeger");
const { BatchSpanProcessor } = require("@opentelemetry/sdk-trace-base");
const { registerInstrumentations } = require("@opentelemetry/instrumentation");
const { HttpInstrumentation } = require("@opentelemetry/instrumentation-http");
const { ExpressInstrumentation } = require("@opentelemetry/instrumentation-express");

const provider = new NodeTracerProvider({
  resource: { attributes: { "service.name": "my-service" } },
});

const exporter = new JaegerExporter({
  endpoint: "http://jaeger:14268/api/traces",
});

provider.addSpanProcessor(new BatchSpanProcessor(exporter));
provider.register();

registerInstrumentations({
  instrumentations: [new HttpInstrumentation(), new ExpressInstrumentation()],
});

const express = require("express");
const app = express();

app.get("/api/users", async (req, res) => {
  const tracer = trace.getTracer("my-service");
  const span = tracer.startSpan("get_users");

  try {
    const users = await fetchUsers();
    span.setAttributes({ "user.count": users.length });
    res.json({ users });
  } finally {
    span.end();
  }
});
```

#### Go

```go
package main

import (
    "context"
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/jaeger"
    "go.opentelemetry.io/otel/sdk/resource"
    sdktrace "go.opentelemetry.io/otel/sdk/trace"
    semconv "go.opentelemetry.io/otel/semconv/v1.4.0"
)

func initTracer() (*sdktrace.TracerProvider, error) {
    exporter, err := jaeger.New(jaeger.WithCollectorEndpoint(
        jaeger.WithEndpoint("http://jaeger:14268/api/traces"),
    ))
    if err != nil {
        return nil, err
    }

    tp := sdktrace.NewTracerProvider(
        sdktrace.WithBatcher(exporter),
        sdktrace.WithResource(resource.NewWithAttributes(
            semconv.SchemaURL,
            semconv.ServiceNameKey.String("my-service"),
        )),
    )

    otel.SetTracerProvider(tp)
    return tp, nil
}

func getUsers(ctx context.Context) ([]User, error) {
    tracer := otel.Tracer("my-service")
    ctx, span := tracer.Start(ctx, "get_users")
    defer span.End()

    span.SetAttributes(attribute.String("user.filter", "active"))

    users, err := fetchUsersFromDB(ctx)
    if err != nil {
        span.RecordError(err)
        return nil, err
    }

    span.SetAttributes(attribute.Int("user.count", len(users)))
    return users, nil
}
```

## Context 傳播

### HTTP Headers

```
traceparent: 00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01
tracestate: congo=t61rcWkgMzE
```

### HTTP 請求中的傳播

#### Python

```python
from opentelemetry.propagate import inject

headers = {}
inject(headers)  # 注入 trace context

response = requests.get('http://downstream-service/api', headers=headers)
```

#### Node.js

```javascript
const { propagation } = require("@opentelemetry/api");

const headers = {};
propagation.inject(context.active(), headers);

axios.get("http://downstream-service/api", { headers });
```

## Tempo 設定（Grafana）

### Kubernetes 部署

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: tempo-config
data:
  tempo.yaml: |
    server:
      http_listen_port: 3200

    distributor:
      receivers:
        jaeger:
          protocols:
            thrift_http:
            grpc:
        otlp:
          protocols:
            http:
            grpc:

    storage:
      trace:
        backend: s3
        s3:
          bucket: tempo-traces
          endpoint: s3.amazonaws.com

    querier:
      frontend_worker:
        frontend_address: tempo-query-frontend:9095
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tempo
spec:
  replicas: 1
  template:
    spec:
      containers:
        - name: tempo
          image: grafana/tempo:2.7
          args:
            - -config.file=/etc/tempo/tempo.yaml
          volumeMounts:
            - name: config
              mountPath: /etc/tempo
      volumes:
        - name: config
          configMap:
            name: tempo-config
```

## 取樣策略

### 機率取樣

```yaml
# 取樣 1% 的 traces
sampler:
  type: probabilistic
  param: 0.01
```

### Rate Limiting 取樣

```yaml
# 每秒最多取樣 100 條 traces
sampler:
  type: ratelimiting
  param: 100
```

### 自適應取樣

```python
from opentelemetry.sdk.trace.sampling import ParentBased, TraceIdRatioBased

# 基於 trace ID 取樣（確定性）
sampler = ParentBased(root=TraceIdRatioBased(0.01))
```

## Trace 分析

### 找慢請求

**Jaeger 查詢：**

```
service=my-service
duration > 1s
```

### 找錯誤

**Jaeger 查詢：**

```
service=my-service
error=true
tags.http.status_code >= 500
```

### 服務依賴圖

Jaeger 自動產生服務依賴圖，顯示：

- 服務關係
- 請求速率
- 錯誤率
- 平均延遲

## 最佳實務

1. **適當取樣**（正式環境 1–10%）
2. **加有意義的 tags**（user_id、request_id）
3. **跨所有服務邊界傳播 context**
4. **在 span 記例外**
5. **操作命名保持一致**
6. **監控追蹤開銷**（CPU 影響 <1%）
7. **為 trace 錯誤設告警**
8. **實作分散式 context**（baggage）
9. **重要里程碑用 span events**
10. **文件化插樁標準**

## 與 Log 整合

### 關聯 Log

```python
import logging
from opentelemetry import trace

logger = logging.getLogger(__name__)

def process_request():
    span = trace.get_current_span()
    trace_id = span.get_span_context().trace_id

    logger.info(
        "Processing request",
        extra={"trace_id": format(trace_id, '032x')}
    )
```

## 疑難排解

**沒有 trace 出現：**

- 查 collector endpoint
- 驗證網路連線
- 查取樣設定
- 檢視應用程式 log

**高延遲開銷：**

- 降低取樣率
- 用 batch span processor
- 查 exporter 設定

## 相關 Skills

- `prometheus-configuration`——metrics
- `grafana-dashboards`——視覺化
- `slo-implementation`——延遲 SLO

> 改編自 wshobson/agents 的 distributed-tracing skill（MIT License）。
