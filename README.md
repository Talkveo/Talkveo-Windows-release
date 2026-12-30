# Talkveo PC · Windows

Talkveo（语越）个人版 Windows x64 官方安装包及更新清单。

- [GitHub 最新正式版](https://github.com/Talkveo/Talkveo-Windows-release/releases/latest)
- 下载名称以 `Talkveo-PC-` 开头，以 `-x64-setup.exe` 结尾。请勿运行来自其他来源的同名文件。
- 从 1.0.0 开始，客户端优先检查 [Talkveo 下载站](https://dl.talkveo.com/windows/latest.json)，没有新版或暂时无法访问时再检查 GitHub。

## 首次安装

本版本使用 **Talkveo PC Personal 自签名证书**，Windows 可能提示“未知发布者”或 SmartScreen 警告。请先对照发布页和同版本的 `SHA256SUMS` 核对文件。在 PowerShell 中运行以下命令，将文件名换成实际下载的文件名。

```powershell
Get-FileHash .\Talkveo-PC-1.0.0-x64-setup.exe -Algorithm SHA256
```

只有来源可信且哈希一致时，才考虑通过“更多信息”继续安装。哈希不一致请停止安装。无需关闭系统防护或将证书导入信任库。

Beta 内测版与正式版分开安装。首次使用正式版请手动下载并安装，核实账号与本地资料后再决定是否保留内测版。
