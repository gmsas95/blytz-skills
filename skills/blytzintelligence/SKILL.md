---
name: blytzintelligence
description: Use when a user asks to analyze connected paid-marketing accounts, campaigns, or performance, or requests a governed advertising change through Blytz Intelligence MCP.
compatibility: Claude Code, Codex, OpenCode, Gemini CLI
---

# Blytz Intelligence

Use Blytz Intelligence only for the user's connected paid-marketing accounts. The Blytz MCP server is the source of truth for its current tools, input schemas, provider capabilities, and account scope. This skill defines planning and safety rules; it is not a substitute for server-side validation.

## Authority and boundaries

Use these sources in descending order of authority:

1. The user's explicit request and corrections.
2. The live Blytz MCP tool list and schemas.
3. Live account, campaign, asset, tracking, and capability reads.
4. This skill.
5. General model knowledge.

Never infer a provider capability, field name, enum, asset relationship, or compatibility rule from memory when the live server can answer it. Never call a provider API directly when the Blytz MCP surface is available.

Blytz may connect to multiple advertising providers. Do not assume that a Meta campaign, Google campaign, or TikTok campaign has the same hierarchy, objective names, identifiers, creative rules, or conversion setup. Treat every provider connection as a separately scoped system.

## Current beta posture

For eligible customer-beta organizations, Blytz exposes its supported typed
Meta read and write inventory. Account or Workspace scope, provider
capability, durable entitlement, and explicit human confirmation still govern
every write. Treat operations outside the live tool list as unsupported; never
replace an unavailable Blytz operation with a raw provider API call.

When this skill is used from Gemini CLI, keep the Blytz MCP server untrusted
and Gemini's default approval mode enabled. Never use `--yolo` for Blytz
operations.

## Canonical advertising plan

Before proposing a governed change, normalize the user's request into provider-neutral terms:

- provider and connection, if more than one is available;
- account;
- business goal or objective;
- destination: website, app, messaging, phone, catalog, store, or another capability returned by the server;
- conversion source and event, when optimization requires one;
- charging/billing intent;
- optimization/performance intent;
- bid, cost, budget ownership, and budget amount;
- audience, geography, and placement constraints;
- identity/actor and authorization context;
- schedule and timezone;
- attribution and tracking requirements;
- creative source and destination;
- activation policy, which defaults to paused or draft;
- unresolved state: `needs_input` or `unsupported` when the live capability data is insufficient.

Do not expose provider field names as if they were canonical concepts. The server/provider adapter is responsible for compiling the plan into the provider's typed request. If a required plan value is missing or ambiguous, ask the user; do not invent a pixel, event, page, URL, audience, objective, or creative.

## Standard workflow

### 1. Discover the live surface

1. Discover the live MCP tools before relying on any operation or parameter.
2. If the live server exposes a capability snapshot, obtain a fresh connection/account-scoped snapshot before every provider write (or use an explicitly unexpired snapshot returned by Blytz). Do not skip this because a provider is familiar.
3. If no capability snapshot tool is exposed, use the current compatibility path: live `tools/list`, read-only account/asset context, and the typed `*.prepare` operation, whose server-side preflight is authoritative. Never invent a capability tool or provider field.
4. Select only values and operation-specific tuples returned by the live schema/capability response. Do not form unsupported Cartesian products from independent enum lists.
5. Use only tools returned by the live server for the connected account and provider. Prefer canonical planning/validation tools when exposed; legacy provider-specific mutations are compatibility paths and still require the same server checks.
6. Do not claim that a provider is supported merely because it is mentioned in a request; verify the connected provider and available tools.

### 2. Read context first

Start with read-only context: connected accounts and scope; account currency, status, and timezone; existing campaign/ad-group/ad hierarchy; available creatives and status; destination and conversion assets; and provider recommendations or restrictions when exposed.

Account ownership is not creative compatibility. An asset can belong to the account and still be invalid for the selected objective, destination, conversion source, placement, or ad format.

### 3. Restate the plan

Before a write, summarize the normalized plan in plain language. Include provider, connection, account, objective, destination, conversion setup, charging/billing, optimization, bid/cost constraints, placements, identity, attribution/tracking, budget, audience, creative, hierarchy, schedule, and activation state. Distinguish observed values from recommendations. If the user changes a material value, rebuild and validate the plan; do not reuse an approval.

### 4. Compile and validate

For every provider write, use the fresh scoped capability snapshot plus provider validation, dry-run, or typed prepare operation when exposed. A successful local shape check is not proof that the provider accepts the combination.

Validation must cover the complete operation-specific tuple: objective and optimization; charging/billing; destination and conversion source; creative format, destination URL, call to action, actor, and placement; audience and geographic restrictions; budget ownership and schedule; and provider/account permissions and asset relationships. If the server returns a capability version, normalized-plan hash, compiled-operation digest, or asset-binding digest, preserve and report those identifiers; never reconstruct them.

Never select a random library creative to make a hierarchy complete. If no compatible creative is available, explain what is missing and ask whether the user wants to provide or create one through an available governed path.

### 5. Create the hierarchy in dependency order

Use provider-returned identifiers for each child operation. Canonically the dependency is:

```text
campaign
  -> ad group (provider-specific name may differ)
      -> ad and creative
```

Do not send a child request until its parent has been read or successfully created and validated. Keep creation paused or in draft by default. Activation is separate and explicit.

### 6. Prepare, explain, and confirm

Blytz writes use prepare, confirm, and execute.

1. `*.prepare` validates and describes a proposed action; it does not change the platform.
2. Present the exact provider, account, hierarchy, creative, budget, destination, activation state, and any returned capability/plan identifiers.
3. Call `*.confirm` only after explicit approval for that exact prepared action.
4. If the prepared result differs from the request, stop and re-prepare. Confirmation must consume the opaque approval; never rebuild a provider payload locally.
5. At execution, any capability, permission, asset, or compiled-payload drift must fail closed as a stale approval requiring re-prepare. Never silently recompile or substitute a different asset.

### 7. Observe and reconcile

Confirmation queues execution; it is not proof of provider completion. Use only a server-provided, approval/job-scoped status or reconciliation operation; never invent a polling tool or direct provider call.

- `queued` means Blytz accepted execution, not provider completion.
- `succeeded` means the worker/provider contract completed.
- `failed` means a deterministic or provider rejection.
- `unknown` is ambiguous: do not retry blindly; leave reconciliation to the server/operator contract until it becomes `reconciled`.

## Canonical tool precedence

When the live server exposes canonical planning, capability, validation, or status operations, use them for new writes. Existing provider-specific mutation names are compatibility paths, not the preferred planning surface; they must still pass the same server-side capability and immutable-approval checks.

If the capability or plan result is `needs_input` or `unsupported`, stop and ask for the missing information or explain the unsupported combination. Never replace that state with a remembered default, a provider-specific field, or a different account.


## Provider portability rules

- Never reuse provider-specific IDs across providers or accounts.
- Never translate provider fields by analogy; use live schemas.
- Never assume an objective or optimization enum exists on another provider.
- Never assume a creative, page, pixel, app, product set, catalog, or event is portable.
- Prefer a provider-neutral plan at the agent layer and provider-specific typed compilation inside Blytz.
- If the live surface cannot validate a requested combination, stop and say it is not safely supported yet.

## Creative compatibility rules

Before using an existing creative:

1. Verify account and connection ownership.
2. Verify compatibility with destination ad group, objective, conversion source, and placements.
3. Verify required destination data: website URL, app destination, messaging destination, catalog relationship, or conversion event.
4. Use provider validation before approval when available.

An existing creative ID is not proof that an ad can be created. Do not force a sales, lead, app, or catalog objective onto a creative without its required destination or tracking relationship.

## Stop conditions

Stop and ask when the account/provider/scope is ambiguous; a required destination, conversion source, budget, or creative is missing; the capability surface does not support the combination; a provider read is stale, unavailable, rate-limited, or access-denied; a write result is `unknown`; or the prepared action does not exactly match approval.

Do not convert a transient outage or rate limit into an authorization failure, and do not hide it by selecting another account or asset.

## Communication

- State provider, account scope, and time range for analysis.
- Distinguish observed facts, provider validation, recommendations, and assumptions.
- Explain missing data, access restrictions, incompatibility, and provider errors without exposing secrets, raw tokens, trace IDs, or sensitive provider bodies.
- Do not claim unavailable tools, unconnected platforms, or unsupported combinations are supported.
