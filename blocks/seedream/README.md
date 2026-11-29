# Seedream for Continue

[简体中文](README_zh-CN.md)

Create Seedream images and check the same task. The standalone file uses Continue local configuration after Hub loading was retired.

1. Copy [block.yaml](block.yaml) to `.continue/mcpServers/seedream-acedatacloud.yaml` in your project and reload Continue.
2. Open [Ace Applications](https://platform.acedata.cloud/console/applications?utm_source=continue&utm_medium=referral&utm_campaign=evergreen). Choose **General application**, or **Initialize General Application** if needed, then create an application key. Grant the appropriate routes `/seedream/images`, `/seedream/tasks`. Set `ACEDATACLOUD_API_TOKEN` in your private Continue secrets file.
3. In Continue, inspect the **Seedream by Ace Data Cloud** connection and enable the tools you intend to use. Check [current prices](https://platform.acedata.cloud/models?utm_source=continue&utm_medium=referral&utm_campaign=evergreen) before a billable call.

Use `seedream_list_models` to check current options. When you need a result, call `seedream_generate_image`. Keep the returned `task_id` and call `seedream_get_task` with that ID until the job reaches a terminal state. If submission times out, check your application history before submitting again.

[Public MCP guide](https://docs.acedata.cloud/en/mcp/seedream) · [API contract](https://docs.acedata.cloud/openapi/seedream.json)
