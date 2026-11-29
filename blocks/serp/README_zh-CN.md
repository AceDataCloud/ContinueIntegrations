# Google Search 的 Continue 配置

[English](README.md)

检索网页并返回结构化 Google 搜索结果。 Continue 已移除 Hub 加载，本配置使用本地文件。

1. 复制 [block.yaml](block.yaml) 到项目的 `.continue/mcpServers/serp-acedatacloud.yaml`，重新加载 Continue。
2. 打开 [Ace Applications](https://platform.acedata.cloud/console/applications?utm_source=continue&utm_medium=referral&utm_campaign=evergreen)，选择 **General application**。如尚未创建，先选 **Initialize General Application**。为所需路径 `/serp/google` 配置应用密钥，将 `ACEDATACLOUD_API_TOKEN` 保存到 Continue 的私有 secrets 文件。
3. 在 Continue 查看 **Google Search by Ace Data Cloud** 连接并启用所需工具。计费调用前查看 [当前价格](https://platform.acedata.cloud/models?utm_source=continue&utm_medium=referral&utm_campaign=evergreen)。

用 `serp_list_search_types` 查看当前选项。需要结果时，调用 `serp_google_search`。 直接查看响应中的结构化搜索结果。

[公开 MCP 指南](https://docs.acedata.cloud/en/mcp/serp) · [API 规范](https://docs.acedata.cloud/openapi/serp.json)
