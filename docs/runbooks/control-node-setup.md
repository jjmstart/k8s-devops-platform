# Control Node Setup — Ansible 控制节点准备

| 项目 | 内容 |
| --- | --- |
| Runbook ID | RB-001 |
| 适用版本 | v0.1.0 |
| 对应阶段 | Phase 1 — Control Node Setup |
| 执行对象 | bj-01、Local WSL |
| 状态 | Draft / 未执行 |

## 1. 目的（Purpose）

准备 Ansible 主控制节点与备用控制节点，为后续 SSH 管理、主机预检查和服务器初始化建立统一的运行环境。

- 主控制节点：`bj-01`，承担日常自动化运维。
- 备用控制节点：本地 WSL，主控制节点不可用时可接管运维。

目标与架构分别参见 [v0.1.0 Roadmap](../roadmap/v0.1.0.md) 和 [System Architecture](../architecture/overview.md)。

## 2. 前置条件（Prerequisites）

- 能通过已授权的方式访问 `bj-01`，并使用本地 WSL。
- 两个环境均具有安装所需软件的权限。
- 已确认 Ubuntu 版本、可用磁盘空间及现有业务服务。
- 可以访问配置的软件包源；仓库同步时需具备 Git 仓库访问权限。
- 已了解主节点现有 Ansible 环境，避免覆盖其他项目使用的版本。

本手册不修改 SSH 服务、防火墙、路由或 Tailscale 配置，不分发 SSH 密钥，也不初始化其他六台云服务器。

## 3. 执行步骤（Procedure）

### 3.1 检查当前环境

**执行位置：** bj-01、Local WSL，分别执行。

```bash
hostname
cat /etc/os-release
uname -m
df -h /
free -h
whoami

command -v python3
command -v ansible
command -v git
command -v ssh
```

在 bj-01 检查现有服务和管理权限：

```bash
systemctl list-units --type=service --state=running
sudo -l
```

如果 Ansible 已安装，先记录 `ansible --version` 的输出及安装来源，不要直接覆盖现有环境。如果磁盘空间不足、软件包源异常或现有业务存在风险，先停止并排查。

### 3.2 安装控制节点所需工具

**执行位置：** bj-01、Local WSL（确认均为采用 APT 管理软件包的 Ubuntu 环境后）。

本手册采用 Ubuntu APT 软件包作为初始安装方案，此方案简单易维护，但不同发行版的软件包版本可能不同。安装前确认主、备环境可以采用兼容版本；已有独立 Ansible 环境时，优先评估复用。

先更新软件包索引并预览安装影响：

```bash
sudo apt update
apt-cache policy ansible
sudo apt-get -s install ansible git python3 openssh-client
```

检查预览结果，确认不会移除或意外替换现有业务依赖的软件包后，再安装：

```bash
sudo apt install ansible git python3 openssh-client
```

本阶段不执行全系统升级，不需要安装 SSH Server，也不修改 SSH 服务配置。

### 3.3 验证工具安装

**执行位置：** 两个控制节点。

```bash
ansible --version
ansible-playbook --version
git --version
python3 --version
ssh -V
```

记录实际 Ansible Core 版本、Python 版本和 Ansible 可执行文件路径。主、备控制节点优先采用相同的 Ansible Core 版本；若版本不一致，应先完成兼容性检查，再继续使用同一份项目代码。

在两个节点分别执行本地功能测试：

```bash
ansible localhost -i localhost, -c local -m ansible.builtin.ping
```

预期返回 `SUCCESS` 和 `"ping": "pong"`。这里测试的是 Ansible 本地运行及 Python 模块执行能力，并不是 ICMP Ping，也不能证明远程 SSH 连通。

### 3.4 同步项目仓库

**执行位置：** bj-01。

待本项目完成 Git 初始化并建立可访问的远程仓库后，使用经核对的仓库地址克隆：

```bash
mkdir -p ~/projects
cd ~/projects
git clone <repository-url> k8s-devops-platform
cd k8s-devops-platform
git status --short
git rev-parse HEAD
```

将 `<repository-url>` 替换为实际授权的 Git 仓库地址后再执行。若目标目录已有项目，检查工作区及分支状态，并在不覆盖未提交修改的前提下同步，不重复克隆。

在 WSL 的现有项目目录中同样运行：

```bash
git status --short
git rev-parse HEAD
```

确认后续部署时两端使用同一份已审查的项目代码（Git commit）。如果远程仓库尚未建立，本步骤暂记为未完成，不将其视为已同步。

### 3.5 验证项目 Inventory 能够解析

**执行位置：** 已同步项目的控制节点，在项目根目录执行。

```bash
cd ansible
ansible-inventory -i inventory/hosts.yaml --graph
```

预期可以解析 `servers` 组，包含资源清单中的七台服务器。

此步骤仅检查 Inventory 结构，不连接远程节点。实际 SSH 用户、Host Key、公钥认证、sudo 权限及连通性将在 Phase 2 验证。

## 4. 验收标准（Verification）

| 验收项 | 通过条件 | 结果 |
| --- | --- | --- |
| 环境检查 | 两个控制节点的资源、OS 和权限已核对 | 待验证 |
| 工具安装 | Ansible、Python、Git、SSH Client 可正常运行 | 待验证 |
| 本地功能 | 两个控制节点的 Ansible Local Ping 均返回 pong | 待验证 |
| 版本一致性 | 已记录实际版本，主备环境兼容 | 待验证 |
| 代码同步 | 主备使用同一份已审查的项目代码 | 待验证 |
| Inventory | 七台服务器均能被正常解析 | 待验证 |

所有验收项通过后，进入 Phase 2 — SSH Bootstrap & Inventory。

## 5. 故障排查（Troubleshooting）

| 现象 | 排查方向 |
| --- | --- |
| APT 无法下载软件包 | 检查 DNS、网络、APT 软件源和代理配置，不绕过签名校验 |
| Ansible command not found | 检查安装结果、PATH 以及是否使用了独立 Python 环境 |
| Local Ping 失败 | 检查 Python 解释器路径、Ansible 安装和完整错误输出 |
| 主备版本不一致 | 检查软件源和安装方式，选择兼容版本后重新验证 |
| Git 克隆失败 | 核对仓库地址、访问权限、认证方式及网络状态 |
| Inventory 无法解析 | 检查文件路径、YAML 缩进和 Inventory 结构 |

## 6. 恢复方案（Recovery）

- 如果软件包安装异常，停止后续操作，记录 APT 输出并检查 `/var/log/apt/history.log`；根据实际变更评估恢复方案。
- 如果新环境与现有 Ansible 项目冲突，保留原环境，考虑使用独立 Python 虚拟环境隔离，不直接卸载共享依赖。
- 如果仓库同步失败，保留原有工作目录和未提交修改；不使用强制覆盖或重置方式处理。
- 如果 bj-01 不可用，可继续在 WSL 准备本地开发环境；完整备用接管能力须在后续阶段经验证后才能确认。

## 7. 执行记录（Execution Record）

| 记录项 | bj-01 | Local WSL |
| --- | --- | --- |
| 执行时间 | 待填写 | 待填写 |
| 操作系统版本 | 待核对 | 待核对 |
| Ansible Core 版本 | 待填写 | 待填写 |
| Python 版本 | 待填写 | 待填写 |
| Git commit | 待填写 | 待填写 |
| Local Ping | 待验证 | 待验证 |
| 异常及处理结果 | 待填写 | 待填写 |

> 只记录实际执行和验证结果，不记录密码、私钥或 Token。
