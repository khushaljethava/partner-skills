# SolopreneursHub Partner Skills

Find AI tools to partner with, right from your coding agent. Your agent lists your tool on [SolopreneursHub](https://www.solopreneurshub.com), finds tools that fit, and drafts concrete proposals (integrations, comparison pages, guest posts, co-marketing). Nothing is sent without your OK.

Works with **Claude Code** and **OpenAI Codex** through the SolopreneursHub MCP server: `https://www.solopreneurshub.com/api/mcp`.

## 1. Get an API key
Sign in at [solopreneurshub.com/dashboard/partners](https://www.solopreneurshub.com/dashboard/partners), create a key, and set it in your shell:

```sh
export SOLOPRENEURSHUB_API_KEY=shk_...
```

## 2a. Claude Code
```sh
claude plugin marketplace add solopreneurshub/partner-skills
claude plugin install solopreneurshub-partners@solopreneurshub
```
Then ask: *"Find partners for my tool on SolopreneursHub."*

MCP only, without the skill:
```sh
claude mcp add --transport http solopreneurshub https://www.solopreneurshub.com/api/mcp \
  --header "Authorization: Bearer $SOLOPRENEURSHUB_API_KEY"
```

## 2b. Codex
Add the server to `~/.codex/config.toml`:
```toml
[mcp_servers.solopreneurshub]
url = "https://www.solopreneurshub.com/api/mcp"
bearer_token_env_var = "SOLOPRENEURSHUB_API_KEY"
```
Copy the skill so Codex can use it:
```sh
mkdir -p ~/.codex/skills && cp -r skills/find-partners ~/.codex/skills/
```

## Tools
| Tool | What it does |
|---|---|
| `submit_listing` | Lists your tool (reviewed by a human before it goes live) |
| `find_partners` | Tools that fit yours, with an Open PageRank authority score |
| `send_request` | Sends one proposal (10 per 30 days) |
| `my_requests` | Incoming and sent requests; counts are free |
| `unlock` | Reveals one request's details: 2 free, then 1 credit |
| `respond_request` | Accept or decline; contact emails are shared only on accept |
| `credits` | Balance and where to buy more (website only) |

## How it stays clean
Requests are partnership proposals between owners who opted in, not link swaps. Credits pay for access to people, never for links. Owners can turn requests off at any time, and every email has a one-click unsubscribe.

## License
MIT
