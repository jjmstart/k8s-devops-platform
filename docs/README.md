
# Kubernetes Cross-Region DevOps Platform

基于 Kubernetes 的跨地域 DevOps 自动化运维与持续交付平台。

## 项目简介

本项目利用多个云厂商的服务器资源，构建一套
跨地域、跨云的基础设施管理与持续交付平台。

通过 Kubernetes、Ansible、Jenkins 和容器技术，
实现基础设施标准化、应用构建、部署及运维自动化。

## 项目目标

- 实现服务器自动化初始化
- 建设 Kubernetes 容器编排环境
- 建设跨云服务器管理网络
- 实现应用 CI/CD 流水线
- 实现基础设施配置版本化管理
- 验证应用部署、升级与回滚能力

## 技术栈

| 分类 | 技术 |
| --- | --- |
| 操作系统 | Ubuntu 24.04 |
| 配置管理 | Ansible |
| 容器编排 | Kubernetes |
| 容器运行时 | containerd |
| 跨云网络 | Tailscale |
| 代码管理 | GitHub / GitLab |
| 持续集成 | Jenkins |
| 镜像仓库 | Harbor / ACR |
| 数据库 | MySQL |
| 缓存 | Redis |

## 目标工作流程

平台建成后，开发者向 GitLab 推送代码，GitLab 通过 Webhook 触发 Jenkins。流水线依次完成代码检查、测试、镜像构建与扫描，并将通过验证的版本逐级部署到 Development、Staging 和 Production。生产发布需经人工审批。

```mermaid
flowchart TD
    A[开发者 Git Push] --> B[GitLab]
    B -->|Webhook| C[Jenkins]
    C --> D[拉取代码]
    D --> E[代码检查与自动化测试]
    E --> F{检查和测试通过？}
    F -->|否| G[终止流水线并反馈]
    F -->|是| H[构建 Docker 镜像]
    H --> I[镜像安全扫描]
    I --> U{达到扫描放行标准？}
    U -->|否| G
    U -->|是| J[推送至 Harbor 并记录镜像 digest]
    J --> K[部署至 Development 并验证]
    K --> V{Development 验证通过？}
    V -->|否| G
    V -->|是| L[部署至 Staging]
    L --> M[集成测试与冒烟测试]
    M --> W{Staging 验证通过？}
    W -->|否| G
    W -->|是| N{人工审批}
    N -->|拒绝| G
    N -->|通过| O[Production 滚动更新]
    O -->|更新成功| P[发布验证]
    O -->|更新失败| S[回滚至上一已知健康版本]
    P --> Q{发布验证通过？}
    Q -->|是| R[发布完成]
    Q -->|否| S
    S --> T{服务恢复验证通过？}
    T -->|是| X[回滚完成并反馈]
    T -->|否| Y[通知运维人员介入]
```

- **镜像晋升**：每次流水线只构建一次应用镜像。三个环境均按 Harbor 中记录的同一个镜像 digest 部署，确保 Production 使用经过 Staging 验证的镜像。
- **发布回滚**：回滚后验证服务是否恢复。涉及数据库迁移的发布，还需在上线前确认旧版应用与迁移后的数据库是否兼容。
- **验收场景**：演示一次通过审批并成功上线的发布，以及一次生产发布验证失败后完成回滚并确认服务恢复的发布。

## 项目文档

- [云资源清单](architecture/resource-inventory.md)


## 项目原则

- Infrastructure as Code
- Automation First
- Idempotency
- Version Control
- Security by Design
- Documentation Driven

## 安全说明

仓库不保存明文密码、私钥、访问令牌及其他认证凭据。
