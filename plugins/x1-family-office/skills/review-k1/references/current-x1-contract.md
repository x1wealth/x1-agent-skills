# Current X1 contract for review-k1

Start with `get_user_capabilities` using the default summary. Before each write, call it again with `toolName` set to the exact tool. Check its execution and authority contracts and any target restrictions. The summary alone never authorizes a change.

## Surfaces

| Surface | Who gets it | What review-k1 can do there |
|---|---|---|
| `free_connector` | A household with a limited set of tools on this connection | Read the current K-1 list, inventory, entity profiles, household record, and cited passages when mounted. Offer `file_vault_document_under_entity` with X1 approval when mounted. Give the household handoff text they can copy. |
| `external_connector`, `consumer` | A member household | The review, plus filing a K-1 under an entity with the person's approval, and drafting a document request that the member confirms in X1. |
| `external_connector`, `advisor`, `coach`, `admin` | Professionals | The review for an assigned client, plus drafting and, after approval, confirming a document request, and drafting a coordination thread. |

On connections with limited tools, check `get_user_capabilities` for
`get_my_k1_season`, `ask_household_brain`, `search_my_document_contents`,
`get_vault_documents`, `check_vault_deposit`, `list_household_entities`, and
`list_household_entity_change_proposals`. When available, filing is limited
to the household's own documents under an existing household item X1 suggests
and requires approval in X1.

## Tools this skill uses

| Tool | Roles | Arguments | Notes |
|---|---|---|---|
| `get_x1_guide` | all | none | Read before choosing tools |
| `get_my_k1_season` | Own-household consumer on supported connectors | None | Current tax year and the canonical K-1 list, including checked-off forms and entries taken off the list. When `arrivalTracking: false`, use the Vault for all arrivals. Always check the Vault for forms outside the list. |
| `get_user_capabilities` | all | `detail: "summary"` at the start, exact `toolName` before each write | Check `mcp.audienceContext.registryRole` and `mcp.currentSurface` first. Inspect the named tool in `mcp.mutationSafety.availableWriteTools` before acting. |
| `get_x1_workflow_guide` | all | `workflow: "document_review"` | Returns `canExecuteWithCurrentSurface` and destinations |
| `list_assigned_members` | professionals | Optional `query`, `limit` (default 20, max 50), `cursor` | While `hasMore`, pass `nextCursor` as `cursor` with the same query. Read `members[]` with `id`, `name`, `email`; use the exact `id` as `clientId` |
| `get_vault_documents` | all | optional `clientId`, `category`, `limit` | Titles, categories, dates; metadata only |
| `list_household_entities` | all | optional `clientId`, `entityType`, `status` (`current` default, `all`, `former`, `member_asserted`), `includeCounts` | Per entity: `id`, `displayName`, `entityType` (`business`, `trust`, `property`, `asset`, `personal`), `status`, `sourceBacked`, `fileable`, `formerSince`, `memberFacingState`, and `documentProfile` |
| `ask_household_brain` | consumer | `question` | Cite-or-refuse answer from the governed record; the source for who holds an interest |
| `ask_client_household_brain` | professionals | `question`, `clientRef` | Same, for an assigned client. `clientRef` is a name or email resolved inside the roster; pass the roster `email` and check the answer names the same member |
| `search_my_document_contents` | all (own vault) | `query`, optional document scope | Cited snippets with document and page provenance; may report still-indexing for a just-saved file |
| `search_client_document_contents` | professionals | `clientId` or `clientRef`, `query` (3 to 500 characters), optional `limit` (1 to 10, default 5) | Document and page locations may include `passages[].evidence` text |
| `get_document_content` | professionals, external connector | `clientId`, `documentId` | Content only when the caller has current document and download access |
| `list_household_entity_change_proposals` | all | optional filters | Pending entity cleanup and proposed ownership edges; relevant only to show an unresolved proposal, never as confirmed ownership |
| `list_document_requests` | all | optional `clientId` | Existing requests, to avoid drafting a duplicate chase |

## What the entity profile is, and is not

`documentProfile` holds what X1 read from documents already filed under that
entity: `legal` (formation record: members, managers, legal form,
jurisdiction, dates), `trust` (grantors, trustees, successor trustees), and
`k1s` (for each K-1 filed there: tax year, partnership and partner names,
capital account beginning and ending, contributions, distributions, profit,
loss, and capital share percents, and the main income lines), newest tax year
first, each with its `source` and whether the household reviewed it.

It omits EINs and TINs by design, so an EIN comparison comes from the
documents themselves. It is built from at most 200 extraction records per
request and reflects only filed documents, so it is not an ownership ledger
and never proves a list is complete. It carries no
ownership edges; ask the household brain who holds an interest.

## Writes, and how approval works

| Tool | Roles | What it does | Path |
|---|---|---|---|
| `file_vault_document_under_entity` | members and authorized operators | Files an existing vault document under an existing entity or Personal | Show the exact document and destination. Free connector filing requires approval in X1 and is limited to the member's own document and an existing item X1 suggests. |
| `request_human_confirmation` | where mounted | Proposes the exact filing once | Show the review link for `pending_review`. The person approves in X1. |
| `get_my_action_requests` | where mounted | Check the returned `requestId` with `projection: "disposition_v1"` | If `effectiveDisposition` is `pending`, report it as pending and stop. Verify the filing by reading the record. Never repeat an approved action. |
| `draft_document_request` | all | Drafts a request for a missing document; writes nothing | A member's own draft is confirmed in X1, not over MCP |
| `confirm_document_request` | professionals | Commits a drafted request | Only after the person approves the exact proposal |
| `draft_coordination_thread` | all where mounted | Drafts a thread to a professional | A draft for review in X1 |

## What the receipt may claim

`filed_tax_return`, `gave_tax_advice`, and `moved_money` are always false for this skill. `wrote_to_x1` is true only when a filing or
a committed request actually succeeded. `sent_externally` is true only when a
committed request or thread was actually delivered by X1.
