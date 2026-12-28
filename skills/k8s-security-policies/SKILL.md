---
name: k8s-security-policies
description: "實作 Kubernetes 安全政策，包括 NetworkPolicy、Pod Security Standards 和 RBAC，達到正式環境等級的安全。在保護 Kubernetes 叢集、實作網路隔離、或強制執行 Pod Security Standards 時使用。Implement Kubernetes security policies including NetworkPolicy, Pod Security Standards, and RBAC."
---

# Kubernetes 安全政策

在 Kubernetes 實作 NetworkPolicy、RBAC 和 Pod Security Standards 的完整指南。

## 目的

用網路政策、Pod Security Standards 和 RBAC 為 Kubernetes 叢集實作縱深防禦安全。

## 何時使用

- 實作網路分段
- 設定 Pod Security Standards
- 為最小權限存取設定 RBAC
- 為合規建立安全政策
- 實作 admission control
- 保護多租戶叢集

## Pod Security Standards

### 1. Privileged（無限制）

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: privileged-ns
  labels:
    pod-security.kubernetes.io/enforce: privileged
    pod-security.kubernetes.io/audit: privileged
    pod-security.kubernetes.io/warn: privileged
```

### 2. Baseline（最小限制）

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: baseline-ns
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/audit: baseline
    pod-security.kubernetes.io/warn: baseline
```

### 3. Restricted（最嚴格）

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: restricted-ns
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

## Network Policies

### 預設拒絕全部

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

### 允許 Frontend 到 Backend

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

### 允許 DNS

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

上游 `assets/network-policy-template.yaml` 有範本。

## RBAC 設定

### Role（namespace 範圍）

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "watch", "list"]
```

### ClusterRole（叢集範圍）

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: secret-reader
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get", "watch", "list"]
```

### RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: production
subjects:
  - kind: User
    name: jane
    apiGroup: rbac.authorization.k8s.io
  - kind: ServiceAccount
    name: default
    namespace: production
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

上游 `references/rbac-patterns.md` 有更多 RBAC 模式。

### 常見 RBAC 模式

**唯讀存取：**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: read-only
rules:
  # 逐一列出資源。萬用字元會連 Secrets 也給。
  - apiGroups: [""]
    resources:
      ["pods", "pods/log", "services", "endpoints", "configmaps", "events", "nodes"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets", "statefulsets", "daemonsets"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["batch"]
    resources: ["jobs", "cronjobs"]
    verbs: ["get", "list", "watch"]
```

**Secret Reader（ServiceAccount，限定單一 secret）：**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: secret-reader
  namespace: production
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get"]
    resourceNames: ["app-secrets"] # 只限這個 secret
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: app-secret-reader
  namespace: production
subjects:
  - kind: ServiceAccount
    name: my-app
    namespace: production
roleRef:
  kind: Role
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io
```

**CI/CD Pipeline 存取：**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cicd-deployer
rules:
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["services", "configmaps"]
    verbs: ["get", "list", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
```

### ServiceAccount 最佳實務

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app
  namespace: production
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  template:
    spec:
      serviceAccountName: my-app
      automountServiceAccountToken: false # 不需要就關掉
```

**最小權限 ServiceAccount：**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: my-app-role
  namespace: production
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get"]
    resourceNames: ["my-app-config"]
```

### RBAC 安全最佳實務

1. **盡量用 Role 而非 ClusterRole**
2. **細粒度存取用 resourceNames**
3. **正式環境避免萬用權限**（`*`）
4. **每個 app 建專屬 ServiceAccount**
5. **不需要就關 token auto-mounting**
6. **定期 RBAC 稽核**移除未用權限
7. **用群組管理使用者**
8. **實作 namespace 隔離**
9. **用稽核日誌監控 RBAC 使用**
10. **在 metadata 文件化 role 用途**

### RBAC 疑難排解

**查使用者權限：**

```bash
kubectl auth can-i list pods --as john@example.com
kubectl auth can-i '*' '*' --as system:serviceaccount:default:my-app
```

**看有效權限：**

```bash
kubectl describe clusterrole cluster-admin
kubectl describe rolebinding -n production
```

**除錯存取問題：**

```bash
kubectl get rolebindings,clusterrolebindings --all-namespaces -o wide | grep my-user
```

### 常見 RBAC Verbs

- `get`——讀特定資源
- `list`——列出某類型所有資源
- `watch`——監看資源變更
- `create`——建立新資源
- `update`——更新既有資源
- `patch`——部分更新資源
- `delete`——刪除資源
- `deletecollection`——刪除多個資源
- `*`——所有 verbs（正式環境避免）

### 資源範圍

**叢集範圍資源：** Nodes、PersistentVolumes、ClusterRoles、ClusterRoleBindings、Namespaces

**Namespace 範圍資源：** Pods、Services、Deployments、ConfigMaps、Secrets、Roles、RoleBindings

## Pod Security Context

### 受限 Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: myapp:1.0
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
```

## 用 OPA Gatekeeper 做政策強制

### ConstraintTemplate

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8srequiredlabels
spec:
  crd:
    spec:
      names:
        kind: K8sRequiredLabels
      validation:
        openAPIV3Schema:
          type: object
          properties:
            labels:
              type: array
              items:
                type: string
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8srequiredlabels
        violation[{"msg": msg, "details": {"missing_labels": missing}}] {
          provided := {label | input.review.object.metadata.labels[label]}
          required := {label | label := input.parameters.labels[_]}
          missing := required - provided
          count(missing) > 0
          msg := sprintf("missing required labels: %v", [missing])
        }
```

### Constraint

```yaml
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels
metadata:
  name: require-app-label
spec:
  match:
    kinds:
      - apiGroups: ["apps"]
        kinds: ["Deployment"]
  parameters:
    labels: ["app", "environment"]
```

## Service Mesh 安全（Istio）

### PeerAuthentication（mTLS）

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT
```

### AuthorizationPolicy

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: allow-frontend
  namespace: production
spec:
  selector:
    matchLabels:
      app: backend
  action: ALLOW
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/production/sa/frontend"]
```

## 最佳實務

1. **在 namespace 層級實作 Pod Security Standards**
2. **用 Network Policies 做網路分段**
3. **所有 ServiceAccount 套用最小權限 RBAC**
4. **啟用 admission control**（OPA Gatekeeper/Kyverno）
5. **容器以非 root 執行**
6. **用唯讀 root filesystem**
7. **drop 所有 capabilities**，需要才加回
8. **實作 resource quotas 和 limit ranges**
9. **為安全事件啟用稽核日誌**
10. **定期掃描映像安全性**

## 合規框架

### CIS Kubernetes Benchmark

- 用 RBAC 授權
- 啟用稽核日誌
- 用 Pod Security Standards
- 設定網路政策
- 實作靜態加密 secrets
- 啟用節點認證

### NIST Cybersecurity Framework

- 實作縱深防禦
- 用網路分段
- 設定安全監控
- 實作存取控制
- 啟用日誌和監控

## 疑難排解

**NetworkPolicy 沒作用：**

```bash
# 查 CNI 是否支援 NetworkPolicy
kubectl get nodes -o wide
kubectl describe networkpolicy <name>
```

**RBAC permission denied：**

```bash
# 查有效權限
kubectl auth can-i list pods --as system:serviceaccount:default:my-sa
kubectl auth can-i '*' '*' --as system:serviceaccount:default:my-sa
```

## 相關 Skills

- `k8s-manifest-generator`——建立安全 manifests
- `gitops-workflow`——自動化政策部署

> 改編自 wshobson/agents 的 k8s-security-policies skill（MIT License）。
