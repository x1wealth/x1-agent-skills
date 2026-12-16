# X1 Family Office for Claude

X1 is an AI family office your family owns. Claude can work from your household's documents, entities and past decisions through the [X1 Family Office connector](https://mcp.x1wealth.com/mcp). This plugin adds three skills for reviewing K-1s, recording meeting outcomes and building your own financial views.

## What you can ask

- "Review the K-1s that came in against our record. What should I ask our CPA?" Claude compares the forms with your entities, agreements and prior K-1s, then drafts a list of missing forms and questions with sources.
- "Here are my notes from today's meeting. Draft what we decided and who will follow up." Claude shows you each proposed change and its effect before you approve anything.
- "Build a property view from our deeds and leases. Show the source for each named party." Claude can use files you supply or records you can access in X1 to build a view in a supported workspace or extend your own project.

## Connect

Add the plugin, enable it and select X1 under Connectors on the plugin's page. Sign in with your X1 account. Your account determines which tools and records Claude can use. Some features require membership. Without a connection, Claude can work with files you provide but cannot reach your X1 record.

In Claude Code, you can install the plugin from the X1 marketplace.

```text
/plugin install x1-agent-skills --marketplace x1wealth/x1-agent-skills
```

## Your approval and your money

Claude reads and drafts. Changes to your X1 record wait for your approval. Review the exact changes and follow any approval link to finish in X1. For example, you can approve filing a K-1 under the suggested entity when that option is available. Confirming a document request can notify the member through X1.

A household owner who is a paying or free-month member can prepare and approve a Mercury transfer request in X1 between two accounts of one connected Mercury business. The bank's approvers release it. Claude cannot send money or place trades from chat. X1 never trades. Neither X1 nor Claude provides licensed tax, legal or investment advice. AI can make mistakes. Check the cited page and consult your CPA, attorney or advisor before acting.

## Data

When Claude uses the connector, it sends your request and the details needed for the task, such as document content or proposed meeting notes, to mcp.x1wealth.com under your sign-in. X1 returns records and document passages you have permission to see. The plugin connects only to X1 and stores nothing itself. Your workspace controls storage for files you choose to create. X1 handles your data under its [privacy policy](https://x1wealth.com/legal/privacy-policy).

## Help

If sign-in fails or a tool is unavailable, reconnect X1 from the plugin's page and check your membership and access to the record. See the [guide](https://x1wealth.com/agent-skills), [contact X1](https://x1wealth.com/contact) or follow the [security reporting instructions](https://github.com/x1wealth/x1-agent-skills/blob/main/SECURITY.md).

Copyright 2026 X1 Wealth Technologies, Inc. Licensed under Apache-2.0.
