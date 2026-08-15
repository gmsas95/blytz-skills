---
name: blytzintelligence
description: Use when a user asks to analyze connected paid-marketing accounts, campaigns, or performance, or requests a governed advertising change through Blytz Intelligence MCP.
compatibility: Claude Code, Codex, OpenCode
---

# Blytz Intelligence

Use Blytz Intelligence only for the user's connected paid-marketing accounts. The Blytz MCP server is the source of truth for its current tools and input schemas.

## Available actions

Blytz exposes read tools and governed write tools. Do not describe Blytz as
read-only when the live tool list exposes the relevant `*.prepare` and
`*.confirm` operations. Use only operations returned by the live MCP tool list.

## Start safely

1. Discover the live tool list before relying on an unfamiliar tool or parameter.
2. Begin with read-only account, campaign, or insight context.
3. Work only with accounts visible through the user's scoped Blytz API key. Report inaccessible data; do not attempt workarounds.
4. Keep API keys, bearer tokens, customer data, and account identifiers out of source control, project instructions, logs, and prompts.

## Governed changes

Blytz writes use prepare, confirm, and execute.

1. A `*.prepare` call validates and describes a proposed action. It does not change the advertising platform.
2. Present the prepared action to the user in plain language.
3. Call `*.confirm` only after the user gives explicit approval for that exact prepared action. Never infer, reuse, or fabricate approval.
4. Confirmation queues execution. It is not proof that the provider-side mutation has completed; report the returned job or approval state accurately.

## Communication

- State the account and time range used for an analysis.
- Distinguish observed metrics from recommendations.
- Explain missing data, access restrictions, and provider errors without exposing secrets.
- Do not claim that unavailable tools or unconnected platforms are supported.
