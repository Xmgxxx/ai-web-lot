# 开发日志

> 规则：每次开发会话结束前在**顶部**追加一条记录（最新的在最上面），写明：日期、阶段、目标、完成内容、关键决策、问题/风险、下一步。相关提交、需求编号与里程碑标签一并记录，保证过程可追溯。
>
> 需求编号见 [方案总览](00-overview.md) 第 4 节；决策记录见 `docs/adr/`。

---

## 2026-12-15 · WSL 创建 VM 报 0x8007273f，已执行 Winsock 重置待重启

- **状态**：第二次重启后 `HypervisorPresent=True`、`RebootPending=False`，Hyper-V 已正常加载；但 WSL 创建虚拟机仍失败。
- **错误**：`Wsl/Service/RegisterDistro/CreateVm/0x8007273f`（“使用了与请求的协议不兼容的地址”）；Docker Desktop 的 WSL2 后端导入 `docker-desktop` 发行版时同样报错，并弹出 “There was a problem with WSL” 对话框。
- **诊断**：用 PowerShell 直接创建 AF_HYPERV（AddressFamily 34）Socket 同样失败，说明是 Windows 的 Hyper-V Socket 子系统问题，不是 Docker 或项目代码问题。`hvhost` 已启动、`vmcompute`/`hns`/`hvsocketcontrol` 驱动均正常，问题依旧。
- **处理**：停止 Docker Desktop，执行 `netsh winsock reset`（成功重置 Winsock 目录）；该操作需要重启后生效。重启前 AF_HYPERV Socket 仍失败，属预期。
- **下一步**：重启 → 复测 AF_HYPERV Socket → 启动 Docker Desktop；若仍失败，再按 WSL 官方建议禁用/重启/重新启用 VirtualMachinePlatform 与 Hyper-V，或考虑 Windows 就地修复；Docker 侧可评估 Docker VMM 后端作为备选。
- **GitHub**：本地文档已推送；最新提交见仓库。

---

## 2026-12-15 · Docker Desktop 已安装，等待第二次重启生效

- **WSL2**：重启后 `wsl --version` 为 3.0.5.0，内核 6.18.58.1-1，默认版本 2；WSL、虚拟机平台、Hyper-V 相关功能均已启用。
- **Docker Desktop**：安装包以 all-users 模式静默安装到 `D:\Docker\Docker`，数据根目录指定为 `D:\Docker\wsl`，安装退出码 0；已启动 Docker Desktop。
- **当前阻塞**：Docker 引擎启动失败，日志报 `HCS_E_HYPERV_NOT_INSTALLED`；检查到 `HypervisorPresent=False`，且 `HKLM:\...\Component Based Servicing\RebootPending = True`。说明 Hyper-V 虚拟机监控程序组件仍需**再重启一次**才能加载。
- **GitHub**：SSH 公钥已由用户添加到 GitHub，`ssh -T git@github.com` 认证成功；已推送 `main` 分支到 `https://github.com/Xmgxxx/ai-web-lot`（3 个提交：`bf0dc30`、`af3ba0e`、`e2bc7de`），GitHub API 已确认提交者都是 `Xmgxxx`。
- **待办**：再重启一次 → 确认 `HypervisorPresent=True` → 启动 Docker Desktop，等待引擎 → 验证 `docker version` / `docker compose version` / 拉取测试镜像 → 若 WSL 数据盘导入成功，检查 `D:\Docker\wsl` → 完成 M0 环境验收。

---

## 2026-12-15 · M0 环境准备：启用 WSL2、准备 Docker Desktop 安装（待重启）

- **用户决定**：同意安装 Docker Desktop + WSL2，安装/数据放 D 盘；GitHub 仓库沿用 `Xmgxxx/ai-web-lot`；提交身份改为 GitHub 身份。
- **WSL2 准备**：
  - 通过 DISM 启用 `Microsoft-Windows-Subsystem-Linux` 与 `VirtualMachinePlatform`（退出码 3010，需重启生效）；未启用 Hyper-V。
  - 通过 winget 下载 WSL 3.0.5 MSIX 到 `D:\Docker\setup` 并 `Add-AppxPackage` 安装成功（重启后 `wsl --version` 应显示 3.0.5）。
  - 写入 `%USERPROFILE%\.wslconfig`：memory=8GB、processors=6、swap=4GB。
- **Docker Desktop 准备**：
  - winget 下载 Docker Desktop 4.102.0 安装包到 `D:\Docker\setup\Docker Desktop_4.102.0_Machine_X64_exe_en-US.exe`（已校验哈希）；尚未执行安装，待重启后进行。
  - 计划安装命令：`install --quiet --accept-license --backend=wsl-2 --installation-dir=D:\Docker\Docker --wsl-default-data-root=D:\Docker\wsl --always-run-service --no-windows-containers`。
  - 已建目录：`D:\Docker\setup`、`D:\Docker\Docker`、`D:\Docker\wsl`。
  - 说明：WSL 系统组件（MSIX）由 Windows 安装在 C 盘 `C:\Program Files\WindowsApps`，无法改盘；Docker Desktop 程序与 Docker 数据盘放 D 盘。
- **Git / GitHub**：
  - 仅本仓库设置 `user.name=Xmgxxx`、`user.email=63337870+Xmgxxx@users.noreply.github.com`；用 `git filter-branch` 重写已有两次提交的作者/提交者；全局 Gitee 身份与配置保持不变。
  - 添加远端 `origin`，使用 SSH 地址 `git@github.com:Xmgxxx/ai-web-lot.git`；生成专用 ed25519 密钥 `~/.ssh/id_ed25519_github`，`~/.ssh/config` 将 `github.com` 指向 `ssh.github.com:443`（本机直连 `github.com` HTTPS TLS 握手失败，而 443 端口 TCP 可达）。公钥待用户在 GitHub 添加后推送；当前 SSH 测试返回 `Permission denied (publickey)`（预期）。
  - 重写后的历史提交：`bf0dc30`（初版方案）、`af3ba0e`（方案 v0.2）。
- **待办**：用户保存工作并重启电脑 → 验证 WSL 3.0.5 → 安装 Docker Desktop 到 D 盘 → 启动并验证 `docker version` / `docker compose version` → 用户添加 SSH 公钥后 `git push -u origin main` → 进入 M0 编排骨架。

---

## 2026-12-15 · 方案确认与接入准备（v0.2）

- **阶段**：M0 方案阶段（待 Docker 安装决定）。
- **用户确认**：
  - 路线 A 自研。
  - 设备原生支持 MQTT，10 台以内，上报间隔 1–10 秒/参数；真实设备接入前用模拟器；当前 WiFi 定位，后期 GPS。
  - 网络：移动随身 WiFi，电脑与设备连同一 WiFi，电脑可上外网；地图用在线瓦片。
- **本机环境检查（只读）**：
  - Windows 可选功能 WSL、VirtualMachinePlatform、Hyper-V 均未启用；`wsl.exe` 为旧版 inbox，无 Linux 发行版；虚拟化固件已开启。安装 Docker Desktop 需先启用 WSL2 相关功能并重启一次。
  - 当前 WLAN：`192.168.0.78`，网关 `192.168.0.1`。随身 WiFi 下需固定服务器 IP，并验证客户端隔离与防火墙“专用网络”放行。
- **Git / GitHub 检查（未改动全局配置）**：
  - 全局配置：`user.name=Wumaoyingbi`、`user.email=2113174142@qq.com`；`credential.helper=manager-core`（系统级另有 `manager`）；`credential.https://gitee.com.provider=generic`；Windows 凭据管理器已有 `git:https://gitee.com` 条目。凭据按主机保存，后续配置 GitHub 不会覆盖 Gitee 凭据。
  - `.gitconfig` 已备份到 `C:\Users\Administrator\.gitconfig.bak-20261215`（不含密码/令牌）。
  - 截图显示 GitHub 仓库实际为 `Xmgxxx/ai-web-lot`（Public）；API 查询 `ai-web-iot` 返回 404、`ai-web-lot` 返回 200，待确认仓库名。
  - 连通性：`api.github.com` 正常（200），但 `github.com` HTTPS 与 `git ls-remote` 当前 TLS 握手失败，推送前需排查（代理 / SSH over 443 等）。
- **文档更新**：方案升至 v0.2；时序表改为按报文一行的 JSONB 宽表（最坏 10 条/秒 ≈ 86.4 万行/天），原始遥测默认保留 30 天；补充 WiFi 定位/GPS 字段、随身 WiFi 部署与 GitHub 接入说明；待确认项更新。
- **待办**：等待用户决定是否安装 Docker Desktop + WSL2；确认仓库名与 GitHub 认证方式；随后进入 M0。

---

## 2026-12-15 · M0 方案阶段（草案，v0.1）

- **目标**：调研开源方案，结合现有电脑与局域网条件，给出平台功能规划、技术架构、实施路线与文档/版本管理规范；不写业务代码。
- **完成内容**：
  - 检查本机环境：Ryzen 7 5800H / 32 GB / Win10 / 局域网 IP `192.168.0.78`；已装 Git、Node 24、Python 3.10、Java 17、VS Code；未装 Docker。
  - 调研并对比 ThingsPanel、FastBee、ThingsBoard、JetLinks，记录技术栈、许可证与适配判断。
  - 编写 [docs/00-overview.md](00-overview.md)（v0.1 草案）：目标与边界、功能规划（含需求编号）、技术架构、MQTT/物模型/命令/权限/地图/安全等关键设计、部署方案、研发追溯机制、里程碑与风险。
  - 初始化本地 Git 仓库，提交文档基线；编写 `README.md` 与 `.gitignore`；GitHub 远端暂未配置。
- **关键决策（待确认）**：
  - 推荐路线 A：自研轻量业务层（FastAPI + Vue3）+ 成熟开源基础设施（EMQX + PostgreSQL/TimescaleDB + Nginx），全部用 Docker Compose 编排。
  - 推荐 MVP 采用模块化单体，不引入 Redis/微服务/K8s；预留拆分为独立采集进程的边界。
  - 功能上补齐原需求未覆盖但平台必备的能力：物模型（属性/事件/服务）、命令回执与超时、设备影子、阈值与离线告警、审计日志、数据保留与备份、设备模拟器。
- **问题 / 风险**：
  - 待用户确认路线、Docker Desktop 安装、真实设备协议（是否原生 MQTT、有无 GPS）、地图是否需要完全离线。
  - Docker 尚未安装，WSL 状态未验证；虚拟化固件已开启。
- **下一步**：用户确认第 1、4 项 → 进入 M0（安装 Docker Desktop + WSL2、建 `docker-compose.yml` 骨架拉起 EMQX 与数据库、细化需求/架构/ADR 文档）。
