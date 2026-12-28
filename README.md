# zh-tw-agent-skills

知名英文 AI agent skills / prompts 的繁體中文（zh-TW）翻譯合集，聚焦**軟體開發**與 **SRE / DevOps / 平台工程**。

本 repo 收錄來自以下公開 repo 的 SKILL.md 內容的繁體中文版本。每個 skill 保留原有的 frontmatter（`name`、`description`），內文翻譯為正體中文，並在文末註明上游來源與授權。

## 來源專案

| 上游 Repo | 說明 | 授權 | 約星數* |
|-----------|------|------|---------|
| [obra/superpowers](https://github.com/obra/superpowers) | 著名的 agentic skills 框架（brainstorming、TDD、除錯、計畫執行） | MIT | ~344k |
| [wshobson/agents](https://github.com/wshobson/agents) | 大型 agent/skills/plugins 合集，含 incident-response、observability、k8s、CI/CD plugins | MIT | ~44k |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 工程實務導向的 agent skills（品質、安全、可觀測性、除錯） | MIT | ~127k |

\* 星數為研究時的約略值，會隨時間變動。

## Skills 索引

### 開發流程與工程實務（obra/superpowers）

| Skill | 用途 |
|-------|------|
| [brainstorming](skills/brainstorming/SKILL.md) | 創意工作前的需求釐清對話 |
| [writing-plans](skills/writing-plans/SKILL.md) | 把規格拆成可執行的實作計畫 |
| [executing-plans](skills/executing-plans/SKILL.md) | 依計畫逐步執行並驗證 |
| [test-driven-development](skills/test-driven-development/SKILL.md) | 紅綠重構的 TDD 流程 |
| [systematic-debugging](skills/systematic-debugging/SKILL.md) | 系統化除錯方法論 |
| [verification-before-completion](skills/verification-before-completion/SKILL.md) | 宣告完成前的驗證紀律 |
| [requesting-code-review](skills/requesting-code-review/SKILL.md) | 請求程式碼審查的流程 |

### 工程實務（addyosmani/agent-skills）

| Skill | 用途 |
|-------|------|
| [code-review-and-quality](skills/code-review-and-quality/SKILL.md) | 五軸多維度程式碼審查 |
| [debugging-and-error-recovery](skills/debugging-and-error-recovery/SKILL.md) | 根因除錯與錯誤復原 |
| [security-and-hardening](skills/security-and-hardening/SKILL.md) | 安全強化、威脅建模、OWASP |
| [observability-and-instrumentation](skills/observability-and-instrumentation/SKILL.md) | 日誌、指標、追蹤插樁 |
| [test-driven-development](skills/test-driven-development/SKILL.md) | TDD（與 superpowers 版本並存，取其一使用即可） |

### 事件回應與值班（wshobson/agents — incident-response）

| Skill | 用途 |
|-------|------|
| [postmortem-writing](skills/postmortem-writing/SKILL.md) | 撰寫 blameless 事後檢討 |
| [incident-runbook-templates](skills/incident-runbook-templates/SKILL.md) | 事件 runbook 範本 |
| [on-call-handoff-patterns](skills/on-call-handoff-patterns/SKILL.md) | 值班交接模式 |
| [connectivity-triage](skills/connectivity-triage/SKILL.md) | 連線問題分診 |

### 可觀測性（wshobson/agents — observability-monitoring）

| Skill | 用途 |
|-------|------|
| [slo-implementation](skills/slo-implementation/SKILL.md) | SLO/SLI 實作 |
| [prometheus-configuration](skills/prometheus-configuration/SKILL.md) | Prometheus 設定、recording/alert rules |
| [grafana-dashboards](skills/grafana-dashboards/SKILL.md) | Grafana 儀表板設計與 provisioning |
| [distributed-tracing](skills/distributed-tracing/SKILL.md) | Jaeger/Tempo 分散式追蹤 |

### Kubernetes（wshobson/agents — kubernetes-operations）

| Skill | 用途 |
|-------|------|
| [k8s-manifest-generator](skills/k8s-manifest-generator/SKILL.md) | 產生正式環境 K8s manifests |
| [helm-chart-scaffolding](skills/helm-chart-scaffolding/SKILL.md) | Helm chart 建立與打包 |
| [gitops-workflow](skills/gitops-workflow/SKILL.md) | ArgoCD/Flux GitOps 工作流 |
| [k8s-security-policies](skills/k8s-security-policies/SKILL.md) | NetworkPolicy、PSS、RBAC、OPA |

### CI/CD（wshobson/agents — cicd-automation）

| Skill | 用途 |
|-------|------|
| [deployment-pipeline-design](skills/deployment-pipeline-design/SKILL.md) | 部署 pipeline 架構設計 |
| [github-actions-templates](skills/github-actions-templates/SKILL.md) | GitHub Actions workflow 模板 |
| [gitlab-ci-patterns](skills/gitlab-ci-patterns/SKILL.md) | GitLab CI pipeline 模式 |
| [secrets-management](skills/secrets-management/SKILL.md) | CI/CD 密鑰管理（Vault、AWS SM 等） |

### 雲端成本（wshobson/agents — cloud-infrastructure）

| Skill | 用途 |
|-------|------|
| [cost-optimization](skills/cost-optimization/SKILL.md) | AWS/Azure/GCP/OCI 成本最佳化 |

## 使用方式

這些檔案遵循 [Agent Skills](https://agentskills.io) 的 `SKILL.md` 格式（YAML frontmatter + Markdown 內文），可直接放進支援 skills 的 agent 工具（如 Claude Code、Cursor、Devin 等）的 skills 目錄使用：

```
your-project/
└── .claude/skills/          # 或對應工具的 skills 目錄
    ├── postmortem-writing/
    │   └── SKILL.md
    └── ...
```

也可以整個 clone 後依需要複製個別 skill 目錄。

## 翻譯說明

- 內文翻譯為**正體中文（zh-TW）**，技術術語保留英文原文並在首次出現時附中文說明。
- 程式碼、YAML、指令、工具名稱不翻譯。
- 上游 repo 中 `references/` 的詳細補充文件未逐一翻譯；重要內容已折疊進各 SKILL.md，文末會註明上游路徑。
- 翻譯力求忠於原意，但不保證與上游逐字對應；如需英文原文請參閱各檔案文末的來源連結。

## 授權

本 repo 為翻譯整理，所有上游內容皆為 **MIT License**。各 skill 文末已標註來源 repo。若上游授權有更新，請以各上游 repo 為準。

## 貢獻

歡迎補充更多知名的英文 dev/SRE skills、prompts 或 agents 的 zh-TW 翻譯。請維持 `skills/<skill-name>/SKILL.md` 結構與 frontmatter 格式。
