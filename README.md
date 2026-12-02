# SaaS backlink opportunities finder

Find backlink opportunities for your SaaS product from your coding agent. This skill lists your product on [SolopreneursHub](https://www.solopreneurshub.com), finds relevant SaaS products, and drafts concrete partnership outreach for guest posts, comparison pages, integrations, alternative mentions, and co-marketing.

The goal is link-worthy collaboration, not bulk backlink placement or link exchanges. Nothing is sent without your approval.

Works with **Claude Code** and **OpenAI Codex** through the SolopreneursHub MCP server: `https://www.solopreneurshub.com/api/mcp`.

## What it finds

- Guest post and editorial contribution opportunities
- Comparison and alternative-tool pages
- Integration and directory placements
- Co-marketing campaigns that can earn relevant mentions
- Partnership prospects ranked by category and tag overlap

## 1. Get an API key
Sign in at [solopreneurshub.com/dashboard/partners](https://www.solopreneurshub.com/dashboard/partners), create a key, and set it in your shell:

```sh
export SOLOPRENEURSHUB_API_KEY=shk_...
```

## 2a. Claude Code
```sh
claude plugin marketplace add khushaljethava/partner-skills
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

## MCP tools
| Tool | What it does |
|---|---|
| `submit_listing` | Lists your tool (reviewed by a human before it goes live) |
| `find_partners` | Tools that fit yours, ranked by category and tag overlap |
| `send_request` | Sends one proposal (10 per 30 days) |
| `my_requests` | Incoming and sent requests; counts are free |
| `unlock` | Reveals one request's details: 2 free, then 1 credit |
| `respond_request` | Accept or decline; contact emails are shared only on accept |
| `credits` | Balance and where to buy more (website only) |

## Link quality rules
Requests are partnership proposals between owners who opted in, not link swaps. The skill never promises a backlink, dofollow status, anchor text, domain authority, traffic, or ranking improvement. Credits pay for access to request details, never for links. Owners can turn requests off at any time, and every email has a one-click unsubscribe.

## License
MIT
