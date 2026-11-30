# Veo 的 Continue 配置

[English](README.md)

生成 Veo 视频并查询同一个任务。 Continue 已移除 Hub 加载，本配置使用本地文件。

1. 复制 [block.yaml](block.yaml) 到项目的 `.continue/mcpServers/veo-acedatacloud.yaml`，重新加载 Continue。
2. 打开 [Ace Applications](https://platform.acedata.cloud/console/applications?utm_source=continue&utm_medium=referral&utm_campaign=evergreen)，选择 **General application**。如尚未创建，先选 **Initialize General Application**。为所需路径 `/veo/videos`, `/veo/tasks` 配置应用密钥，将 `ACEDATACLOUD_API_TOKEN` 保存到 Continue 的私有 secrets 文件。
3. 在 Continue 查看 **Veo by Ace Data Cloud** 连接并启用所需工具。计费调用前查看 [当前价格](https://platform.acedata.cloud/models?utm_source=continue&utm_medium=referral&utm_campaign=evergreen)。

用 `veo_list_models` 查看当前选项。需要结果时，调用 `veo_text_to_video`。 保存返回的 `task_id` 并用 `veo_get_task` 查询同一个任务，直到终态。若提交超时，先查应用任务记录再决定是否重试。

[公开 MCP 指南](https://docs.acedata.cloud/en/mcp/veo) · [API 规范](https://docs.acedata.cloud/openapi/veo.json)
