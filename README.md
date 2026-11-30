# Slack: update a message status and download the record

The [Slack integration](https://noca.ai/integrations/slack/) connects Noca to Slack messages. This demo is a public page that resembles the product, using mock data. It does not sign in to a live account.

## What the demo does

The live page looks like a Slack workspace named Harbor Support. The sidebar has #general, #support, and #vendors. #support shows Maya Cohen at Harbor Analytics GmbH asking about invoice INV-2026-0142, a teammate reply, and the status callback requested. The Download button saves the conversation record.

Open the live page at https://app.noca.ai/s/3BdFzmm.

## Flow

```mermaid
flowchart LR
  sidebar[Harbor Support channels] --> thread[#support conversation]
  thread --> file[Download conversation record]
```

## Quick start

1. Open the live demo: https://app.noca.ai/s/3BdFzmm
2. Open #support and download the conversation record.
3. To rebuild it, paste the prompt below into Noca.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=slack-demo).

## The exact prompt

```text
Create a public page that looks like a Slack workspace named Harbor Support. Show a left sidebar with channels #general, #support, and #vendors. Open #support with a conversation: Maya Cohen at Harbor Analytics GmbH asks about invoice INV-2026-0142, a teammate replies, and the status is callback requested. Show sender, time, and message text. A Download button saves the conversation record. Do not connect a live Slack account. No login.
```

## How it works

The prompt asks for a Slack-style workspace, not a live connection. Noca built the page from the mock conversation. This repository stores the prompt and the product links. It does not call the Slack API. The published view link above is the live demo.

## FAQ

### Where is the live demo?

Open the live page linked in this repo. It shows the Harbor Support workspace, with #general, #support, and #vendors. It does not connect to a live Slack account.

### Does this demo connect to a live Slack account?

No. It uses three fictional messages so the demo does not need a paid Slack account. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download the conversation record. A dialog with only Done is not enough for this demo.

### Can I run Slack actions from Claude or ChatGPT?

Yes, through the Noca MCP Server once a real Slack connection exists. This connector does not have its own MCP page. Do not paste a workspace URL or a Slack token into this repo.

### Why is there no Slack API script?

A local script would not show the Noca Slack integration. The published page is the demo. A live account can replace the sample messages later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows Slack messages and statuses, using fictional data.

## Related Noca products

- [Slack Integration](https://noca.ai/integrations/slack/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- [Noca MCP Server](https://noca.ai/mcp/)
- Solution: [All solutions](https://noca.ai/solutions/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
