# Decision Records (ADR)

Status: CURRENT

## Purpose

Durable record of the five evident architectural decisions of this package: what was chosen, what the code shows about it, and what it costs. One decision per file; this README carries the reusable template and the index.

## Template

New decision records copy this skeleton into `NNNN-short-title.md` (title in gerund or noun form, matching the file name):

```markdown
# ADR NNNN — <short title>

Status: Accepted

## Context
<The forces at play: constraint, problem, observed facts. Every factual
claim ends in a citation: repo-root-relative `file:line` (see META.md).>

## Decision
<The choice, scoped precisely. Cite the code that implements it.
Rationale that code or comments do not show is marked `inferred` inline.>

## Consequences
<What the choice buys (+) and costs (−). One claim per bullet, cited.>

## Status
Accepted <YYYY-MM-DD>. <Supersession note, if any.>
```

Rules for this doc family:

- Never renumber; superseded ADRs stay in place and point to the successor (`SUPERSEDED`, per [META.md](../META.md) status lifecycle).
- Citations anchor the claim itself — no range dumps, no unanchored paraphrase.
- Decisions are written with the code, never retroactively ([META.md](../META.md) update protocol §4); a code change that contradicts a Decision section moves that ADR to `STALE`.
- Companion specs: mechanism detail lives in [../contracts/backend-cli.md](../contracts/backend-cli.md), [../contracts/frontend-rpc.md](../contracts/frontend-rpc.md), [../contracts/uci-model.md](../contracts/uci-model.md), [../contracts/filesystem.md](../contracts/filesystem.md) and [../architecture/overview.md](../architecture/overview.md); ADRs cite them instead of restating.

## Decision index

| ADR | Title | One-line summary |
| --- | --- | --- |
| [0001](0001-posix-shell-cli-backend.md) | Single POSIX-shell CLI backend with a plain-text protocol | One `#!/bin/sh` file dispatched by a single `case`; text+exit-code wire protocol over rpcd `file.exec`; no ubus service, no init.d of its own. |
| [0002](0002-frontend-backend-ownership-split.md) | Frontend owns config/profile/nft assembly; backend owns PKI, services, probes | Who produces content vs who holds privilege: `openvpn.js` generates conf/profile/nft text and pushes it through `writefile`; the libexec CLI keeps openssl, init.d control and system probes. |
| [0003](0003-bundled-default-ca.md) | Bundled zero-config default CA | `initkeys` self-heals a `*_default.*` PKI set on view load; the CA lives in one PEM file with private key and certificate concatenated. |
| [0004](0004-floodguard-nft-include-fragment.md) | Flood-guard as interpolated per-instance nft include fragment | A shipped `default.nft` template is cloned per instance (`instance0` → id, `$ovpn_port` → port) and wired into fw4 via two UCI `include` sections. |
| [0005](0005-start-stop-daemon-worker-pattern.md) | start-stop-daemon worker pattern for all long-running jobs | Every long job is a `*_async`/`*_worker` word pair: pidfile + ghost-kill + trap cleanup; rpcd `file.exec` returns immediately. |
