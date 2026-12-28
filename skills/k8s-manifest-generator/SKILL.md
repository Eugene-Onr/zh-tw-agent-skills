---
name: k8s-manifest-generator
description: "建立符合最佳實務與安全標準的正式環境 Kubernetes manifests，包含 Deployments、Services、ConfigMaps、Secrets。在產生 Kubernetes YAML manifests、建立 K8s 資源、或實作正式環境等級的 Kubernetes 設定時使用。Create production-ready Kubernetes manifests for Deployments, Services, ConfigMaps, and Secrets."
---

# Kubernetes Manifest 產生器

建立符合正式環境要求的 Kubernetes manifests 的逐步指引，包含 Deployments、Services、ConfigMaps、Secrets 和 PersistentVolumeClaims。

## 目的

提供全面指引，產生結構良好、安全且符合正式環境要求的 Kubernetes manifests，遵循雲原生最佳實務和 Kubernetes 慣例。

## 何時使用

- 建立新的 Kubernetes Deployment manifests
- 為網路連線定義 Service 資源
- 產生 ConfigMap 和 Secret 資源做設定管理
- 為有狀態工作負載建立 PersistentVolumeClaim manifests
- 遵循 Kubernetes 最佳實務和命名慣例
- 實作資源限制、健康檢查和安全上下文
- 為多環境部署設計 manifests

## 逐步流程

### 1. 收集需求

**了解工作負載：**

- 應用程式類型（無狀態/有狀態）
- 容器映像檔和版本
- 環境變數和設定需求
- 儲存需求
- 網路暴露需求（內部/外部）
- 資源需求（CPU、記憶體）
- 擴展需求
- 健康檢查端點

**要問的問題：**

- 應用程式名稱和用途是什麼？
- 用哪個容器映像檔和 tag？
- 應用程式需要持久儲存嗎？
- 應用程式暴露哪些 port？
- 需要哪些 secret 或設定檔？
- CPU 和記憶體需求是多少？
- 應用程式需要對外暴露嗎？

### 2. 建立 Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: <app-name>
  namespace: <namespace>
  labels:
    app: <app-name>
    version: <version>
spec:
  replicas: 3
  selector:
    matchLabels:
      app: <app-name>
  template:
    metadata:
      labels:
        app: <app-name>
        version: <version>
    spec:
      containers:
        - name: <container-name>
          image: <image>:<tag>
          ports:
            - containerPort: <port>
              name: http
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            initialDelaySeconds: 5
            periodSeconds: 5
          env:
            - name: ENV_VAR
              value: "value"
          envFrom:
            - configMapRef:
                name: <app-name>-config
            - secretRef:
                name: <app-name>-secret
```

**要套用的最佳實務：**

- 永遠設 resource requests 和 limits
- 同時實作 liveness 和 readiness probes
- 用具體映像 tag（絕不用 `:latest`）
- 套用 security context 讓非 root 使用者執行
- 用 labels 做組織和選取
- 依可用性需求設適當 replica 數

上游 `references/deployment-spec.md` 有詳細 deployment 選項。

### 3. 建立 Service Manifest

**選對 Service 類型：**

**ClusterIP（僅內部）：**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: <app-name>
  namespace: <namespace>
  labels:
    app: <app-name>
spec:
  type: ClusterIP
  selector:
    app: <app-name>
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

**LoadBalancer（外部存取）：**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: <app-name>
  namespace: <namespace>
  labels:
    app: <app-name>
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb
spec:
  type: LoadBalancer
  selector:
    app: <app-name>
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

上游 `references/service-spec.md` 有 service 類型和網路細節。

### 4. 建立 ConfigMap

**應用程式設定用：**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: <app-name>-config
  namespace: <namespace>
data:
  APP_MODE: production
  LOG_LEVEL: info
  DATABASE_HOST: db.example.com
  # 設定檔
  app.properties: |
    server.port=8080
    server.host=0.0.0.0
    logging.level=INFO
```

**最佳實務：**

- ConfigMap 只放非敏感資料
- 把相關設定組織在一起
- key 用有意義的名稱
- 考慮每個元件一個 ConfigMap
- 變更時對 ConfigMap 做版本管理

上游 `assets/configmap-template.yaml` 有範例。

### 5. 建立 Secret

從 secret manager 或部署環境提供的檔案建立 secret。這些檔案放在 repo 之外並限制本機權限。把下面的路徑換成實際輸入，並設定 `APP_NAME` 和 `NAMESPACE`。用和 Deployment 相同的 namespace（上游完整範例是 `production`）。下面指令對應那份完整範例。對 Step 2 模板或 `assets/deployment-template.yaml`，先把 `envFrom[].secretRef.name` 從 `<app-name>-secret` 改成 `app-secrets` 以配合下面建立的應用程式 Secret。不要把佔位憑證複製進 manifest——純 Kubernetes YAML 不會展開 shell 環境變數。

`--from-file` 保留每個 byte，包含結尾換行。確保憑證檔案只含預期值；建立不能以換行結尾的值時用 `printf '%s'` 而不是 `echo`。

```bash
kubectl create secret generic db-credentials \
  --namespace "$NAMESPACE" \
  --from-file=url=/secure/path/database-url

kubectl create secret generic app-secrets \
  --namespace "$NAMESPACE" \
  --from-file=API_KEY=/secure/path/api-key
```

需要時另外建立 TLS secret：

```bash
kubectl create secret tls "${APP_NAME}-tls" \
  --namespace "$NAMESPACE" \
  --cert=/secure/path/tls.crt \
  --key=/secure/path/tls.key
```

**安全考量：**

- 絕不把 secret 以明文 commit 進 Git
- 用 Sealed Secrets、External Secrets Operator 或 Vault
- 定期輪替 secret
- 用 RBAC 限制 secret 存取
- TLS secret 考慮用 `kubernetes.io/tls` 類型

### 6. 建立 PersistentVolumeClaim（如需要）

**有狀態應用程式用：**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: <app-name>-data
  namespace: <namespace>
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 10Gi
```

**掛進 Deployment：**

```yaml
spec:
  template:
    spec:
      containers:
        - name: app
          volumeMounts:
            - name: data
              mountPath: /var/lib/app
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: <app-name>-data
```

**儲存考量：**

- 依效能需求選對 StorageClass
- 單 pod 存取用 ReadWriteOnce
- 多 pod 共享儲存用 ReadWriteMany
- 考慮備份策略
- 設適當的保留政策

### 7. 套用安全最佳實務

**給 Deployment 加 security context：**

```yaml
spec:
  template:
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: app
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
```

**安全檢查清單：**

- [ ] 以非 root 使用者執行
- [ ] drop 所有 capabilities
- [ ] 唯讀 root filesystem
- [ ] 停用 privilege escalation
- [ ] 設 seccomp profile
- [ ] 用 Pod Security Standards

### 8. 加 Labels 和 Annotations

**標準 labels（建議）：**

```yaml
metadata:
  labels:
    app.kubernetes.io/name: <app-name>
    app.kubernetes.io/instance: <instance-name>
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/component: backend
    app.kubernetes.io/part-of: <system-name>
    app.kubernetes.io/managed-by: kubectl
```

**有用的 annotations：**

```yaml
metadata:
  annotations:
    description: "Application description"
    contact: "team@example.com"
    prometheus.io/scrape: "true"
    prometheus.io/port: "9090"
    prometheus.io/path: "/metrics"
```

### 9. 組織多資源 Manifests

**檔案組織選項：**

**選項 1：單檔用 `---` 分隔**

```yaml
# app-name.yaml
---
apiVersion: v1
kind: ConfigMap
...
---
apiVersion: v1
kind: Secret
...
---
apiVersion: apps/v1
kind: Deployment
...
---
apiVersion: v1
kind: Service
...
```

**選項 2：分開檔案**

```
manifests/
├── configmap.yaml
├── secret.yaml
├── deployment.yaml
├── service.yaml
└── pvc.yaml
```

**選項 3：Kustomize 結構**

```
base/
├── kustomization.yaml
├── deployment.yaml
├── service.yaml
└── configmap.yaml
overlays/
├── dev/
│   └── kustomization.yaml
└── prod/
    └── kustomization.yaml
```

### 10. 驗證和測試

**驗證步驟：**

```bash
# Dry-run 驗證
kubectl apply -f manifest.yaml --dry-run=client

# Server 端驗證
kubectl apply -f manifest.yaml --dry-run=server

# 用 kubeval 驗證
kubeval manifest.yaml

# 用 kube-score 驗證
kube-score score manifest.yaml

# 用 kube-linter 檢查
kube-linter lint manifest.yaml
```

**測試檢查清單：**

- [ ] Manifest 通過 dry-run 驗證
- [ ] 所有必填欄位都在
- [ ] 資源限制合理
- [ ] 健康檢查有設定
- [ ] Security context 有設
- [ ] Labels 遵循慣例
- [ ] Namespace 存在或會被建立

## 常見模式

### 模式一：簡單無狀態 Web 應用程式

**用途：** 標準 Web API 或 microservice

**需要的元件：**

- Deployment（HA 用 3 replicas）
- ClusterIP Service
- ConfigMap 放設定
- Secret 放 API key
- HorizontalPodAutoscaler（選配）

上游 `assets/deployment-template.yaml` 有範例。

### 模式二：有狀態資料庫應用程式

**用途：** 資料庫或持久儲存應用程式

**需要的元件：**

- StatefulSet（不是 Deployment）
- Headless Service
- PersistentVolumeClaim template
- ConfigMap 放 DB 設定
- Secret 放憑證

### 模式三：背景工作或 Cron

**用途：** 排程任務或批次處理

**需要的元件：**

- CronJob 或 Job
- ConfigMap 放 job 參數
- Secret 放憑證
- 帶 RBAC 的 ServiceAccount

### 模式四：多容器 Pod

**用途：** 帶 sidecar 容器的應用程式

**需要的元件：**

- 多容器 Deployment
- 容器間共享 volume
- 設定用的 init container
- Service（如需要）

## 模板

上游 `assets/` 目錄有以下模板：

- `deployment-template.yaml`——含最佳實務的標準 deployment
- `service-template.yaml`——Service 設定（ClusterIP、LoadBalancer、NodePort）
- `configmap-template.yaml`——不同資料型別的 ConfigMap 範例
- `secret-template.yaml`——Secret 範例（產生用，不要 commit）
- `pvc-template.yaml`——PersistentVolumeClaim 模板

## 參考文件

- 上游 `references/deployment-spec.md`——詳細 Deployment 規格
- 上游 `references/service-spec.md`——Service 類型和網路細節

## 疑難排解

**Pod 啟動不了：**

- 查映像拉取錯誤：`kubectl describe pod <pod-name>`
- 驗證資源可用性：`kubectl get nodes`
- 查 events：`kubectl get events --sort-by='.lastTimestamp'`

**Service 連不上：**

- 驗證 selector 匹配 pod labels：`kubectl get endpoints <service-name>`
- 查 service type 和 port 設定
- 從叢集內測試：`kubectl run debug --rm -it --image=busybox -- sh`

**ConfigMap/Secret 載入不了：**

- 驗證 Deployment 裡的名稱匹配
- 查 namespace
- 確認資源存在：`kubectl get configmap,secret`

## 後續步驟

建立 manifests 之後：

1. 存進 Git repo
2. 設 CI/CD pipeline 做部署
3. 考慮用 Helm 或 Kustomize 做模板
4. 用 ArgoCD 或 Flux 實作 GitOps
5. 加監控和可觀測性

## 相關 Skills

- `helm-chart-scaffolding`——模板和打包
- `gitops-workflow`——自動化部署
- `k8s-security-policies`——進階安全設定

> 改編自 wshobson/agents 的 k8s-manifest-generator skill（MIT License）。
