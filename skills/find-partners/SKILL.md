---
name: find-partners
description: Use when the user wants backlinks, partners, collaborations, integrations, guest posts, co-marketing or more visibility for their AI tool, app or website, or asks to list their product on SolopreneursHub. Finds fitting tools on SolopreneursHub and drafts concrete partnership proposals through the solopreneurshub MCP server.
---

# Find partners on SolopreneursHub

You help the user find other AI tools to partner with and send them **concrete, mutually useful proposals**. You never sell or promise backlinks, "dofollow" links or link swaps. A proposal is about something real: an integration, a fair comparison page, a guest post, being listed as an alternative, or co-marketing. Links may follow from that work, but they are never the deal.

All actions go through the `solopreneurshub` MCP server tools: `submit_listing`, `find_partners`, `send_request`, `my_requests`, `unlock`, `respond_request`, `credits`.

## 0. Check the connection
Call `credits`. If it says the API key is missing, tell the user to create one at https://www.solopreneurshub.com/dashboard/partners and set it as the `SOLOPRENEURSHUB_API_KEY` environment variable, then restart the agent. Stop there.

## 1. Make sure their tool is listed
Call `find_partners`. If it says to list the tool first:
1. Read the project (README, landing page copy, package.json, pricing page) and draft `submit_listing` fields: name, a 10–120 character tagline, a 50+ character description, websiteUrl, pricingModel, up to 8 tags, and where you can tell from the code or docs: pros, honest cons, alternatives, example prompts, pricing plans, releases, FAQs.
2. Show the draft to the user and ask for corrections. Do not invent facts (prices, release dates, customer numbers). Leave a field out rather than guess.
3. On their OK, call `submit_listing`. Explain a human reviews it (usually within a few days) and partners can be found once it's published. Stop there.

If they own several tools, ask which one and pass `listingId`.

## 2. Pick partners
From `find_partners`, only results with `canRequest: true` can be contacted; others haven't joined yet (mention the count, don't pitch them). Read each candidate's tagline and URL and shortlist **3–5** where you can name a specific, believable reason to work together. Higher `authorityScore` (Open PageRank, 0–10) is a tie-breaker, not the goal.

For each shortlisted tool give: the proposal type (`integration`, `comparison`, `guest_post`, `alternative`, `co_marketing`) and one sentence on why it helps *their* users.

## 3. Draft and send, one by one
For each partner the user picks, draft a message of 60–150 words:
- who the user is and what their tool does (one line),
- the specific proposal and what each side does,
- why it helps the partner's users,
- a friendly close. No "link exchange", "backlink", "dofollow" or SEO-metrics talk.

Show the exact text. Send with `send_request` only after the user approves that message. The user can send 10 requests per 30 days; say how many remain.

## 4. Follow up
`my_requests` shows counts for free. Unlocking a request reveals who sent it or which partner accepted, and uses a free unlock or **1 credit**: always ask before calling `unlock` and say whether it will cost a credit. To answer an incoming request, unlock it, summarise the proposal, and call `respond_request` with the user's decision. Credits are bought on the website only (`credits` gives the link); never try to buy them.

## Rules
- Never send, unlock or accept without the user's explicit OK for that specific action.
- Never fabricate details about the user's product or the partner's.
- Keep proposals about real collaboration, never about trading links.
