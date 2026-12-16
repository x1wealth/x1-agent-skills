# X1 Agent Skills plugin

This folder packages six skills for Codex and Grok. The [Claude listing](https://github.com/x1wealth/x1-agent-skills/tree/main/plugins/x1-family-office) has its own folder. Each uses X1's remote MCP service. No server, account credentials or household data ship with the skills.

`ask-household-record` answers from your documents with page citations. `handle-capital-call` tracks a notice and the next person responsible. `prepare-meeting` reads the record for a meeting brief. `review-k1` checks K-1s and drafts questions for your CPA. `record-meeting-outcomes` shows proposed changes together for review. Confirming a document request can notify the member through X1. Each change depends on your access and approval. A proposal alone proves no change.

Agents cannot send money from chat or verify settlement. A household owner who is a paying or free-month member can prepare and approve a Mercury transfer request in X1 between two accounts of one connected Mercury business. The bank's approvers release it. X1 never trades or gives licensed tax, legal or investment advice.

`build-with-x1` helps you customize an in-host view or extend an existing project.
Its property, bookkeeping and insurance recipes preserve your chosen workspace;
ordinary questions can stay with the existing outcome skills. Supplied files are
enough for a local build. See [the recipe library](skills/build-with-x1/references/recipes.md).
The new builder instructions have source and synthetic review only; connected
artifacts and professional-client operation need their own checks.

Version 0.6.0 adds [hosted-app guidance](skills/build-with-x1/references/hosted-app.md) and a pure cited-evidence adapter with synthetic tests. It helps with one integration component; installing the plugin does not connect your deployed app or qualify its login, storage and per-user authorization. Run `pnpm run test:builder` from this plugin directory to check the adapter.
