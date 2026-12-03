# Windows 配置与回滚

## 客户端内配置

第三方推理配置已可编辑时，从 **帮助 → 故障排查 → 启用开发者模式 → 开发者 → 配置第三方推理** 进入。菜单位置和中文名称按版本而异。填写连接和模型，先用 **Test connection**，再 **Apply Changes**，在新 Code 会话验证。已有组织策略控制的安装可能显示只读。 [Claude Desktop 客户端配置](https://claude.com/docs/third-party/claude-desktop/in-app-configuration)

## 已有当前用户策略

先检查 `HKCU:\Software\Policies\Claude` 和 `HKLM:\Software\Policies\Claude`。只读取相关非秘密值与密钥字段的存在性。若计算机级策略生效，按它的配置来源处理。已有中文界面、更新策略和独立 CLI 配置沿用原设置。

| 键 | 值 |
| --- | --- |
| `deploymentMode` | `3p`，适用于用户希望启动直接进入第三方模式时 |
| `inferenceProvider` | `gateway` |
| `inferenceCredentialKind` | `static` |
| `inferenceGatewayBaseUrl` | 已验证的方舟兼容 Base URL 或用户的网关 URL |
| `inferenceGatewayAuthScheme` | `bearer`，或网关要求的 `x-api-key` |
| `inferenceGatewayApiKey` | 直连用方舟凭证，走代理用该代理的本地凭证 |
| `inferenceModels` | `REG_SZ`，内容为模型项的 JSON 数组 |

用图形配置导出结构或配置键参考核对版本支持。直连的模型项示例为 `[{"name":"deepseek-v4-1-flash-261017","labelOverride":"Ark DeepSeek V4.1 Flash"}]`。本机代理用它实际接受的别名作为 `name`，显示名称用 `labelOverride`。确认 1M 可用后再加两个布尔字段 `supports1m` 和 `prefer1m`。 [Claude Desktop 配置键参考](https://claude.com/docs/third-party/claude-desktop/configuration)

## MSIX 注册表视图不一致

如果注册表回读正确、重启后的客户端日志仍显示旧网关，用 Windows 的 `Invoke-CommandInDesktopPackage` 在实际 MSIX 包上下文里读同一个策略键。包族名从 `Get-AppxPackage -Name Claude` 取，应用 ID 从该包的 `AppxManifest.xml` 或 `Get-StartApps` 返回的注册身份取。可以用无窗口的 PowerShell 或 Python 启动一个限定范围的读写操作，用 `-PreventBreakaway` 保持包上下文。探针只返回 Base URL、模型和状态。

在确认两个视图确实不同后，分别保存即将覆盖的值、类型和缺省状态。将授权的更改写到两个实际视图，分别读回，完全退出并按注册应用身份重开。需要回滚时按视图恢复对应备份，原来缺省的键只移除本次新建的值。含密钥的备份保留在用户本地受限位置。 [Microsoft MSIX 包上下文命令](https://learn.microsoft.com/en-us/powershell/module/appx/invoke-commandindesktoppackage?view=windowsserver2025-ps)

第三方模式的启动日志通常在 `%LOCALAPPDATA%\Claude-3p\logs\main.log`。用新进程的启动时间筛选 `managedConfig`、`inference apiHost` 和 `ConfigHealth`，并实际发送一条普通消息。若注册表与代理验证成功且桌面会话仍失败，先查日志里的实际请求地址和错误。

