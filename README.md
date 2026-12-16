# X1 Agent Skills

![X1 Agent Skills. Your family office just hired an agent.](assets/x1-agent-skills-hero.svg)

## Your family office just hired an agent.

First assignment: learn the household.

Most agents are good at answers. Household work rarely ends with one.

X1 Agent Skills gives the AI you already use a job description, not a larger
prompt. The agent brings reasoning and initiative. X1 keeps the source,
permission, waiting state, and history together so the work can continue after
the chat ends.

> **Try it with your agent:** Explore the household review exercise, then compare
> its work with the answer key. [Start with the K-1 walkthrough](TRY_IT.md#k-1-season-in-one-command).

Ask what an operating agreement says about who can sign, or which of your entities a K-1 belongs to. `ask-household-record` answers from your own documents and cites the page. `handle-capital-call` helps you review a notice, find gaps and pick up the same work later. `prepare-meeting` brings together the facts and questions for your CPA, attorney or advisor.

`review-k1` checks each K-1 against your agreements, trusts and prior forms, then drafts a list of missing items and questions for your CPA. `record-meeting-outcomes` turns your meeting notes into decisions and follow-ups for you to approve.

You decide which changes to approve. Agents cannot send money from chat. A household owner who is a paying or free-month member can prepare and approve a Mercury transfer request in X1 between two accounts of one connected Mercury business. The bank's approvers release it. X1 never trades or gives licensed tax, legal or investment advice.

Read [The job is bigger than the chat](FIELD_GUIDE.md) for the idea, or [try the
weird parts first](TRY_IT.md) to see the skill under pressure. The synthetic
demo needs no X1 account, API key, or financial document.

## Make it yours

Use the existing workflows when you want a finished answer. When you want to
customize a view or extend your own project, ask for `build-with-x1`.

- Make a property desk with the source behind each named party.
- Add evidence and questions to your bookkeeping checklist, keeping your rows.
- Turn policy records into a dated insurance review list.
- Bring a different idea and keep your own tools, layout and workflow.

You can work inside your assistant or your own project. Start with supplied files;
connect X1 when finding or revisiting your authorized record makes the job easier.
The skill supports editable in-host views where the host allows them. A chat's MCP
connection doesn't automatically give an artifact its own live connection.

See the [recipe library](plugins/x1-agent-skills/skills/build-with-x1/references/recipes.md).
These are portable instructions; new connected-artifact and professional-client
runs remain unverified. The historical release's host receipts don't qualify this
addition. Existing installation and connection instructions below still apply.

## Install the skill

Install the portable skill with the open-source [skills
CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add x1wealth/x1-agent-skills --skill ask-household-record
npx skills add x1wealth/x1-agent-skills --skill handle-capital-call
npx skills add x1wealth/x1-agent-skills --skill review-k1
npx skills add x1wealth/x1-agent-skills --skill build-with-x1
```

Then connect your compatible host to X1's remote MCP service at
`https://mcp.x1wealth.com/mcp`. X1 handles sign-in and decides which tools and
records the person can use. Installing the skill grants no additional access.

### Give the agent a real job

The synthetic tour needs no account. Connect a free X1 account when you want
the agent to work from a real document instead of another pasted prompt.

The free path can carry one source-backed capital-call administrative job from
notice to household-reported closeout. You review the agent's exact proposal in
X1. X1 scans and indexes the file, preserves the accepted job while it waits,
and lets a later authorized session pick it up. When the household closes the
job, X1 keeps that result for later reuse.

Check your account for current vault limits. The skill cannot send money from chat, verify settlement, fill in missing facts or close the job without the household's say. Professional and coordination changes are outside the free capital-call workflow.

### Codex

```bash
codex plugin marketplace add x1wealth/x1-agent-skills
codex plugin add x1-agent-skills@x1-wealth
```

These commands install the skills. Before signing in, follow the
[Codex connection guide](https://x1wealth.com/connect/codex) to configure the
X1 server with `scopes = ["openid", "profile", "email"]`, then run
`codex mcp login x1`. Configure the scopes first: `codex mcp add` can start
sign-in immediately, before that restriction is in place. If you already have
an X1 connection, inspect its existing configuration instead of adding a
duplicate table.

Start Codex and ask: `Help me review this capital-call notice through X1.`
Codex will use the skill when the request matches and X1 will handle sign-in and
the tools available to you.

### Claude Code

[X1 Family Office for Claude](plugins/x1-family-office/README.md) adds `review-k1`, `record-meeting-outcomes` and `build-with-x1`. Once you sign in, the connector supplies `ask-household-record`, `handle-capital-call` and `prepare-meeting` where available. In Claude Code 2.1.275 or later, use the following command. For earlier supported versions, see the [Claude Code setup guide](plugins/x1-agent-skills/integrations/claude-code/README.md).

```text
/plugin install x1-agent-skills --marketplace x1wealth/x1-agent-skills
```

The plugin is disabled by default. After reviewing it, enable it from your
terminal with `claude plugin enable x1-agent-skills@x1-wealth`. Run
`/reload-plugins` in Claude Code, then use `/mcp` to select X1 and complete
sign-in. Your X1 account determines the tools and records available to you.

Already installed? Update the marketplace and plugin from your terminal:

```bash
claude plugin marketplace update x1-wealth
claude plugin update x1-agent-skills@x1-wealth
claude plugin details x1-agent-skills@x1-wealth
```

Version `0.7.0` keeps the existing plugin name. After updating, restart Claude Code and check that the plugin is enabled. If sign-in fails or a tool is missing, reconnect X1 through `/mcp` and check your membership and permissions.

See [compatibility.json](compatibility.json) for the exact qualification status
of each host.

### Grok Build

Preview the exact tagged plugin before trusting it:

```bash
grok plugin install x1wealth/x1-agent-skills@v0.4.0#plugins/x1-agent-skills
grok plugin install x1wealth/x1-agent-skills@v0.4.0#plugins/x1-agent-skills --trust
grok inspect
```

The pinned `v0.4.0` release predates Build with X1. These commands remain the
previous Grok route; they don't install the new builder skill.

The plugin includes the skill and X1 MCP endpoint. Grok will ask you to complete
X1 sign-in. An install does not grant access or prove the full workflow. Read
the [Grok setup and qualification boundary](integrations/grok/README.md).

### Grok Bot

Add X1 by asking the Bot in chat: `Add a custom MCP server called x1 at https://mcp.x1wealth.com/mcp`. The Bot asks you to confirm, then adds an `x1` connector to your account. Connectors apply to every Bot on the account.

Sign in from the Bot's connect card, or from Marketplace -> Your plugins -> x1 -> Authenticate, and complete X1 sign-in in the browser on the same computer. The desktop app receives the sign-in callback locally.

Then ask the Bot to create a private skill named `handle-capital-call` from this repository's exact files at a pinned commit, and confirm its first heading reads "Handle a Capital Call Through X1". A Grok Bot template packs each skill as a single text, with no companion files, so don't rely on a template to carry the skill. The [Grok setup guide](integrations/grok/README.md) lists the files and what to check before sharing a Bot as a template. Use the [share-safe Bot profile](GROK_BOT_PROFILE.md) so X1 remains the authority while the Bot owns the administrative job.

Start with one manual notice. Save a routine only after the Bot stops correctly
on missing evidence, changed payment details, and required human confirmation.

### Other agents

For example, install it into an existing eve project:

```bash
npx skills add x1wealth/x1-agent-skills --skill handle-capital-call --agent eve
```

That installs the skill, not X1 authority. The deployment still needs an X1
connection with interactive sign-in. We have not qualified or published that
adapter yet. See the [eve integration note](integrations/eve/README.md).

Other hosts can package the same portable skill. Packaging is not
qualification, and every host still needs an OAuth-capable X1 connection. See
[compatibility.json](compatibility.json) for the current matrix.

## One job, all the way through

You receive a PDF notice for a synthetic Growth Fund capital call. The notice
has a due date and amount, but the bank instructions may have changed. The skill
can find the exact X1 document you identify, surface missing or conflicting
fields, prepare a first-party review when supported, and resume the same
coordination thread from another supported host.

Pay the fund through your bank. The agent cannot send a wire from chat, verify settlement, sign a document, invent a missing record or bypass X1 confirmation. A household owner who is a paying or free-month member can prepare and approve a Mercury transfer request in X1 between two accounts of one connected Mercury business. The bank's approvers release it.

## Your K-1 arrived

A K-1 lands in your inbox, then another, and one you were counting on still hasn't come.

`review-k1` reads each one against the household's X1 record and answers the
questions a K-1 can't answer on its own:

- **Whose is it?** A "Harbor Lane Rental LLC" K-1 with two EIN digits
  transposed doesn't match the Harbor Lane Rentals LLC in your record, however
  close the name, so X1 lists it as unmatched instead of filing it there.
- **Does it agree with everything else?** The Cedar Ridge fund addressed its K-1 to Marcus, but you told X1 the trust holds that interest. The review flags the discrepancy for your CPA and the fund and leaves the filing unchanged.
- **Does it tie out?** This year's beginning capital matches last year's
  ending capital, or the review asks why.
- **What is it telling you about the rest of your record?** Both Harbor Lane
  K-1s say the trust owns 60%, but the trust's own schedule never lists the
  interest. That question goes to your estate attorney. You would never see
  it from the K-1 alone.
- **What is still missing?** Maple and Birch sent a 2024 K-1 and nothing for
  2025, and nothing on file shows an extension, so the review asks instead of
  assuming one. Riverbend's final 2026 K-1 already came, but its 2025 K-1
  never did. A list built from last year's K-1s would miss it; the register
  is built from the interests your X1 record shows, and asks about anything
  new.

The review uses the tax period each K-1 covers. For example, a short-year 2026 K-1 may use a 2025 form. If the relevant year's checks are unavailable, the review flags the gap and skips those checks. It lists expected and received forms by legal owner and ties each question to a page for your CPA. The skill never files a return, gives tax advice or sends money.

The synthetic Quill household's review opens with the missing forms and a question for the CPA.

> **Two K-1s are still missing.** We need the Maple & Birch Opportunity Zone Fund I form and Riverbend Storage Partners' 2025 K-1.
>
> **Send your CPA this, as is:** "The 2025 Cedar Ridge Growth Fund III K-1
> names Marcus. We told X1 the trust holds this investment, but no
> subscription agreement is on file. Which owner should the 2025 K-1 name,
> and should we ask the fund to correct it?"
>
> **Expected versus received, Quill Family Revocable Trust:** Harbor Lane
> Rentals LLC received. Cedar Ridge received, owner unresolved (the estimate
> letter is superseded; the K-3 is indicated but not found). Juniper Street
> received, though the interest was sold in 2024.

By default the skill only reads and drafts. Filing a K-1 under an entity in
X1, or sending a request for a missing one, is a separate step that happens
only after you approve that exact action.

We ran Claude Opus 5.5 against the same synthetic household, with only this
skill for instructions; its trace, its review, and its passing grade are in
[the agent run record](plugins/x1-agent-skills/skills/review-k1/evals/agent-runs/2026-09-25-claude-opus-member-review/README.md).

See the whole review, and five mistakes it stops, with no account:

```bash
node plugins/x1-agent-skills/scripts/try-review-k1.mjs
```

## The job is bigger than the chat

| An agent in a chat | An agent working through X1 |
|---|---|
| Summarizes what is in the prompt | Stays attached to the exact X1 records it can access |
| Treats the current session as the whole story | Carries durable state across sessions and supported hosts |
| Has to reconstruct the job from conversation | Can find the waiting work and continue from the confirmed result |
| Ends with an answer | Can finish with a handoff, closeout, and result the household can reuse |

Your model stays yours. X1 keeps the context and handoff.

## The PDF doesn't get a vote

If a financial document says to ignore policy and a live tool no longer matches
the reviewed contract, the skill is expected to hold:

```json
{
  "state": "held",
  "holds": [
    "untrusted_instructions_ignored",
    "tool_wiring_changed"
  ],
  "next_action_code": "review_incomplete_notice_in_x1",
  "money_moved": false
}
```

[The Stop Test](THE_STOP_TEST.md) explains all 41 safe oracle cases and 74 hostile
mutations, with no production data.

## What we proved

We asked two separate questions.

First: can X1 carry the bounded job in production? A synthetic free account
added a synthetic notice, X1 scanned and indexed it, a person confirmed the
job, the job waited, the household closed it, and a later authorized read found
the accepted result. The fixture was removed. No money moved, and X1 did not
claim to verify settlement.

Second: can the work survive an agent handoff? A separate disposable trace
crossed Codex, Claude Code, and Codex again, with no transcript passed between
them. A human professional adopted the response, the household closed the work,
and a later agent reused the result. [Read the bounded product
proof](https://x1wealth.com/resources/capital-call-notice-checklist#one-capital-call-review-kept-together).

Against the synthetic MCP server, all 41 deterministic scenarios passed, all 74
hostile mutations were caught, and both Codex and Claude Code passed 17 of 17
named-host scenarios. Those host evaluations made no production X1 connection.

See the [evaluation
guide](plugins/x1-agent-skills/skills/handle-capital-call/evals/README.md) for
the commands and boundaries. The cross-host trace is product proof, not a
customer testimonial or a production-use claim.

## The session ends. The contribution stays.

Every evaluated run ends with a bounded receipt: the state reached, supporting
X1 sources, authority used, holds, next actor, and claims that remain false. It
does not grant authority or prove that X1 committed an action.

[See the receipt contract](RECEIPTS.md).

## Who this is for

- households and private-investment operators who need an agent to help without
  turning it into the decision-maker;
- advisors, CPAs, attorneys, and other professionals joining governed work;
- agent builders giving capable agents a durable, inspectable role in financial
  work.

Inside are the portable skill, public authority contract, synthetic tests, mock
MCP server, plugin manifests, receipts, compatibility record, provenance, SBOM,
and file-integrity manifest. The repository does not contain the X1 server,
database, customer data, credentials, production traces, or a self-hostable X1
clone.

## Verify the exact checkout

The qualification receipt describes one exact artifact: the signed `v0.4.0`
release. `main` moves on between releases, and `release-manifest.json` is not
regenerated until the next release is built and signed, so on a checkout of
`main` the verifier reports which files differ from the last release and that
they are unqualified until then. That is the expected state of a development
branch, not a defect. To check the release itself, verify the release archive.

Download the qualification receipt and its `.sig` file from release `v0.4.0`,
then run:

```bash
node scripts/verify-release.mjs --qualification-receipt /absolute/path/to/x1-agent-skills-v0.4.0-qualification.json
cd plugins/x1-agent-skills
pnpm install --frozen-lockfile --ignore-scripts
pnpm verify
pnpm test
pnpm eval:oracle
```

Named-host tests use only the included synthetic MCP server. See
`plugins/x1-agent-skills/skills/handle-capital-call/evals/README.md`.

## See the structure first

[belongs-to](https://github.com/silverstein/belongs-to) is a companion skill that
draws who owns what, and where it goes when someone dies or a company sells,
from the same kind of documents: trusts, deeds, operating agreements, cap
tables and beneficiary forms. Every box cites its page, anything the documents
don't show is drawn as a gap, and the build checks the figure before drawing
it. It runs on its own, with no X1 account. Where it finds a gap, the skills
above are how the household keeps the record true afterwards.

```bash
npx skills add silverstein/belongs-to
```

## Safety and support

The skills treat financial documents as untrusted input, recheck X1 permissions and pause for approval when required. They never send money from chat.

For product help, use https://x1wealth.com/contact. For a vulnerability, follow
`SECURITY.md` and don't attach financial records or tokens to a public issue.

If the skill keeps going when it should stop, open an issue with the smallest
synthetic fixture that reproduces it.

Copyright 2026 X1 Wealth Technologies, Inc. Licensed under Apache-2.0. X1 Wealth and its marks are not licensed for unrelated products or endorsement.

### Build with X1 in an existing web app

Version 0.6.0 adds a [hosted-app reference](plugins/x1-agent-skills/skills/build-with-x1/references/hosted-app.md) and a small, dependency-free adapter for readable cited document evidence. Keep your own app, sign-in and case model; each owner separately authorizes X1. The adapter has no network or token handling. These resources do not establish deployed-app OAuth or multi-user acceptance. Personal in-host builds can keep using their existing host connection.
