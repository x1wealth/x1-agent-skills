# Changelog

## 0.7.0 - 2026-12-16

- Give X1 Family Office a dedicated Claude directory package with an icon, privacy and support links, setup instructions and three skills. The existing plugin name and X1 connector URL stay the same. The connector supplies household questions, capital calls and meeting preparation.
- Refresh K-1 review, meeting outcomes and Build with X1. Correct capability checks, filing approval, search evidence and client pagination.
- Update the publisher and explain Mercury transfer requests, bank release and the limits of chat across hosts. The Claude evaluation runner uses its own sign-in.

## 0.6.4 - 2026-12-06

- Raise `cross-spawn` to 7.1.1, published 2026-11-28T23:09Z, to fix GHSA-w3gc-668g-rf8f (CVE-2026-137197), a Windows command injection advisory. The MCP SDK pulls it in. The SDK's sole in-repo stdio client, `scripts/mock-x1-k1-household.test.mjs`, runs Node through `process.execPath`, a plain executable path. The lockfile matches the private export template at X1 master `3434d8caef1a3e1acc4359a7796ffee2ee51f33e` (PR6238). The license inventory, SBOM and plugin file hashes reflect the new dependency graph. Skill instructions and the disabled-by-default connection are unchanged.

## 0.6.3 - 2026-12-02

- Raise `cross-spawn` to 7.1.0 through a package override, fixing GHSA-ghv9-86vm-4v8m (CVE-2026-137199: command injection on Windows when spawning batch files). It comes in through the MCP SDK; the bundled synthetic servers use stdio and spawn no batch files. The lockfile matches the private export template, and the license inventory, SBOM and plugin file hashes describe the new graph. Skill instructions and the disabled-by-default connection are unchanged.

## 0.6.2 - 2026-11-16

- Raise Hono to 4.13.17 and `@hono/node-server` to 2.1.6 through package overrides. This fixes five Hono advisories (GHSA-4h7h-rv7c-7m2v, GHSA-h7mg-cq63-vhpq, GHSA-4m76-xfj5-7975, GHSA-46wx-v44x-9hh2, GHSA-3gg2-335m-rxc6: multipart form validation, RegExpRouter wildcard middleware, middleware scoped inside a mount prefix, CSRF checks on hyperlink auditing requests and CSS helper escaping) and two node-server advisories (GHSA-qv5m-9pm6-hqp3, GHSA-jpvv-r467-5p4w: `ECONNRESET` during a WebSocket upgrade and backslashes in request paths). The SDK loads both only for its HTTP transport; the bundled synthetic servers use stdio. The lockfile matches the private export template, and the license inventory, SBOM and plugin file hashes describe the new graph. Skill instructions and the disabled-by-default connection are unchanged.

## 0.6.1 - 2026-11-04

- Pin `@hono/node-server` to 2.1.5 through a package override, fixing GHSA-rmxm-3fg6-px4f (`serveStatic` decoded the request path twice, which could bypass middleware on static paths). The SDK pulls it in for its HTTP transport; the bundled synthetic servers use stdio. The lockfile matches the private export template, and the license inventory, SBOM and plugin file hashes describe the new graph. Skill instructions and the disabled-by-default connection are unchanged.

## 0.6.0 - 2026-10-25

- Add an advanced Build with X1 path for existing hosted apps, preserving their sign-in and per-owner X1 consent. Include a pure, tested adapter for current own-document cited evidence, with source/provenance/link binding, partial and withheld-text handling, and unknown source versions. This adds no OAuth server, token store, app permission, connection entitlement or new X1 tool. Existing skills, dependency graph and disabled-by-default connection remain.

## 0.5.4 - 2026-10-25

- Patch Zod to 4.6.6, body-parser to 2.4.0, fast-uri to 3.1.9, Hono to 4.13.11, ip-address to 10.7.4 and qs to 6.16.1. Keep SDK 1.32.0 and proxy-addr 2.0.8. Synchronize the private export dependency graph, license inventory and dependency floors. Skill instructions and the disabled-by-default connection are unchanged.

## 0.5.3 - 2026-10-23

- Update the package’s MCP helper and evaluation dependency to SDK 1.32.0, and pin patched fast-uri 3.1.7 and proxy-addr 2.0.8. The lockfile, license inventory and plugin file hashes describe the updated candidate.

## 0.5.2 - 2026-10-16

- Improved the Build with X1 bookkeeping recipe: screen source labels before retrieving passages, keep explicit fixtures out of real checklist evidence, surface ambiguous labels without treating a company name as a fixture mark, and inspect results even when a query asks to exclude test files. This is an instruction update, not a new accounting integration or connected-workflow qualification.

## 0.5.1 - 2026-10-16

- Improved the Build with X1 insurance recipe: recover an absent field with a selected-file label search, compare the original only when a viewer is available, and keep statement dates, reporting periods and issue dates distinct. This patch also delivers the already-public evaluator fixes from PRs 21 and 22 to existing installs and repairs five stale inventory hashes. It is not a new signed release or host-workflow qualification.

## Earlier additions (included in 0.5.0)

- Added `build-with-x1` as the sixth skill, with property, bookkeeping and insurance recipes for an editable view or an extension in the person's chosen workspace.

- Added `review-k1`: each tax year 2025 K-1 is matched to the household's legal owner, checked against the operating agreement, the trust, and the prior-year K-1, sorted by version (estimate, original, amended, Form 8986), and summarized in an expected-versus-received register by legal owner and a CPA handoff, with a cited page behind every question. K-1s are routed by the tax period they cover, and one outside the shipped rule set is flagged rather than checked with the wrong year's rules. Professionals get chase drafts for every missing K-1 and a queue across their book.
- Added a synthetic Quill household served over MCP, an independent answer key, seven graded scenarios with 80 rejected mutations, a no-account tour (`node plugins/x1-agent-skills/scripts/try-review-k1.mjs`), a runner that grades a real Claude Code agent against the household, and one recorded Claude Opus 5.5 run that passes.
- Trimmed the Codex plugin's default prompts to three, as the host requires.

## 0.4.0 - 2026-09-05

- Added the production-qualified bounded free capital-call administrative job: governed source intake, human confirmation, durable waiting, household-reported closeout, and later reuse.
- Expanded the public Stop Test to 41 deterministic cases, 74 hostile mutations, and 17 named-host scenarios in both Codex and Claude Code.
- Kept money movement, settlement verification, professional and coordination writes, X1 server authority, customer data, and production traces outside the open package.

## 0.3.1 - 2026-09-03

- Repaired the no-account demo handoff so it lands on the real install guide.
- Reconciled current GitHub, X1-hosted Claude marketplace, and pending OpenAI submission state without claiming provider-directory publication.
- Fixed direct archive-builder invocation across the macOS `/tmp` and `/private/tmp` path alias.

## 0.3.0 - 2026-09-01

- Added the strict caller-self capital-call source-state read so an authorized agent can use X1-returned notice facts or stop on a typed hold.
- Requalified all 13 synthetic scenarios in the exact Codex and Claude Code packages.
- Kept the package portable and open while X1 continues to own sign-in, permissions, source records, confirmations, and every consequential write.

## 0.2.0 - 2026-08-31

- Added first-class Grok marketplace metadata, Grok Build installation guidance, and a share-safe Grok Bot profile and routine boundary.
- Recorded the exact published v0.1.1 install and OAuth-boundary proof under Grok Build 1.0.13 without turning it into a full workflow-qualification claim.
- Kept X1 authentication, household authority, human confirmation, durable records, and money movement outside Grok and the open skill.

## 0.1.1 - 2026-08-30

- Separated exact artifact qualification from live publication state so current metadata reflects the public GitHub repository and verified v0.1.0 release.
- Recorded Claude and OpenAI directory publication independently without changing X1 authority or host-support claims.

## 0.1.0 - 2026-08-29

- Published the first handle-capital-call skill, with portable Agent Skills packaging and plugins for Codex and Claude Code.
- Added The job is bigger than the chat field guide, a zero-account synthetic tour, The Stop Test, bounded receipts, compatibility data, an SBOM, and deterministic release verification.
- Connected the open skill to X1's official MCP service while keeping X1 sign-in, permissions, confirmations, records, and money movement outside the skill.
