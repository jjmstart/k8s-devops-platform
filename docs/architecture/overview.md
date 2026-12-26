# System Architecture

## 1. 架构概述（Overview）

| 项目 | 内容 |
| --- | --- |
| 架构版本 | v0.1.0 |
| 架构状态 | Proposed |
| 操作系统 | Ubuntu 24.04 |
| 配置管理 | Ansible |
| 管理网络 | Tailscale |
| 版本控制 | Git |

本阶段建立跨云、跨地域的基础设施自动化管理架构，实现七台云服务器的统一管理与标准化初始化，为后续 Kubernetes 集群及 DevOps 平台建设提供基础设施环境。

## 2. 整体架构（System Architecture）

```mermaid
flowchart TD
    Git[(Git Repository)]

    subgraph Control["Control Layer"]
        WSL["Local WSL<br/>Secondary Control Node"]
        BJ["bj-01<br/>Primary Control Node"]
    end

    subgraph Network["Management Network"]
        TS["Tailscale Tailnet"]
    end

    subgraph Managed["Managed Infrastructure"]
        BJ2["bj-01"]
        TX1["tx-01"]
        TX2["tx-02"]
        TX3["tx-03"]
        BD["bd-01"]
        VE["ve-01"]
        ALI["ali-01"]
    end

    Git --> WSL
    Git --> BJ
    WSL -. Backup Management .-> TS
    BJ --> TS
    TS --> BJ2
    TS --> TX1
    TS --> TX2
    TS --> TX3
    TS --> BD
    TS --> VE
    TS --> ALI
```

图中的两个 `bj-01` 表示同一台服务器承担控制节点和受管节点两种逻辑角色，并非两台独立服务器。Tailscale 表示逻辑管理网络，而非所有流量必须经过的中心网关。

## 3. 节点架构（Node Architecture）

### 3.1 控制节点（Control Nodes）

| 节点 | 部署位置 | 角色 |
| --- | --- | --- |
| bj-01 | 京东云 · 北京 | Primary Control Node |
| Local WSL | 本地工作站 | Secondary Control Node |

bj-01 承担日常 Ansible 自动化运维任务。

本地 WSL 作为开发环境及备用控制节点，在主控制节点不可用时承担必要的运维任务。

主备控制节点采用手动切换机制，不同时对相同节点执行可能产生冲突的变更任务。

### 3.2 受管节点（Managed Nodes）

| 节点 | 云厂商 | 地域 | 配置 |
| --- | --- | --- | --- |
| bj-01 | 京东云 | 北京 | 4C16G |
| tx-01 | 腾讯云 | 广州 | 2C4G |
| tx-02 | 腾讯云 | 广州 | 4C4G |
| tx-03 | 腾讯云 | 广州 | 4C8G |
| bd-01 | 百度云 | 广州 | 2C4G |
| ve-01 | 火山引擎 | 广州 | 4C8G |
| ali-01 | 阿里云 | 广州 | 2C2G |

全部七台云服务器均纳入 Ansible 管理范围。本阶段不对各节点分配 Kubernetes 或其他业务组件角色。

## 4. 网络架构（Network Architecture）

平台采用 Tailscale 构建跨云、跨地域的私有管理网络。

网络按用途划分为：

| 网络 | 用途 |
| --- | --- |
| Public Network | 初始连接、互联网访问及经授权的应急管理 |
| VPC Network | 同一云私有网络内的通信 |
| Management Network | 基于 Tailscale 的跨云运维管理通信 |

Ansible 管理流量采用普通 SSH over Tailscale，由控制节点连接各受管节点，不要求受管节点之间具有无条件相互访问的权限。

备用控制节点应具备独立的管理网络访问能力，不依赖 bj-01 转发 SSH 流量。

本阶段的 Tailscale 网络定位为基础设施管理网络，不预先决定后续 Kubernetes Pod Network 或 Service Network 的实现方案。

## 5. 配置管理架构（Configuration Management）

平台采用 Ansible Push 模型，由控制节点主动连接受管节点并执行配置任务。

所有可版本化的基础设施配置统一存放于 Git Repository，包括：

- Inventory：主机资源及分组定义。
- Playbooks：运维任务编排。
- Roles：可复用的配置管理逻辑。
- Variables：公共配置及节点差异化配置。

主控制节点和备用控制节点使用相同版本的项目代码及兼容的 Ansible 运行环境。

通用操作系统配置与后续组件专用配置保持分离，优先使用声明式 Ansible Module，并保证配置任务具备幂等性。

## 6. 安全架构（Security Architecture）

- 控制节点采用 SSH 公钥认证访问受管节点。
- 主备控制节点分别管理独立的认证凭据。
- 通过受控的权限提升机制执行需要特权的操作。
- 保留 SSH Host Key 校验机制。
- 通过 Tailscale 访问策略限制管理网络访问范围。
- 私钥、密码、Token 及其他认证凭据不得存入 Git Repository。
- 保留独立的应急管理通道，防止管理网络故障导致服务器失联。

## 7. 可用性与故障恢复（Availability & Recovery）

本阶段采用单主控制节点、独立备用控制节点的架构。

当 bj-01 不可用时，本地 WSL 可以手动接管其余可达节点的运维任务。

该架构不提供 Ansible 控制节点的自动故障转移，也不保证现有业务服务的高可用性。

若 Tailscale 管理网络不可用，可通过预先验证并授权的备用访问通道进行故障恢复。

## 8. 架构边界与限制（Limitations）

- 当前架构仅覆盖基础设施初始化与自动化管理。
- 尚未引入 Kubernetes 集群、CI/CD 平台及业务中间件。
- 跨地域网络延迟及公网带宽可能影响批量运维任务效率。
- 控制节点切换采用人工操作，不具备自动接管机制。
- 管理网络连通性、权限策略及实际初始化结果需要在实施阶段完成验证。
