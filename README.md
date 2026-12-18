# DeepSeek Harness · Windows x64

DeepSeek Harness 桌面版的 Windows x64 镜像分发仓库。文件通过 [Releases](../../releases) 提供，本仓库不包含任何个人数据、登录凭据或会话记录。

> 当前最新版本：`0.3.0-rc.4`（2026-12-17 发布）

## 下载

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `deepseek-harness-0.3.0-rc.4-win-x64.exe` | 312,770,288 B (298.28 MiB) | 官方安装包，双击按向导安装 |
| `DeepSeek-Harness-0.3.0-rc.4-win-x64.rar` | 301,546,850 B (287.58 MiB) | 免安装版：安装目录原样打包（8036 个文件，解压后约 1.1 GB），解压后双击 `DeepSeek Harness.exe` 运行 |

旧版本仍保留在 Releases 中：[v0.3.0-rc.1](../../releases/tag/v0.3.0-rc.1)、[v0.2.2-rc.5](../../releases/tag/v0.2.2-rc.5)

## SHA256 校验

```text
3fecf421897df50603e2a559ca900212b5274d629ab2621dba8c64478a5d2e0f  deepseek-harness-0.3.0-rc.4-win-x64.exe
b86b2b8dc9b3bcdb7b31be020045037d3653538eef90329159cec3d84f7754f5  DeepSeek-Harness-0.3.0-rc.4-win-x64.rar
```

PowerShell 校验：

```powershell
Get-FileHash -Algorithm SHA256 '.\deepseek-harness-0.3.0-rc.4-win-x64.exe'
```

安装包的 SHA512 与官方更新源 `download.deepseek.com` 发布的值一致，可据此确认未经改动。

## 免安装版说明

- 内容为本机 0.3.0-rc.4 安装目录原样打包（8036 个文件，解压后约 1.1 GB），自带 Electron 运行时、Node、pnpm、Python 3.12 运行时（含 numpy / pandas / openpyxl / python-docx 等），目标电脑无需预装 Node 或 Python。
- 系统要求：Windows 10 / 11 64 位。原生模块仅带 `win32-x64`（koffi、sharp、node-pty、libreoffice-kit），ARM64 设备只能靠 x64 模拟运行，未验证。
- 放置目录需可写，不要放 `Program Files`、只读盘或写保护的 U 盘；路径含空格无影响。
- 开始菜单/桌面快捷方式、卸载注册表项、`dsh` 命令的 PATH 登记都不在包内，需要的话在应用内重新登记。
- 个人配置、登录凭证、会话历史位于 `%USERPROFILE%\.dsh`，不随包分发；新机器首次启动需重新登录。
- 内置自动更新指向 nightly 通道，副本的更新行为不保证与正常安装一致，建议当固定版本使用。

## 版本信息

- 版本：`0.3.0-rc.4`（预发布版本，nightly 通道，2026-12-17 发布）
- 安装包数字签名：`Hangzhou DeepSeek Artificial Intelligence Co., Ltd.`（证书有效）
- 免安装版主程序签名同上

## 免责声明

本仓库为非官方镜像，与杭州深度求索人工智能有限公司无隶属或授权关系，文件版权归其所有者。请优先从官方渠道获取最新版本，并遵守相关服务条款。使用本仓库文件产生的风险由使用者自行承担。
