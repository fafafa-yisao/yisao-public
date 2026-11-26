# DeepSeek Harness 0.2.2-rc.5 · Windows x64

DeepSeek Harness 桌面版的 Windows x64 镜像分发仓库。文件通过 [Releases](../../releases) 提供，本仓库不包含任何个人数据、登录凭据或会话记录。

## 文件

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `deepseek-harness-0.2.2-rc.5-win-x64.exe` | 299,593,552 B (285.71 MiB) | 官方安装包，双击按向导安装 |
| `DeepSeek.Harness.rar` | 307,128,617 B (292.9 MiB) | 免安装版：完整程序目录打包（7883 个文件，解压后约 1.08 GB），解压后双击 `DeepSeek Harness.exe` 运行 |

> 注：GitHub 会把 Release 附件名中的空格替换为点，实际下载名为 `DeepSeek.Harness.rar`，与本地文件内容完全一致（SHA256 已核对）。

## SHA256 校验

```text
013e28bc8c714749331308386d814108336851914d243aa6bcfd14de1ab30923  deepseek-harness-0.2.2-rc.5-win-x64.exe
8d2468b651dd5680daca51fdb83fad7be2754b0a1cbb243154f79da3942fa309  DeepSeek Harness.rar
```

PowerShell 校验：

```powershell
Get-FileHash -Algorithm SHA256 '.\deepseek-harness-0.2.2-rc.5-win-x64.exe'
```

## 免安装版说明

- 内容与本机安装目录逐文件一致（7883 个文件，路径和大小零差异），自带 Electron 运行时、Node 24.21.0、pnpm 11.28.5、Python 3.12.14（含 numpy / pandas / openpyxl / python-docx 等），目标电脑无需预装 Node 或 Python。
- 系统要求：Windows 10 / 11 64 位。原生模块仅带 `win32-x64`（koffi、sharp、node-pty、libreoffice-kit），ARM64 设备只能靠 x64 模拟运行，未验证。
- 放置目录需可写，不要放 `Program Files`、只读盘或写保护的 U 盘；路径含空格无影响。
- 开始菜单/桌面快捷方式、卸载注册表项、`dsh` 命令的 PATH 登记都不在包内，需要的话在应用内重新登记。
- 个人配置、登录凭证、会话历史位于 `%USERPROFILE%\.dsh`，不随包分发；新机器首次启动需重新登录。
- 内置自动更新指向 nightly 通道，副本的更新行为不保证与正常安装一致，建议当固定版本使用。

## 版本信息

- 版本：`0.2.2-rc.5`（预发布版本）
- 安装包数字签名：`Hangzhou DeepSeek Artificial Intelligence Co., Ltd.`（证书有效）
- 免安装版主程序签名同上。

## 免责声明

本仓库为非官方镜像，与杭州深度求索人工智能有限公司无隶属或授权关系，文件版权归其所有者。请优先从官方渠道获取最新版本，并遵守相关服务条款。使用本仓库文件产生的风险由使用者自行承担。
