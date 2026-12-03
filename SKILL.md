---
name: claude-desktop-ark-deepseek
description: 为 Windows Claude Desktop 的 Code 页签接入、验证或排查火山方舟 DeepSeek。适用于方舟直连或已有本机代理，以及相关的 1M 上下文和 WebSearch 问题。
---

# Claude 桌面端接入方舟 DeepSeek

将 Windows 上的 Claude Desktop **Code** 页签连到用户指定的方舟 DeepSeek 模型。优先在后台检查和验证，界面操作用于必须在客户端完成的步骤或确认。

## 接入

1. 检查 Claude Desktop 安装版本、当前 3P 部署方式、网关和模型。MSIX 可用 `Get-AppxPackage -Name Claude` 检查。桌面端的提供商由 Claude Desktop 3P 配置管理，单独安装的 Claude Code CLI 有自己的配置。
2. 确认用户已有对应的方舟账号、地域、模型和可用凭证。使用现有授权凭证或系统的安全输入。只报告是否找到凭证、认证状态或必要的掩码。
3. 按当前环境选择连接路径。
   - 已有可用的本机方舟代理时，优先复用。检查监听者、路由和模型映射。本机已验证的示例是 `http://127.0.0.1:4100`，代理把 `claude-sonnet-4-5` 路由到 `deepseek-v4-1-flash-261017`。
   - 新配置可以先验证方舟直连。北京地域的普通按量 API Key 使用 `https://ark.cn-beijing.volces.com/api/compatible`，完整 Messages 请求路径是 `/api/compatible/v1/messages`。用方舟文档确认用户实际套餐对应的地址和凭证。这对 Coding Plan 或 Agent Plan 尤其重要。
   - 既有代理需要兼容性处理时，读 [代理与联网搜索](references/gateway-web-search.md)。聊天和工具正常时保持现有路径。
4. 用目标端点、小文本提示和实际模型 ID 先验证一次 Messages 请求。桌面端使用 Gateway、Static API key 和 Bearer（除非实际网关要求另一种认证）。Base URL 保留提供商所需的路径前缀，客户端会追加 `/v1/messages`。显式配置 `inferenceModels`，使用网关能识别的 ID。
5. 用客户端的第三方推理配置应用，或按 [Windows 配置与回滚](references/windows.md) 处理现有用户策略。局部修改相关键。应用后重启桌面端，在新 Code 会话核对选择的模型和返回内容。

## 验证

- 普通对话用简短测试，例如要求只回复 `OK`。区分网关收到请求、后端返回正确模型、桌面 Code 完整收到响应这三项。可以后台用桌面版自带的运行时复测，报告时说明验证在哪一层进行。
- 用户要求 1M 时，先查方舟型号规格。若后端及网关支持，在匹配 `inferenceModels` 的模型项加 `supports1m: true` 和 `prefer1m: true`。重新打开 Claude Desktop 并在新会话用 `/context` 确认上限。用短请求检查普通对话仍可用。把配置上限、自动压缩、接近上限的压力测试分开报告。
- 用户要求联网搜索时，按 [代理与联网搜索](references/gateway-web-search.md) 验证工具结果和真实来源。用户只要求接入模型时，普通对话验证即可。

## 官方参考

- [方舟按量模型接入 Claude Code](https://docs.volcengine.com/docs/ark/ai-tools-claude-code?lang=zh)
- [方舟模型规格](https://docs.volcengine.com/docs/ark/model-list?lang=zh)
- [Claude Desktop 第三方推理网关](https://claude.com/docs/third-party/claude-desktop/gateway)
- [Claude Desktop 模型选择与 1M 配置](https://claude.com/docs/third-party/claude-desktop/models#set-a-larger-context-window-for-a-model)

