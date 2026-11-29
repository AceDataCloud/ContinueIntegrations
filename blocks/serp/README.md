# Google Search for Continue

[简体中文](README_zh-CN.md)

Search the web and return structured Google results. The standalone file uses Continue local configuration after Hub loading was retired.

1. Copy [block.yaml](block.yaml) to `.continue/mcpServers/serp-acedatacloud.yaml` in your project and reload Continue.
2. Open [Ace Applications](https://platform.acedata.cloud/console/applications?utm_source=continue&utm_medium=referral&utm_campaign=evergreen). Choose **General application**, or **Initialize General Application** if needed, then create an application key. Grant the appropriate routes `/serp/google`. Set `ACEDATACLOUD_API_TOKEN` in your private Continue secrets file.
3. In Continue, inspect the **Google Search by Ace Data Cloud** connection and enable the tools you intend to use. Check [current prices](https://platform.acedata.cloud/models?utm_source=continue&utm_medium=referral&utm_campaign=evergreen) before a billable call.

Use `serp_list_search_types` to check current options. When you need a result, call `serp_google_search`. Read the structured search results directly from the response.

[Public MCP guide](https://docs.acedata.cloud/en/mcp/serp) · [API contract](https://docs.acedata.cloud/openapi/serp.json)
