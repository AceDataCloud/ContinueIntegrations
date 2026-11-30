# Ace Data Cloud service blocks for Continue

Install only the service you need: each directory contains an independently loadable MCP block and its own English/Chinese token-to-result guide. Runtime tools remain in the existing Ace MCP servers; this repository does not create another provider backend.

**Published local installation files — not a Continue Hub listing.** Download one service YAML or its English/Chinese ZIP from the [official source release](https://github.com/AceDataCloud/ContinueIntegrations/releases/latest). Current Continue has removed Hub loading; this release does not mean users can search the official Hub and install them. See [distribution evidence](docs/distribution.md).

The block name is the product name shown in the catalog. Veo, Google Search, Seedream and Wan are independent source candidates. Use their linked YAML files for local testing. Each block keeps its existing MCP server name because Continue uses it to construct tool identifiers used by permissions and workflows.

| Service | Independent block and guide | Existing runtime source |
| --- | --- | --- |
| ACE Music | [ACE Music block](blocks/acemusic) | [AceMusicMCP](https://github.com/AceDataCloud/AceMusicMCP) |
| Suno | [suno](blocks/suno) | [SunoMCP](https://github.com/AceDataCloud/SunoMCP) |
| Seedance | [seedance](blocks/seedance) | [SeedanceMCP](https://github.com/AceDataCloud/SeedanceMCP) |
| HappyHorse | [happyhorse](blocks/happyhorse) | [HappyHorseMCP](https://github.com/AceDataCloud/HappyHorseMCP) |
| GPT Image | [gpt-image](blocks/gpt-image) | [OpenAIMCP](https://github.com/AceDataCloud/OpenAIMCP) |
| Nano Banana | [nano-banana](blocks/nano-banana) | [NanoBananaMCP](https://github.com/AceDataCloud/NanoBananaMCP) |
| Veo | [veo source candidate](blocks/veo) | [VeoMCP](https://github.com/AceDataCloud/VeoMCP) |
| Google Search | [serp source candidate](blocks/serp) | [SerpMCP](https://github.com/AceDataCloud/SerpMCP) |
| Seedream | [seedream source candidate](blocks/seedream) | [SeedreamMCP](https://github.com/AceDataCloud/SeedreamMCP) |
| Wan | [wan source candidate](blocks/wan) | [WanMCP](https://github.com/AceDataCloud/WanMCP) |

Use your own Ace account and API token. Model access, tool permission and current prices must be checked before a real operation. Generation can be billed; task polling uses the same returned ID. No successful Continue generation, official listing or commercial conversion is claimed.

`GPT Image` uses the existing OpenAI MCP and exposes its other tools as well; restrict token APIs. Named blocks do not filter tool permissions. Full runtime contracts come from each existing MCP server.

The named Ace model Provider is a separate Continue source contribution, not required to load these media blocks with another configured tool-capable model.

## Validation

```bash
python3 -m unittest discover -s tests -v
node scripts/validate-blocks.mjs /path/to/npm-prefix
```

Normal CI uses test discovery. Validation must not submit a model/media generation. The five v0.1.1 blocks were loaded by the released Continue CLI 1.5.47 with hosted MCP metadata and a loopback fake model; generation/query tools appeared, zero media/tool calls. See [the dated receipt](docs/cli-service-loads-20261018.json). This is local host loading, not Hub installation or a paid media result.

Official screenshot sources and dates are in [assets/source.json](assets/source.json).

## Optional chat configuration for existing releases

[`models/acedatacloud-chat.yaml`](models/acedatacloud-chat.yaml) is an explicit **manual compatible route**, separate from the new native Provider contribution. Replace `MODEL_ID` with the exact current chat-model ID and keep `ACEDATACLOUD_API_KEY` in your private Secret file. It does not add a native Ace selector or Hub listing; the released CLI 1.5.47's gpt-5 protocol limitation still applies. The new source Provider uses `acedatacloud` instead and requires a build containing that contribution.
