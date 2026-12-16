# 开发日志

> 规则：每次开发会话结束前在**顶部**追加一条记录（最新的在最上面），写明：日期、阶段、目标、完成内容、关键决策、问题/风险、下一步。相关提交、需求编号与里程碑标签一并记录，保证过程可追溯。
>
> 需求编号见 [方案总览](00-overview.md) 第 4 节；决策记录见 `docs/adr/`。

---

## 2026-12-16 · 应用户要求关闭本机虚拟化（缓解发热）

- 用户反馈电脑偶发升温，要求先关闭虚拟化。检查发现当前无 Docker/WSL 虚拟机在运行（仅 com.docker.service、wslservice 空闲进程），VBS 状态为运行中，`hypervisorlaunchtype=Auto`。
- 已执行：停止 Docker Desktop（未运行）与 `wsl --shutdown`；`bcdedit /set hypervisorlaunchtype off`；DISM 禁用 `HypervisorPlatform`、`VirtualMachinePlatform`、`Microsoft-Hyper-V-All`（退出码 0/0/3010）；保留 `Microsoft-Windows-Subsystem-Linux` 功能开关、WSL 包与 Docker Desktop 安装，数据和代码不受影响。
- 当前状态：三个虚拟化相关功能 Disabled，`hypervisorlaunchtype=Off`，`RebootPending=True`；需重启后生效。重启后应满足：`HypervisorPresent=False`、VBS 不再运行；WSL2/Docker Desktop 暂不可用，CF 的 ACE 环境兼容性相应更好。日后需要恢复虚拟化时：重新启用这三个功能并 `bcdedit /set hypervisorlaunchtype auto`。
- **附带观察**：关闭前 CPU 占用最高的是 Windows Defender（MsMpEng）与 OpenCode 本身，虚拟化处于空闲状态；空闲时虚拟化本身不太可能是主要发热源，若重启后仍发热，需进一步排查 CPU 占用、电源计划、散热灰尘/硅脂与电池健康。

---

## 2026-12-15 · 卸载腾讯电脑管家并重启后 AF_HYPERV 仍失败

- 已通过自带卸载程序卸载腾讯电脑管家并重启；确认 QQPC/Uninst 进程、服务、驱动、安装目录与卸载项均已清除。
- 重启后复测：`HypervisorPresent=True`，**AF_HYPERV Socket 仍报 WSAEAFNOSUPPORT** → 排除腾讯电脑管家/TAO 加速驱动导致。用户可按需重新安装电脑管家。
- 补充核对：`HKLM\SYSTEM\CurrentControlSet\Services\Winsock\Parameters\Transports` = REG_MULTI_SZ（Tcpip, Tcpip6, afunix, Psched, vmbus, RFCOMM，含 vmbus）；Winsock 目录 14 条；HelperDllName 正常；当前无非微软网络过滤类内核驱动（仅硬件/OrayVGC/ViGEmBus/Nahimic 等）。
- **结论**：Windows 本机 AF_HYPERV/Hyper-V Socket 系统级故障，常规手段（注册表修复、功能重装、SFC/DISM、Winsock 重置、移除第三方安全/加速驱动）均未修复；WSL2 与 Docker Desktop（WSL2 后端及 Docker VMM 后端的 vsock 文件服务）都依赖它，继续尝试收益很低。
- **待用户选择**：A. Windows 就地修复安装（保留文件与应用，需匹配 ISO，推荐用于保留原 WSL2+Docker Desktop 方案）；B. Hyper-V Linux 虚拟机 + Docker Engine（不动系统，Hyper-V 可用，需多维护一层 VM）；C. Windows 原生部署（不启用 Hyper-V，对 CF/ACE 最省心，但与未来云容器环境有差异）。

---

## 2026-12-15 · 已临时卸载腾讯电脑管家，待重启验证 AF_HYPERV

- 用户授权临时卸载腾讯电脑管家（不影响 CF 的 ACE 反作弊组件）。
- 通过自带卸载程序 `C:\Program Files (x86)\Tencent\QQPCMgr\18.4.31640.301\Uninst.exe` 卸载；遇到“卸载电脑管家将使电脑失去保护…是否继续卸载？”对话框，用 Win32 `BM_CLICK` 点击“是”，卸载进度完成后窗口自动关闭。
- 验证：卸载注册表项消失，`QQPCMgr` 安装目录已删除，QQPC/Uninst 进程与腾讯驱动服务不再运行；**当前未重启前 AF_HYPERV 仍失败**（驱动可能仍驻留内核，需重启确认）。
- 下一步：重启 → 复测 AF_HYPERV → 若恢复则继续 WSL 发行版安装与 Docker Desktop WSL2 后端验证；若仍失败，则腾讯驱动不是原因，回到 Windows 修复/替代方案选项。

---

## 2026-12-15 · 新线索：腾讯电脑管家/加速器内核驱动可能拦截 AF_HYPERV

- 按用户要求继续排查 WSL2；已核对系统版本（Win10 企业版 22H2 19045）、CPU 虚拟化、WSL/VMP/Hyper-V 功能、WSL 3.0.5 默认版本 2 均满足；报错为 `0x8007273f`（AF_HYPERV 本地 Socket 创建失败），并非豆包清单中的 `0x80370102` / `0x8007019e`。
- 已为 Store 版 WSL 执行 `WSCSetApplicationCategory`（wsl.exe 等预设 `PermittedLspCategories=0x80000000`）；`wsl --install -d Ubuntu` 因当前 Clash 为直连模式无法访问 raw.githubusercontent.com（`WININET_E_CANNOT_CONNECT`），尚未到建 VM 阶段。
- 检查已加载内核驱动：发现腾讯电脑管家/加速器组件 `TAOAcceleratorEx64_ev.sys`、`TAOKernelEx64_ev.sys`、`TFsFltX64_ev.sys`、`QMUdisk64_ev.sys`、`QQSysMonX64_EV.sys`、`TSSysKit64_EV.sys`、`QQPCHW-x64_ev.sys` 均在运行（另有 WeGame、AntiCheatExpert 已安装）；腾讯网游加速组件与 WSL2 冲突有公开案例（microsoft/WSL #4177）。
- 尝试停止驱动：TAOAccelerator、Tsnethlpx64 已停止；QQPCMgr 有自我保护，`QQPCRTP` 无法结束，`QMUdisk/QQSysMonX64/TAOKernelDriver` 无法停止，修改 `TAOKernelDriver` 注册表 Start 被拒绝访问。需用户在腾讯电脑管家中退出/关闭自我保护或临时卸载后复测。
- **下一步**：用户手动关闭/退出腾讯电脑管家（或临时卸载）并重启 → 复测 AF_HYPERV → 若恢复，继续安装 WSL 发行版并切回 Docker Desktop WSL2 后端验证 hello-world。

---

## 2026-12-15 · 功能重置后 AF_HYPERV 仍失败，环境方案待用户选择

- 第 2 次重启后复测：`HypervisorPresent=True`，Winsock 目录 14 条含 `Hyper-V RAW`，`vmbus\Parameters\Winsock\HelperDllName` 正常，但 PowerShell 创建 AF_HYPERV Socket 仍报 `WSAEAFNOSUPPORT`；WSL2 / Docker 容器仍无法启动。功能卸载重装未解决。
- **与代理无关**：AF_HYPERV Socket 创建在本机内核完成，不经过 TCP/IP、DNS 或代理；Clash 未运行时同样失败。
- 另确认：Clash Verge 当前为“直连”模式 + DIRECT 代理组 + TUN 虚拟网卡，所有流量不经代理节点；这解释了此前直接访问 GitHub / Docker Hub 超时，但不影响 WSL/Docker 的失败。Docker 已配国内镜像源（daocloud / 1ms / xuanyuan），hello-world 镜像可拉取。
- **待用户选择**：A. Windows 就地修复安装（保留文件与应用，推荐，需匹配的 Windows 10 企业版 22H2 ISO）；B. Hyper-V Linux 虚拟机 + Docker Engine（绕开 WSL/AF_HYPERV，维护多一层 VM）；C. Windows 原生部署（不用 Docker/WSL，和未来云环境有差异，不推荐）。

---

## 2026-12-15 · 虚拟化功能重置（第 2 步：已重新启用，待重启）

- 第 1 次重启后确认 `HypervisorPlatform`、`VirtualMachinePlatform`、`Microsoft-Hyper-V-All` 均为 Disabled。
- 已重新启用三个功能（`/all /norestart`），退出码 0 / 3010 / 3010；当前状态均为 Enabled，`RebootPending=True`。
- 功能重置后 `vmbus\Parameters\Winsock` 键仍在；`HelperDllName` 已恢复为 `REG_EXPAND_SZ`、数据 `%SystemRoot%\System32\wshhyperv.dll`；Winsock 目录仍为 14 条含 `Hyper-V RAW`。
- **待办**：用户重启 #2 → 复测 AF_HYPERV → 启动 Docker Desktop → `hello-world` 验证；若仍失败，再评估 Windows 就地修复升级或替代方案。

---

## 2026-12-15 · 虚拟化功能重置（第 1 步：已禁用，待重启）

- **重启后复测**：AF_HYPERV Socket 仍失败（`WSAEAFNOSUPPORT`）；Winsock 目录 14 条含 `Hyper-V RAW`，`vmbus\Parameters\Winsock\HelperDllName` 已生效；PowerShell 进程创建 Socket 后仅加载 `mswsock.dll`，未加载 `wshhyperv.dll`。hvsocket.sys、hvsocketcontrol.sys、vmbusr.sys 均已加载，Hyper-V RAW 目录条目与正常系统导出比对仅 1 个字节差异（偏移 296，位于协议名缓冲区，无影响）。
- **下一步（WSL 维护者建议的功能重置）**：通过 DISM 禁用 `HypervisorPlatform`、`VirtualMachinePlatform`、`Microsoft-Hyper-V-All`，退出码 0 / 0 / 3010，`RebootPending=True`，功能状态均为 Disabled。
- **计划**：重启 #1 → 确认功能禁用 → 重新启用这三个功能（/all /norestart）→ 重启 #2 → 复测 AF_HYPERV → 启动 Docker Desktop 验证 hello-world。若仍失败，则评估 Windows 就地修复升级或退回到不依赖 WSL/AF_HYPERV 的替代方案。

---

## 2026-12-15 · 根因定位：Hyper-V RAW / vmbus 注册缺失，已修复待重启

- **Docker Desktop 已以 Docker VMM 后端运行**：`settings-store.json` 设 `EngineTypeWindows=docker-vmm` 后引擎启动成功（Server 29.10.1，Compose v5.8.1）；资源限制 `MemoryMiB=6144`、`Cpus=6`（`docker info` 显示 6 GB / 6 核）；`daemon.json` 配置镜像加速（`docker.m.daocloud.io`、`docker.1ms.run`、`docker.xuanyuan.me`），`OverrideProxyExclude` 排除镜像域名；重启后 Clash Verge 未自启，已手动启动以恢复本机网络代理。
- **容器启动问题**：`docker run hello-world` 镜像拉取成功，但容器停在 `Created`、`docker start` 挂起；`docker desktop logs` 显示 `grpcfuse fileserver: listening on vsock:4099: An address incompatible with the requested protocol was used.`，根因仍是 AF_HYPERV Socket 不可用（WSL 与 Docker VMM 均依赖它）。
- **排查与修复**：
  - 启用 `HypervisorPlatform`（Windows Hypervisor Platform）；`sfc /scannow` 与 `DISM /RestoreHealth` 完成，修复了部分系统文件，但未解决 AF_HYPERV。
  - 发现 `HKLM\SYSTEM\CurrentControlSet\Services\Winsock2\Parameters\Protocol_Catalog9` 缺少“Hyper-V RAW”提供程序条目（`netsh winsock reset` 后从 14 条变 13 条，旧目录备份在 `Protocol_Catalog_Before_Reset`）。已将重置后的目录备份到 `D:\Docker\setup\winsock-Protocol_Catalog9-after-reset.reg`，并把 `Protocol_Catalog_Before_Reset` 复制回 `Protocol_Catalog9`（14 条，含 `Hyper-V RAW`）。
  - 发现 `HKLM\SYSTEM\CurrentControlSet\Services\vmbus` 整个注册表键缺失，导致 mswsock 无法读取 `Parameters\Winsock\HelperDllName`（应加载 `wshhyperv.dll`）。已创建 `HKLM\SYSTEM\CurrentControlSet\Services\vmbus\Parameters\Winsock\HelperDllName = %SystemRoot%\System32\wshhyperv.dll`（REG_EXPAND_SZ）。
  - 参考：microsoft/WSL issues #41527、#13714、#42414；#41527 类似案例与注册表/Winsock 配置损坏有关。
- **待办**：重启使 Winsock 目录与 HelperDllName 生效 → 复测 AF_HYPERV Socket → 启动 Docker Desktop → 运行 hello-world 验证容器启动 → 确认 Docker 数据盘位置 → 完成环境验收；若仍失败，下一步禁用/重启/重新启用 VirtualMachinePlatform 与 Hyper-V，或修复安装 Windows。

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
