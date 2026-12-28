---
name: secrets-management
description: "在 CI/CD pipeline 中用 Vault、AWS Secrets Manager 或平台原生方案實作安全的密鑰管理。在處理敏感憑證、輪替密鑰或保護 CI/CD 環境時使用。Implement secure secrets management for CI/CD pipelines using Vault, AWS Secrets Manager, or native platform solutions."
---

# 密鑰管理

在 CI/CD pipeline 中不硬編碼敏感資訊的安全密鑰管理實務，使用 Vault、AWS Secrets Manager 和其他工具。

## 目的

在 CI/CD pipeline 中實作安全密鑰管理，不硬編碼敏感資訊。

## 何時使用

- 儲存 API key 和憑證
- 管理資料庫密碼
- 處理 TLS 憑證
- 自動輪替密鑰
- 實作最小權限存取

## 密鑰管理工具

| 工具 | 特性 |
|------|------|
| **HashiCorp Vault** | 集中式密鑰管理、動態密鑰產生、密鑰輪替、稽核日誌、細粒度存取控制 |
| **AWS Secrets Manager** | AWS 原生、自動輪替、與 RDS 整合、CloudFormation 支援 |
| **Azure Key Vault** | Azure 原生、HSM 支援的金鑰、憑證管理、RBAC 整合 |
| **Google Secret Manager** | GCP 原生、版本化、IAM 整合 |
| **GitHub/GitLab 原生 secrets** | 平台內建，加密儲存，適合簡單場景 |

## HashiCorp Vault 整合

### 設定 Vault

```bash
# 啟動 Vault dev server
vault server -dev

# 設定環境
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN='root'

# 啟用 secrets engine
vault secrets enable -path=secret kv-v2

# 儲存 secret
vault kv put secret/database/config username=admin password=secret
```

### GitHub Actions 搭配 Vault

```yaml
name: Deploy with Vault Secrets

on: [push]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Import Secrets from Vault
        uses: hashicorp/vault-action@v2
        with:
          url: https://vault.example.com:8200
          token: ${{ secrets.VAULT_TOKEN }}
          secrets: |
            secret/data/database username | DB_USERNAME ;
            secret/data/database password | DB_PASSWORD ;
            secret/data/api key | API_KEY

      - name: Use secrets
        run: |
          echo "Connecting to database as $DB_USERNAME"
          # 使用 $DB_PASSWORD、$API_KEY
```

### GitLab CI 搭配 Vault

```yaml
deploy:
  image: vault:1.17
  before_script:
    - export VAULT_ADDR=https://vault.example.com:8200
    - export VAULT_TOKEN=$VAULT_TOKEN
    - apk add curl jq
  script:
    - |
      DB_PASSWORD=$(vault kv get -field=password secret/database/config)
      API_KEY=$(vault kv get -field=key secret/api/credentials)
      echo "Deploying with secrets..."
```

## AWS Secrets Manager

### 儲存 Secret

```bash
aws secretsmanager create-secret \
  --name production/database/password \
  --secret-string "super-secret-password"
```

### 在 GitHub Actions 取回

```yaml
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-region: us-west-2

- name: Get secret from AWS
  run: |
    SECRET=$(aws secretsmanager get-secret-value \
      --secret-id production/database/password \
      --query SecretString \
      --output text)
    echo "::add-mask::$SECRET"
    echo "DB_PASSWORD=$SECRET" >> $GITHUB_ENV

- name: Use secret
  run: |
    # 使用 $DB_PASSWORD
    ./deploy.sh
```

### Terraform 搭配 AWS Secrets Manager

```hcl
data "aws_secretsmanager_secret_version" "db_password" {
  secret_id = "production/database/password"
}

resource "aws_db_instance" "main" {
  allocated_storage    = 100
  engine              = "postgres"
  instance_class      = "db.t3.large"
  username            = "admin"
  password            = jsondecode(data.aws_secretsmanager_secret_version.db_password.secret_string)["password"]
}
```

## GitHub Secrets

### Repo/組織 Secrets

```yaml
- name: Use GitHub secret
  env:
    API_KEY: ${{ secrets.API_KEY }}
    DATABASE_URL: ${{ secrets.DATABASE_URL }}
  run: |
    # Secrets 以環境變數注入——絕不印到 log
    ./deploy.sh
```

### 環境 Secrets

```yaml
deploy:
  runs-on: ubuntu-latest
  environment: production
  steps:
    - name: Deploy
      env:
        PROD_API_KEY: ${{ secrets.PROD_API_KEY }}
      run: |
        # Secret 以環境變數注入——絕不印到 log
        ./deploy.sh
```

## GitLab CI/CD 變數

### 專案變數

```yaml
deploy:
  script:
    # 變數缺了就失敗，但絕不印出它的值
    - test -n "$API_KEY" || { echo "API_KEY is not set"; exit 1; }
    - test -n "$DATABASE_URL" || { echo "DATABASE_URL is not set"; exit 1; }
```

### Protected 和 Masked 變數

- **Protected**：只在保護分支可用
- **Masked**：在 job log 中隱藏
- **File 型別**：存成檔案

## 最佳實務

1. **絕不把密鑰 commit 進 Git**
2. **不同環境用不同密鑰**
3. **定期輪替密鑰**
4. **實作最小權限存取**
5. **啟用稽核日誌**
6. **用 secret scanning**（GitGuardian、TruffleHog）
7. **在 log 中遮蔽密鑰**
8. **靜態加密密鑰**
9. **盡量用短效 token**
10. **文件化密鑰需求**

## 密鑰輪替

### AWS 自動輪替

```python
import boto3
import json

def lambda_handler(event, context):
    client = boto3.client('secretsmanager')

    # 取目前 secret
    response = client.get_secret_value(SecretId='my-secret')
    current_secret = json.loads(response['SecretString'])

    # 產生新密碼
    new_password = generate_strong_password()

    # 更新資料庫密碼
    update_database_password(new_password)

    # 更新 secret
    client.put_secret_value(
        SecretId='my-secret',
        SecretString=json.dumps({
            'username': current_secret['username'],
            'password': new_password
        })
    )

    return {'statusCode': 200}
```

### 手動輪替流程

1. 產生新密鑰
2. 在 secret store 更新
3. 更新應用程式使用新密鑰
4. 驗證功能
5. 撤銷舊密鑰

## External Secrets Operator

### Kubernetes 整合

```yaml
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: vault-backend
  namespace: production
spec:
  provider:
    vault:
      server: "https://vault.example.com:8200"
      path: "secret"
      version: "v2"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "production"

---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: database-credentials
  namespace: production
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: SecretStore
  target:
    name: database-credentials
    creationPolicy: Owner
  data:
    - secretKey: username
      remoteRef:
        key: database/config
        property: username
    - secretKey: password
      remoteRef:
        key: database/config
        property: password
```

## 密鑰掃描

### Pre-commit Hook

```bash
#!/bin/bash
# .git/hooks/pre-commit

# 用 TruffleHog 檢查密鑰
docker run --rm -v "$(pwd):/repo" \
  trufflesecurity/trufflehog:3.88 \
  filesystem --directory=/repo

if [ $? -ne 0 ]; then
  echo "❌ 偵測到密鑰！Commit 被阻擋。"
  exit 1
fi
```

### CI/CD 密鑰掃描

```yaml
secret-scan:
  stage: security
  image: trufflesecurity/trufflehog:3.88
  script:
    - trufflehog filesystem .
  allow_failure: false
```

## 疑難排解

**CI 日誌意外印出密鑰**——檢查有沒有 `echo $SECRET` 或 debug flag；用 `::add-mask::`（GitHub）或 masked variable（GitLab）遮蔽。

**Secret 在 pipeline 中讀不到**——檢查 secret 的 scope（repo vs environment vs org）、分支保護規則（GitLab protected variables 只在保護分支可用）、以及 environment 名稱拼寫。

**需要緊急撤銷密鑰**——先在 secret store 停用/輪替，然後檢查 audit log 找出誰在用它，最後通知相關服務 owner 更新。

## 相關 Skills

- `deployment-pipeline-design`——pipeline 架構
- `github-actions-templates`——GitHub Actions 整合
- `gitlab-ci-patterns`——GitLab CI 整合

> 改編自 wshobson/agents 的 secrets-management skill（MIT License）。
