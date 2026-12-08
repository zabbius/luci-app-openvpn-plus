# Spec System — META

Status: CURRENT

Binding rules for every file in `specs/`. On conflict, this document wins over individual specs.

## Purpose

`specs/` is the repo's minimal durable memory: what the system is, which interfaces other code depends on, and why non-obvious choices were made. Specs describe code; they never restate it.

## Doc types

| Type | File | Answers | Update trigger |
| --- | --- | --- | --- |
| Architecture | `architecture/*.md` | Components, file map, data flow, boundaries | Components or flows added, moved, removed |
| Domain | `domains/*.md` | OpenVPN/LuCI concepts and terms the app relies on | Concept added, renamed, or dropped |
| Contract | `contracts/*.md` | Exact interfaces other code depends on | Any interface change, additive or breaking |
| Decision | `decisions/*.md` | Why a non-obvious choice was made; what was rejected | Any choice that forecloses alternatives |

## Format conventions

- `# Title` once, then `##` sections in this order: `Purpose`, `Invariants`, then type-specific sections (protocol/command tables for contracts; for decisions the ADR skeleton in `decisions/README.md`: `Context`, `Decision`, `Consequences`, `Status`).
- Directly under the `# Title`, every spec carries its status marker (legend in [INDEX.md](INDEX.md)).
- **Invariants** are bulleted MUST / MUST-NOT statements — one claim per bullet, each ending in a citation.
- Citations are repo-root-relative `file:line`, e.g. `root/usr/libexec/luci-app-openvpn-plus:120`. Cite the anchor line of each claim; no range dumps, no unanchored paraphrase.
- One topic per file. Target one screen; hard limit two.

## Status lifecycle

`PLANNED` (listed in INDEX only) → `DRAFT` (written, unverified against code) → `CURRENT` (verified against code) → `STALE` (code drifted; fix next) → `SUPERSEDED` (replaced; must link the successor).
Every state change is recorded in the file's `Status:` line and in INDEX.md.

## Update protocol

1. Every code change names exactly one primary spec type (table above) and updates it **in the same commit**.
2. A change that breaks an invariant re-cites the new anchor in the same commit — or moves the spec to `STALE` in INDEX.md.
3. A new spec file is added to INDEX.md with a one-line summary in the same commit.
4. Decisions are written with the code, never retroactively.
5. Removing a component updates the architecture specs and every contract that referenced it; superseded contracts stay in place with a pointer to their successor.

## Lean-coverage rule

Write only what a maintainer cannot safely see inside one file: cross-file behavior, depended-on interfaces, non-obvious tradeoffs. Never duplicate code, config dumps, or help text — cite them. A spec past two screens is split or trimmed; a missing spec is cheaper than a stale one.
