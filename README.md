# 驿满连接

面向公司授权用户的 Windows 客户端，通过 **WireGuard 分流 VPN** 连接公司业务。原生 WPF 界面，使用 V3 账号登录，无需手动导入 VPN 配置。

## 下载

**当前版本：2.1.5**

[下载驿满连接 2.1.5 主安装包](https://115.29.198.8/api/v1/vpn/downloads/2.1.5)

| 项目 | 内容 |
| --- | --- |
| 文件 | `YimanConnect-2.1.5.exe` |
| 大小 | 22,178,999 字节 |
| SHA256 | `9f8f4c4e69436cfb6becae8760e092f7e38f0d2a889269b1b327d0e227732bd4` |
| 系统 | Intel / AMD 64 位 Windows 10、Windows 11 |
| 运行库 | .NET Framework 4.8 |

主安装包已内置 WireGuard，会检查并按需安装。**WireGuard 单独 MSI 仅供排障或管理员手动安装使用，正常安装不需要先运行它。**

本仓库的 [GitHub Releases](https://github.com/aufrichttang/yiman-connect-releases/releases) 保留 2.0.x 历史试点包和发布说明；这些旧包不是当前首选版本。最新版请使用上方官方下载地址。

## 安装与使用

1. 下载并运行主安装包，按 Windows 提示确认管理员授权。
2. 安装完成后打开“驿满连接”。
3. 使用已获授权的公司 V3 账号密码登录。
4. 等待公司连接建立，再从首页打开所需业务。

客户端提供代码仓、代码发布、交能融合平台、公司数据库、充电数仓、GW 数据库、调班系统、百炼和电力市场入口。各业务系统仍使用自己的账号、密钥和权限，安装包不包含员工私钥、业务密码或 API Key。

如需核对下载文件，可在 PowerShell 中运行：

```powershell
Get-FileHash .\YimanConnect-2.1.5.exe -Algorithm SHA256
```

结果应与上表中的 SHA256 一致。

## 主要功能

- 自动检查更新，保留登录和连接偏好。
- 按公司授权分流业务流量，不主动改变其他 VPN 的全局模式。
- 登录页和首页提供“修复连接”，可在授权后重启或修复后台服务。
- 适配 FlClash 规则模式，复查公司线路绑定并提供冲突诊断。
- 支持导出诊断日志，便于排查服务、网卡、DNS、路由和代理状态。

## 常见问题

### 无法登录

请确认使用的是已获授权的 V3 账号。新账号默认不代表已开通 VPN，客户端也不能绕过服务端授权。

### 已登录但无法连接

点击主窗口顶部的“修复连接”，按提示确认管理员授权，然后等待后台服务、公司连接和代理规则检查完成。手动断开后，客户端会保留暂停意愿；需要恢复时可显式点击连接。

### 如何导出诊断日志

在设置中选择“导出诊断日志”。报告保存在：

```text
%LOCALAPPDATA%\YimanConnect\Diagnostics\Exports
```

也可在命令行执行只读导出：

```powershell
YimanConnect.exe --export-diagnostics <报告路径.md>
```

诊断信息可能包含本机网络环境，分享前请先检查内容。

### Windows Installer 错误 1601

这通常表示 Windows Installer 服务异常。需要先修复系统安装服务，备用 WireGuard MSI 无法绕过该依赖。

### 安全软件报警

2.1.3 曾因 `Network.ps1` 被报告为 Trojan.Generic 而撤回，不建议继续安装或使用该版本。不要通过关闭安全防护、恢复已隔离文件来绕过排查；请保留报警信息并联系维护者。

## 验证范围

2.1.5 已通过 291 项隔离检查，安装包签名清单、大小和 SHA256 已核验。2026-11-17 推送时，三台在线设备回报升级成功，两台离线设备待接收；该记录只是当时的状态快照。

以下事项仍需独立实机验收，不能由隔离测试、安装器退出码、VPN 网卡状态或升级成功替代：

- 业务系统的真实账号登录与权限；
- “修复连接”的真实 UAC、服务修复及 FlClash 规则回滚；
- 整机重启、断网恢复、卸载清理和安全软件兼容；
- 此前服务重装超时、安装文件缺失和服务注册项消失的根因排查。

网络可达或 WireGuard 握手成功，只说明对应网络路径可用，不代表完整业务验收通过。

## 发布记录

- [全部 GitHub Releases](https://github.com/aufrichttang/yiman-connect-releases/releases)
- [2.0.6 历史发布说明](https://github.com/aufrichttang/yiman-connect-releases/releases/tag/v2.0.6)
