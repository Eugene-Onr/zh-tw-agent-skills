---
name: helm-chart-scaffolding
description: "設計、組織和管理 Helm charts，用可重用設定為 Kubernetes 應用程式做模板和打包。在建立 Helm charts、打包 Kubernetes 應用程式、或實作模板化部署時使用。Design, organize, and manage Helm charts for templating and packaging Kubernetes applications."
---

# Helm Chart 腳手架

為打包和部署 Kubernetes 應用程式建立、組織和管理 Helm charts 的完整指引。

## 目的

提供逐步指示，建置正式環境等級的 Helm charts，包含 chart 結構、模板模式、values 管理和驗證策略。

## 何時使用

- 從零建立新的 Helm charts
- 為分發打包 Kubernetes 應用程式
- 用 Helm 管理多環境部署
- 為可重用的 Kubernetes manifests 實作模板
- 設定 Helm chart 倉庫
- 遵循 Helm 最佳實務和慣例

## Helm 概觀

**Helm** 是 Kubernetes 的套件管理器：

- 把 Kubernetes manifests 做成可重用模板
- 管理應用程式發佈和回滾
- 處理 chart 間的依賴
- 為部署提供版本控制
- 簡化跨環境設定管理

## 逐步流程

### 1. 初始化 Chart 結構

**建立新 chart：**

```bash
helm create my-app
```

**標準 chart 結構：**

```
my-app/
├── Chart.yaml           # Chart metadata
├── values.yaml          # 預設設定值
├── charts/              # Chart 依賴
├── templates/           # Kubernetes manifest 模板
│   ├── NOTES.txt       # 安裝後說明
│   ├── _helpers.tpl    # 模板 helpers
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── serviceaccount.yaml
│   ├── hpa.yaml
│   └── tests/
│       └── test-connection.yaml
└── .helmignore         # 要忽略的檔案
```

### 2. 設定 Chart.yaml

**Chart metadata 定義套件：**

```yaml
apiVersion: v2
name: my-app
description: A Helm chart for My Application
type: application
version: 1.0.0 # Chart 版本
appVersion: "2.1.0" # 應用程式版本

# 用於 chart 發現的關鍵字
keywords:
  - web
  - api
  - backend

# 維護者資訊
maintainers:
  - name: DevOps Team
    email: devops@example.com
    url: https://github.com/example/my-app

# 原始碼 repo
sources:
  - https://github.com/example/my-app

# 首頁
home: https://example.com

# Chart icon
icon: https://example.com/icon.png

# 依賴
dependencies:
  - name: postgresql
    version: "12.0.0"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled
  - name: redis
    version: "17.0.0"
    repository: "https://charts.bitnami.com/bitnami"
    condition: redis.enabled
```

上游 `assets/Chart.yaml.template` 有完整範例。

### 3. 設計 values.yaml 結構

**階層式組織 values：**

```yaml
# 映像設定
image:
  repository: myapp
  tag: "1.0.0"
  pullPolicy: IfNotPresent

# Replica 數
replicaCount: 3

# Service 設定
service:
  type: ClusterIP
  port: 80
  targetPort: 8080

# Ingress 設定
ingress:
  enabled: false
  className: nginx
  hosts:
    - host: app.example.com
      paths:
        - path: /
          pathType: Prefix

# 資源
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"

# 自動擴展
autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80

# 環境變數
env:
  - name: LOG_LEVEL
    value: "info"

# ConfigMap 資料
configMap:
  data:
    APP_MODE: production

# 依賴
postgresql:
  enabled: true
  auth:
    database: myapp
    username: myapp

redis:
  enabled: false
```

上游 `assets/values.yaml.template` 有完整結構。

### 4. 建立模板檔

**用 Go templating 搭配 Helm 函式：**

**templates/deployment.yaml：**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-app.fullname" . }}
  labels:
    {{- include "my-app.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "my-app.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "my-app.selectorLabels" . | nindent 8 }}
    spec:
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
        imagePullPolicy: {{ .Values.image.pullPolicy }}
        ports:
        - name: http
          containerPort: {{ .Values.service.targetPort }}
        resources:
          {{- toYaml .Values.resources | nindent 12 }}
        env:
          {{- toYaml .Values.env | nindent 12 }}
```

### 5. 建立模板 Helpers

**templates/_helpers.tpl：**

```yaml
{{/*
展開 chart 名稱。
*/}}
{{- define "my-app.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
建立預設的完整限定應用名稱。
*/}}
{{- define "my-app.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{/*
共用 labels
*/}}
{{- define "my-app.labels" -}}
helm.sh/chart: {{ include "my-app.chart" . }}
{{ include "my-app.selectorLabels" . }}
{{- if .Chart.AppVersion }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
{{- end }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{/*
Selector labels
*/}}
{{- define "my-app.selectorLabels" -}}
app.kubernetes.io/name: {{ include "my-app.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

### 6. 管理依賴

**在 Chart.yaml 加依賴：**

```yaml
dependencies:
  - name: postgresql
    version: "12.0.0"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled
```

**更新依賴：**

```bash
helm dependency update
helm dependency build
```

**覆寫依賴的 values：**

```yaml
# values.yaml
postgresql:
  enabled: true
  auth:
    database: myapp
    username: myapp
    password: changeme
  primary:
    persistence:
      enabled: true
      size: 10Gi
```

### 7. 測試和驗證

**驗證指令：**

```bash
# Lint chart
helm lint my-app/

# Dry-run 安裝
helm install my-app ./my-app --dry-run --debug

# 模板渲染
helm template my-app ./my-app

# 用 values 渲染模板
helm template my-app ./my-app -f values-prod.yaml

# 顯示計算後的 values
helm show values ./my-app
```

**驗證腳本：**

```bash
#!/bin/bash
set -e

echo "Linting chart..."
helm lint .

echo "Testing template rendering..."
helm template test-release . --dry-run

echo "Checking for required values..."
helm template test-release . --validate

echo "All validations passed!"
```

上游 `scripts/validate-chart.sh` 有範例。

### 8. 打包和分發

**打包 chart：**

```bash
helm package my-app/
# 產生：my-app-1.0.0.tgz
```

**建立 chart 倉庫：**

```bash
# 建立 index
helm repo index .

# 上傳到倉庫
# AWS S3 範例
aws s3 sync . s3://my-helm-charts/ --exclude "*" --include "*.tgz" --include "index.yaml"
```

**使用 chart：**

```bash
helm repo add my-repo https://charts.example.com
helm repo update
helm install my-app my-repo/my-app
```

### 9. 多環境設定

**環境專屬 values 檔：**

```
my-app/
├── values.yaml          # 預設
├── values-dev.yaml      # 開發
├── values-staging.yaml  # Staging
└── values-prod.yaml     # 正式
```

**values-prod.yaml：**

```yaml
replicaCount: 5

image:
  tag: "2.1.0"

resources:
  requests:
    memory: "512Mi"
    cpu: "500m"
  limits:
    memory: "1Gi"
    cpu: "1000m"

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 20

ingress:
  enabled: true
  hosts:
    - host: app.example.com
      paths:
        - path: /
          pathType: Prefix

postgresql:
  enabled: true
  primary:
    persistence:
      size: 100Gi
```

**用環境安裝：**

```bash
helm install my-app ./my-app -f values-prod.yaml --namespace production
```

### 10. 實作 Hooks 和測試

**Pre-install hook：**

```yaml
# templates/pre-install-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "my-app.fullname" . }}-db-setup
  annotations:
    "helm.sh/hook": pre-install
    "helm.sh/hook-weight": "-5"
    "helm.sh/hook-delete-policy": hook-succeeded
spec:
  template:
    spec:
      containers:
      - name: db-setup
        image: postgres:15
        command: ["psql", "-c", "CREATE DATABASE myapp"]
      restartPolicy: Never
```

**測試連線：**

```yaml
# templates/tests/test-connection.yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "my-app.fullname" . }}-test-connection"
  annotations:
    "helm.sh/hook": test
spec:
  containers:
  - name: wget
    image: busybox
    command: ['wget']
    args: ['{{ include "my-app.fullname" . }}:{{ .Values.service.port }}']
  restartPolicy: Never
```

**跑測試：**

```bash
helm test my-app
```

## 常見模式

### 模式一：條件資源

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "my-app.fullname" . }}
spec:
  # ...
{{- end }}
```

### 模式二：迭代清單

```yaml
env:
{{- range .Values.env }}
- name: {{ .name }}
  value: {{ .value | quote }}
{{- end }}
```

### 模式三：引入檔案

```yaml
data:
  config.yaml: |
    {{- .Files.Get "config/application.yaml" | nindent 4 }}
```

### 模式四：全域 values

```yaml
global:
  imageRegistry: docker.io
  imagePullSecrets:
    - name: regcred

# 模板中使用：
image: {{ .Values.global.imageRegistry }}/{{ .Values.image.repository }}
```

## 最佳實務

1. **chart 和 app 版本用語意化版本**
2. **在 values.yaml 用註解文件化所有 values**
3. **重複邏輯用 template helpers**
4. **打包前驗證 charts**
5. **明確釘住依賴版本**
6. **選配資源用 conditions**
7. **遵循命名慣例**（小寫、連字號）
8. **NOTES.txt 含使用說明**
9. **用 helpers 一致地加 labels**
10. **在所有環境測試安裝**

## 疑難排解

**模板渲染錯誤：**

```bash
helm template my-app ./my-app --debug
```

**依賴問題：**

```bash
helm dependency update
helm dependency list
```

**安裝失敗：**

```bash
helm install my-app ./my-app --dry-run --debug
kubectl get events --sort-by='.lastTimestamp'
```

## 相關 Skills

- `k8s-manifest-generator`——建立基礎 Kubernetes manifests
- `gitops-workflow`——自動化 Helm chart 部署

> 改編自 wshobson/agents 的 helm-chart-scaffolding skill（MIT License）。
