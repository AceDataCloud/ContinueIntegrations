# Wan for Continue

[简体中文](README_zh-CN.md)

Create Wan video clips and check the same task. The standalone file uses Continue local configuration after Hub loading was retired.

1. Copy [block.yaml](block.yaml) to `.continue/mcpServers/wan-acedatacloud.yaml` in your project and reload Continue.
2. Open [Ace Applications](https://platform.acedata.cloud/console/applications?utm_source=continue&utm_medium=referral&utm_campaign=evergreen). Choose **General application**, or **Initialize General Application** if needed, then create an application key. Grant the appropriate routes `/wan/videos`, `/wan/tasks`. Set `ACEDATACLOUD_API_TOKEN` in your private Continue secrets file.
3. In Continue, inspect the **Wan by Ace Data Cloud** connection and enable the tools you intend to use. Check [current prices](https://platform.acedata.cloud/models?utm_source=continue&utm_medium=referral&utm_campaign=evergreen) before a billable call.

Use `wan_list_models` to check current options. When you need a result, call `wan_generate_video`. Keep the returned `task_id` and call `wan_get_task` with that ID until the job reaches a terminal state. If submission times out, check your application history before submitting again.

[Public MCP guide](https://docs.acedata.cloud/en/mcp/wan) · [API contract](https://docs.acedata.cloud/openapi/wan.json)
