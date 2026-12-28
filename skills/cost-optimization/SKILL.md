---
name: cost-optimization
description: "透過資源適當調整、標記策略、保留式實例和花費分析，在 AWS、Azure、GCP、OCI 優化雲端成本。在降低雲端支出、分析基礎設施成本或實作成本治理政策時使用。Optimize cloud costs across AWS, Azure, GCP, and OCI through resource rightsizing, tagging strategies, reserved instances, and spending analysis."
---

# 雲端成本最佳化

在 AWS、Azure、GCP、OCI 優化雲端成本的策略與模式，在維持效能和可靠性的同時降低雲端支出。

## 目的

實作系統化的成本最佳化策略，在維持效能和可靠性的同時降低雲端支出。

## 何時使用

- 降低雲端支出
- 資源適當調整（right-size）
- 實作成本治理
- 優化多雲成本
- 符合預算限制

## 成本最佳化框架

### 1. 可見性

- 實作成本分攤標記（cost allocation tags）
- 使用雲端成本管理工具
- 設定預算告警
- 建立成本儀表板

### 2. 適當調整

- 分析資源使用率
- 縮小超額配置的資源
- 使用 auto-scaling
- 移除閒置資源

### 3. 定價模式

- 使用保留容量（reserved capacity）
- 利用 spot/preemptible 實例
- 實作 savings plans
- 使用承諾使用折扣（committed use discounts）

### 4. 架構最佳化

- 使用託管服務
- 實作快取
- 優化資料傳輸
- 使用生命週期政策

## AWS 成本最佳化

### 保留式實例（Reserved Instances）

```
節省：比 On-Demand 省 30–72%
期限：1 或 3 年
付款：全額/部分/無預付
彈性：Standard 或 Convertible
```

### Savings Plans

```
Compute Savings Plans：省 66%
EC2 Instance Savings Plans：省 72%
適用：EC2、Fargate、Lambda
跨以下彈性：實例家族、區域、OS
```

### Spot 實例

```
節省：比 On-Demand 最高省 90%
最適合：批次工作、CI/CD、無狀態工作負載
風險：2 分鐘中斷通知
策略：和 On-Demand 混用以保韌性
```

### S3 成本最佳化

```hcl
resource "aws_s3_bucket_lifecycle_configuration" "example" {
  bucket = aws_s3_bucket.example.id

  rule {
    id     = "transition-to-ia"
    status = "Enabled"

    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }

    transition {
      days          = 90
      storage_class = "GLACIER"
    }

    expiration {
      days = 365
    }
  }
}
```

## Azure 成本最佳化

### 保留 VM 實例

- 1 或 3 年期限
- 最高省 72%
- 彈性調整大小
- 可交換

### Azure Hybrid Benefit

- 使用既有 Windows Server 授權
- 搭配 RI 最高省 80%
- Windows 和 SQL Server 皆可用

### Azure Advisor 建議

- 調整 VM 大小
- 刪除未使用資源
- 使用保留容量
- 優化儲存

## GCP 成本最佳化

### 承諾使用折扣（CUD）

- 1 或 3 年承諾
- 最高省 57%
- 適用於 vCPU 和記憶體
- 基於資源或基於花費

### 持續使用折扣（SUD）

- 自動折扣
- 執行中的實例最高省 30%
- 不需承諾
- 適用 Compute Engine、GKE

### Preemptible VM

- 最高省 80%
- 最長執行 24 小時
- 最適合批次工作負載

## OCI 成本最佳化

### 彈性形狀（Flexible Shapes）

- OCPU 和記憶體可獨立縮放
- 讓實例大小匹配工作負載需求
- 減少固定 VM 形狀的浪費容量

### 承諾與預算

- 可預測花費用年度承諾
- 設 compartment 層級預算加告警
- 用 OCI Cost Analysis 追蹤每月預測

### Preemptible 容量

- 批次和短暫工作負載用 preemptible 實例
- 保持可容忍中斷的 auto-scaling 群組
- 關鍵服務和標準容量混用

## 標記策略

### AWS 標記

```hcl
locals {
  common_tags = {
    Environment = "production"
    Project     = "my-project"
    CostCenter  = "engineering"
    Owner       = "team@example.com"
    ManagedBy   = "terraform"
  }
}

resource "aws_instance" "example" {
  ami           = "ami-12345678"
  instance_type = "t3.medium"

  tags = merge(
    local.common_tags,
    {
      Name = "web-server"
    }
  )
}
```

上游 `references/tagging-standards.md` 有標準標記集。

## 成本監控

### 預算告警

```hcl
# AWS Budget
resource "aws_budgets_budget" "monthly" {
  name              = "monthly-budget"
  budget_type       = "COST"
  limit_amount      = "1000"
  limit_unit        = "USD"
  time_period_start = "2024-01-01_00:00"
  time_unit         = "MONTHLY"

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 80
    threshold_type            = "PERCENTAGE"
    notification_type         = "ACTUAL"
    subscriber_email_addresses = ["team@example.com"]
  }
}
```

### 成本異常偵測

- AWS Cost Anomaly Detection
- Azure Cost Management 告警
- GCP Budget 告警
- OCI Budgets 和 Cost Analysis

## 架構模式

### 模式一：Serverless 優先

- 事件驅動用 Lambda/Functions
- 只付執行時間
- 含 auto-scaling
- 沒有閒置成本

### 模式二：資料庫適當調整

```
Development: t3.small RDS
Staging: t3.large RDS
Production: r6g.2xlarge RDS with read replicas
```

### 模式三：多層儲存

```
熱資料：S3 Standard
溫資料：S3 Standard-IA（30 天）
冷資料：S3 Glacier（90 天）
封存：S3 Deep Archive（365 天）
```

### 模式四：Auto-Scaling

```hcl
resource "aws_autoscaling_policy" "scale_up" {
  name                   = "scale-up"
  scaling_adjustment     = 2
  adjustment_type        = "ChangeInCapacity"
  cooldown              = 300
  autoscaling_group_name = aws_autoscaling_group.main.name
}

resource "aws_cloudwatch_metric_alarm" "cpu_high" {
  alarm_name          = "cpu-high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = "60"
  statistic           = "Average"
  threshold           = "80"
  alarm_actions       = [aws_autoscaling_policy.scale_up.arn]
}
```

## 成本最佳化檢查清單

- [ ] 實作成本分攤標記
- [ ] 刪除未使用資源（EBS、EIP、snapshots）
- [ ] 依使用率調整實例大小
- [ ] 穩定工作負載用保留容量
- [ ] 實作 auto-scaling
- [ ] 優化儲存等級
- [ ] 使用生命週期政策
- [ ] 啟用成本異常偵測
- [ ] 設定預算告警
- [ ] 每週檢視成本
- [ ] 使用 spot/preemptible 實例
- [ ] 優化資料傳輸成本
- [ ] 實作快取層
- [ ] 使用託管服務
- [ ] 持續監控和最佳化

## 工具

- **AWS**：Cost Explorer、Cost Anomaly Detection、Compute Optimizer
- **Azure**：Cost Management、Advisor
- **GCP**：Cost Management、Recommender
- **OCI**：Cost Analysis、Budgets、Cloud Advisor
- **多雲**：CloudHealth、Cloudability、Kubecost

## 相關 Skills

- `terraform-module-library`——資源佈建
- `multi-cloud-architecture`——雲端選擇

> 改編自 wshobson/agents 的 cost-optimization skill（MIT License）。
