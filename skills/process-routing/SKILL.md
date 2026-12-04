---
name: process-routing
description: "Use when deciding which specialist skill or subagent owns work outside the core lifecycle in CLAUDE.md §2: genre-specific writing (stylebooks), frontend UI design or polish, security audits, threat modeling or compliance, grilling a plan that did not come from brainstorming, module interface design, domain terms or ADRs, Postgres work, a mid-task handoff, multi-session teaching, or scaffolding a project agent team."
---

# Process Routing

CLAUDE.md §2 holds the core lifecycle. This table holds the specialist routes. Each row names the trigger, the owner, and the caveats that keep it from colliding with a neighbour.

| When | Invoke | Caveats |
|------|--------|---------|
| Writing a genre-specific deliverable (API docs, public-service page, runbook, investor disclosure, UI microcopy, campaign email) | `agent-stylebooks` (auto-detected per genre) | Ranks under `brand` voice and the `iso-24495` floor (CLAUDE.md §1a): it shapes structure, never tone. Deliverables only, never a conversational reply. Tiebreak: fire an org-named stylebook (`$kubernetes-docs`, `$github-docs`, `$18f-content`, etc.) only on a real platform or geography signal; with none, use `$google-developer-docs` for technical writing or `$govuk` for public-service writing. |
| Writing or restyling frontend UI (landing page, portfolio, dashboard, any web/app visual design) | `Agent(subagent_type: "frontend-design:frontend-design")` | Only for a build, redesign, multi-file change, or picking an aesthetic direction; a single-property tweak on an open file is done directly. Confirm with the user first: it never auto-dispatches. For a branded deliverable, run `brand` first and put the Spec Card in the dispatch prompt. The agent holds its own design-skill routing table. |
| After a frontend build or edit: animations, hover/focus/active states, icons, shadows, borders, hit areas | `make-interfaces-feel-better` (`quick` or `full`, default `full`) | A detail-level review pass, not an aesthetic direction. Layer it on top of whichever design skill (or hand-written UI) produced the work, never in place of one. |
| Security posture, threat modeling, compliance | `senior-engineering-partner` with `AUDIT:` | Wins over any `security-auditor` route. Refs: `threat-modeling-and-api-design.md`, `secrets-and-key-rotation.md`, `frontend-web-security.md`. |
| A plan or design with soft spots that did not come through brainstorming | `grilling` (auto) or `/grill-me` | One question at a time, each with a recommended answer, never a bulk list. |
| Designing or evaluating a module's interface, seam, or "is this deep enough" | `codebase-design` | Vocabulary: interface, seam, adapter, deletion test. Use alongside `senior-engineering-partner` `REVIEW:`/`EXPLAIN:`. |
| Pinning down domain terms or recording a hard-to-reverse decision | `domain-modeling` | Writes `CONTEXT.md` and `docs/adr/`. Not `understand-anything:understand-domain`, which only reads code into a graph and never writes. |
| Postgres, TimescaleDB or PostGIS schema, indexing, search, migrations | `postgres` (external, `timescale/pg-aiguide`) | Leads on schema, indexing, types and migrations. `senior-engineering-partner` `AUDIT:` and the injection floor still apply on top. |
| Passing live task context to a fresh agent mid-task | `/handoff` | Writes to `.wolf/handoffs/`. Not `session-reflect`, which is a durable end-of-session cerebrum update, not a baton pass. |
| Teaching the user a non-code skill over several sessions | `/teach` | Only from a dedicated learning directory, never from `~/.claude`. |
| A repeatable multi-agent setup for a project or domain | `agent-team-architect` | Scaffolding; not gated by brainstorming. Generates project-local `.claude/agents/` + `.claude/skills/` in the target project. |
