# 本机代理与联网搜索

## 网关基础

本机现成代理可以在 `%LOCALAPPDATA%\ark-anthropic-proxy` 查找。使用前检查当前机器的目录、端口、模型映射和管理进程。这个技能可独立用于方舟直连，也能指导修复已有代理。

本机代理入口是 Anthropic Messages API。保留普通请求的流式响应、工具调用、思考数据和原始错误。用明确的模型映射送到方舟原生 Messages 兼容端点，使用真实的方舟模型 ID。若客户端开启 1M，检查后端能接受 1M 相关 `anthropic-beta` 头，确认客户端不会静默退回 200K。端口仅监听本机。代理凭证与上游方舟凭证按各自用途处理。 [Claude Desktop 网关要求](https://claude.com/docs/third-party/claude-desktop/gateway)

## 排查内置 WebSearch

| 现象 | 调查与验证 |
| --- | --- |
| 向方舟发起搜索后返回 `403 Access denied for web search` | 对照错误码，确认当前上游 Key 所属方舟账号已开通「豆包搜索 Custom 版」。同一个 Key 可以同时用于已授权的模型和此搜索服务。 |
| 返回 `400 tool_choice.function.name`，提示 `web_search` 找不到 | 对比 Code 指定服务器搜索工具的请求与代理送出的请求。检查代理是否移除了搜索工具定义，同时把强制选择转成了一个不存在的自定义函数。 |
| HTTP 200 和一段答案 | 核对工具用量和结构化来源。只有文本还不足以证明发生了搜索。 |

先测试方舟支持的原生 Messages 搜索。某一请求形式失败时，只就该形式诊断。火山方舟也提供 Chat API 的 `web_search_options` 接入方式。 [方舟联网搜索文档](https://docs.volcengine.com/docs/ark/web-search?lang=zh) [方舟错误码](https://docs.volcengine.com/docs/ark/error-codes?lang=zh)

## 需要修复代理兼容时

已验证的回退方式是把 Claude Code **明确强制调用服务端搜索工具**的独立请求转换成方舟 Chat API 请求。发送到 `POST /api/v3/chat/completions`，顶层设 `web_search_options: {}`。独立搜索请求使用用户的搜索词和实际方舟模型，省略指向 `web_search` 的自定义函数定义和 `tool_choice`。方舟 Chat API 同时接收自定义 `tools` 时会优先使用那些工具，所以混合工具的请求保留在原生 Messages 路径。涉及允许或屏蔽域名等约束时，使用能遵守这些字段的路径。

以 `usage.tool_usage.web_search` 和 `choices[].message.annotations` 判断是否有实际搜索及来源链接。把真实 URL 引用转换成 Anthropic 的配对 `server_tool_use` / `web_search_tool_result` 内容块，以支持 Claude Code 的普通响应与 SSE。没有上游证据时返回可辨认的失败。对于临时桥接生成的结果，只在该兼容链路中处理，不把占位字段当成供应商提供的加密搜索内容。 [Claude 服务端工具响应格式](https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools)

修改既有代理时先备份并做语法检查。可在独立本机端口测试候选，成功后按原 watchdog 或 supervisor 方式重启目标进程。正式端口用真实 Claude Code 运行一次 `WebSearch`，核对工具成功和它返回的网页来源，再用普通消息做一次回归验证。

