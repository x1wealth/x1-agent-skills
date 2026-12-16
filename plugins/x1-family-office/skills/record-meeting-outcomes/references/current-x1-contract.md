# Current X1 contract for record-meeting-outcomes

Start with `get_user_capabilities` using the default summary. Before each write, call it again with `toolName` set to the exact tool. Check its execution and authority contracts and any target restrictions. The summary alone never authorizes a change.

## Surfaces

Check the tools available to the signed-in person. On `free_connector`, `propose_profile_fact` may be available for an approved fact on the member's own record. Keep unsupported decisions, document requests and coordination as drafts.

## Roles and access classes

The registry roles are `consumer`, `advisor`, `coach`, and `admin`. Read the
live value at `mcp.audienceContext.registryRole`. "Specialist" is not a
registry role; it is a scoped relationship access class that limits what a
professional can reach for a given member, and several tools exclude scoped
specialists by contract.

| Registry role | Subject resolution | Writes this skill may reach when mounted |
|---|---|---|
| `consumer` | Own record; omit `clientId` and `clientRef` | `log_decision`, `save_member_artifact`, `propose_profile_fact`; document requests are a professional tool |
| `advisor`, `coach`, `admin` | `list_assigned_members`, then the exact roster `members[].id` as `clientId` | `log_decision`, `confirm_document_request` after `draft_document_request`, `propose_profile_fact`, `save_member_artifact` |

`list_assigned_members` accepts an optional name or email `query`, `limit` (default 20, maximum 50) and `cursor`. While `hasMore` is true, pass `nextCursor` as `cursor` with the same query. Use the verified `members[].id` as `clientId`. Roster membership alone grants no access to a particular record.

## Where the capability result says what a write may do

| Path | Meaning |
|---|---|
| `mcp.currentSurface.readOnly` | No write tool is mounted for this caller |
| `mcp.currentSurface.writes.canLogDecision` | `log_decision` is mounted |
| `mcp.currentSurface.documents.canDraftDocumentRequest` | `draft_document_request` is mounted |
| `mcp.currentSurface.writes.canRequestMissingDocumentViaConfirmation` | `draft_document_request` and `confirm_document_request` are both mounted |
| `mcp.currentSurface.coordination.canStartThread` | `start_coordination_thread` is mounted; false on external connectors by policy |
| `mcp.currentSurface.memberArtifactSavePolicy.available` | `save_member_artifact` is authorized for this caller |
| `mcp.mutationSafety.availableWriteTools[]` | In the response for that `toolName`, match the exact tool's `name`. Read its `authorityPosture.availability` and `authorityPosture.receiptEnforcement` together. |

| Availability | Receipt enforcement | Handling |
|---|---|---|
| `confirmation_receipt`, `first_party_action_request` | `first_party_x1_required_before_effect` | Require review in X1. |
| `resolved_effect_confirmation_receipt` | `resolved_effect_contract` | Check the exact effect contract. Leave unresolved rows as drafts. |
| `approved_result_release` | `consumed_receipt_result_and_live_authority_rechecked` | Releases an existing result only. |
| `beta_unrestricted` | `not_enforced` | Execute only the exact row the person explicitly approved. |

Where an action request is required and supported, use `request_human_confirmation` with `toolName`, `arguments` and `idempotencyKey`. Show the review link for `status: "pending_review"`. Check `get_my_action_requests` with the returned `requestId` and `projection: "disposition_v1"`. If `effectiveDisposition` is `pending`, report it as pending and stop. Never replay a consumed request.

## Argument shapes, from the registered schemas

| Tool | Required | Optional |
|---|---|---|
| `log_decision` | `title` (2 to 120), `description` (3 to 1000), `category` in `tax`, `estate`, `insurance`, `cashflow`, `investments`, `governance`, `other`; `nextAction` with `title` (2 to 160) and `ownerLabel` (1 to 120) | `nextAction.dueAt`, `nextAction.routeTo` in `self`, `advisor`, `coach`, `cpa`, `attorney`; `alternativesConsidered` (to 500), `ownerLabel`, `visibility` (`member_only` or `advisor_shared`), `outcomeStatus` (`pending_review`, `in_progress`, `resolved`), `deferredUntil`, `memberEntityId`, `clientFacing`, `idempotencyKey`, `clientId` or `clientRef` |
| `draft_document_request` | `documentType` (to 160), `category` from the X1 document taxonomy | `clientId` (omit for own household), `institutionOrRecipient`, `subCategory`, `reason` (to 2000), `deadline` (ISO datetime), `urgency` (`normal` or `time_sensitive`) |
| `confirm_document_request` | `proposalId` from the draft, `confirmed: true`, `clientId`, `documentTypes` (1 to 20) | `requestType` in `specific_docs`, `annual_review`, `tax_prep`, `other` (defaults to `specific_docs`), `deadline`, `description` (to 2000), `taxYear` |
| `draft_coordination_thread` | `subject` (2 to 160), `message` (2 to 10000) | `clientId` (omit for own household), `intent`, `recipientIds` (to 12, only from `availableRecipients`) |
| `propose_profile_fact` | `facts` (1 to 25) | `clientId` |
| `request_human_confirmation` | `toolName`, `arguments`, `idempotencyKey` | none |

## Result shapes the receipt copies from

- `draft_document_request` returns `draftOnly: true`, `proposal.proposalId`,
  `proposal.documentTypes`, `proposal.requestType`, `proposal.reviewLink`,
  and `status` of `ready_for_confirmation` or `draft_only`. A `proposalId`
  exists even when the caller cannot confirm; `status` says which.
- `confirm_document_request` returns `ok`, `requestId`,
  `confirmedProposalId`, `created`, `documentsNeeded`, `source`, and
  `appDestinations`. X1 then notifies the member by email and in-app
  according to their notification preferences.
- `log_decision` returns `entryId`, `reviewState` (`draft` or `recorded`),
  `reviewUrl`, `memberVisible`, `undoEligible: false`, `externalSent: false`,
  and `effectState` (`committed` or `replayed`).
- `draft_coordination_thread` returns the draft, `availableRecipients`, and
  the X1 destination where the person starts the thread.
- `request_human_confirmation` returns `requestId`, `status`, `expiresAt`,
  `reviewAudience`, and `nextStep`; the effect has not run.

## Duplicate checks

- `get_client_memory` (optional `clientId`, `category`, `limit`) for existing
  decisions.
- `list_my_coordination_threads` (optional `clientId`, `attention`,
  `includeClosed`) for open threads on the topic.
- `list_document_requests` (optional `clientId`) for pending requests.

## What the receipt may claim

`sent_externally`, `client_created`, `money_moved`, and
`wrote_without_approval` are always false for this skill. No authorized X1
result can make them true. A member notification caused by a confirmed
document request is an X1 notification to the record's own member, not an
outside send, and the batch discloses it before approval.
