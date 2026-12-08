# Spec Index

Status: CURRENT

Legend: **PLANNED** listed only · **DRAFT** written, unverified vs code · **CURRENT** verified against code · **STALE** code drifted, fix next · **SUPERSEDED** replaced (link successor). Rules: [META.md](META.md).

## Spec table

| File | Type | One-line summary | Status |
| --- | --- | --- | --- |
| `META.md` | governance | Binding rules for all specs: doc types, format, status lifecycle, update protocol. | CURRENT |
| `architecture/overview.md` | architecture | Package anatomy (all 14 installed files), layer map (views → rpcd/ubus → libexec → init.d/fw4), no-init.d process model, transport facts. | CURRENT |
| `architecture/data-flow.md` | architecture | Six canonical flows — instance create, wizard apply, staged keygen, export/QR, status polling, boot self-heal — each with failure paths. | CURRENT |
| `domains/instance-management.md` | domain | Instance CRUD: id allocation, conf assembly, key seeding, firewall sync, deferred apply/restart pipeline, deletion + orphan sweeps. | CURRENT |
| `domains/wizard.md` | domain | Three-scenario wizard: stage machine, per-step validation gates, import detection (profile/backup/key-only), callback hand-off. | CURRENT |
| `domains/key-management.md` | domain | PKI lifecycle: initkeys factory set, staged keygen, keymeta, editor/upload validation, client import, export bundle + QR. | CURRENT |
| `domains/status-monitoring.md` | domain | Status engine: refresh pipeline + guards, caches, polling cadence (5 s / 2 s / none), 9-column table, include card, log terminal. | CURRENT |
| `domains/ddns.md` | domain | DDNS: `ddnsservice` daemon loop, universal provider engine, lifecycle-hotplug spawn, UI reachability/update helpers. | CURRENT |
| `domains/firewall-security.md` | domain | Flood-guard nft template + JS interpolation, per-instance fw4 wiring, port/route probes, ACL + sandbox security model, export exposure. | CURRENT |
| `contracts/backend-cli.md` | contract | All 39 dispatchable libexec commands: args, stdout shape, exit codes; async wrappers + workers; non-LuCI callers. | CURRENT |
| `contracts/frontend-rpc.md` | contract | JS→backend RPC surface: `file.exec` wrapper semantics, rpcd ACL grants, per-subcommand call-site map. | CURRENT |
| `contracts/uci-model.md` | contract | `/etc/config/openvpn` schema + the firewall sections written per instance. | CURRENT |
| `contracts/filesystem.md` | contract | On-disk files (writer/reader) + the three path-sandbox gates. | CURRENT |
| `decisions/` (README + 0001-0005) | decision | Five ADRs: POSIX-shell CLI backend, frontend/backend ownership split, bundled default CA, interpolated nft include fragment, start-stop-daemon worker pattern. | CURRENT |

## Task routing

Read the owning spec **before** touching a code area; "Also" lists the files the change most likely touches next.

| If you are changing… | Read first | Also |
| --- | --- | --- |
| the wizard — stages, validation gates, import detection | [domains/wizard.md](domains/wizard.md) | [contracts/uci-model.md](contracts/uci-model.md) |
| instance creation, conf assembly, deletion, apply/restart pipeline | [domains/instance-management.md](domains/instance-management.md) | [contracts/uci-model.md](contracts/uci-model.md) · [contracts/filesystem.md](contracts/filesystem.md) |
| PKI/keys — initkeys, keygen, editor, upload, export + QR | [domains/key-management.md](domains/key-management.md) | [contracts/filesystem.md](contracts/filesystem.md) · [decisions/0003](decisions/0003-bundled-default-ca.md) |
| dashboard, status table, polling, include card, log terminal | [domains/status-monitoring.md](domains/status-monitoring.md) | [contracts/backend-cli.md](contracts/backend-cli.md) |
| DDNS — daemon loop, provider updates, reachability helpers | [domains/ddns.md](domains/ddns.md) | [domains/firewall-security.md](domains/firewall-security.md) (probes) |
| firewall — nft flood guard, fw4 includes, port/route probes | [domains/firewall-security.md](domains/firewall-security.md) | [decisions/0004](decisions/0004-floodguard-nft-include-fragment.md) · [contracts/uci-model.md](contracts/uci-model.md) |
| a backend subcommand in the libexec CLI | [contracts/backend-cli.md](contracts/backend-cli.md) | [contracts/frontend-rpc.md](contracts/frontend-rpc.md) · [decisions/0001](decisions/0001-posix-shell-cli-backend.md) |
| a JS→backend call or the rpcd ACL grants | [contracts/frontend-rpc.md](contracts/frontend-rpc.md) | [contracts/filesystem.md](contracts/filesystem.md) |
| the on-disk file set or path validation/sandbox | [contracts/filesystem.md](contracts/filesystem.md) | [architecture/overview.md](architecture/overview.md) |
| the `/etc/config/openvpn` schema or per-instance fw4 sections | [contracts/uci-model.md](contracts/uci-model.md) | [domains/instance-management.md](domains/instance-management.md) |
| service control — init.d sequences, async workers, pidfiles | [decisions/0005](decisions/0005-start-stop-daemon-worker-pattern.md) | [contracts/backend-cli.md](contracts/backend-cli.md) · [decisions/0001](decisions/0001-posix-shell-cli-backend.md) |
| the frontend/backend privilege boundary (who generates what) | [decisions/0002](decisions/0002-frontend-backend-ownership-split.md) | [architecture/overview.md](architecture/overview.md) |
| package files, install surface, layer map | [architecture/overview.md](architecture/overview.md) | [Makefile](../Makefile) |
| one of the six canonical end-to-end flows | [architecture/data-flow.md](architecture/data-flow.md) | the flow's domain spec |

Anything unlisted: start at [architecture/overview.md](architecture/overview.md) and follow its cross-references. Which spec a change must update is fixed by the [META.md](META.md) update protocol.

## Open questions

Researched-but-unresolved behaviors, each carried as a `TODO: verify` marker in its owning spec. Anchors use that spec's citation shorthand (defined under its title). Resolve against the running system, replace the marker in the owning spec with a cited fact, then delete the row here.

| # | Open question | Spec |
| --- | --- | --- |
| OQ-1 | `ovpnstart` with no instance arg probes every `enabled=1` section but runs `init.d openvpn stop ""`/`restart ""` with an **empty** argument — does procd treat empty as "all"? (libexec:543-571) | [domains/instance-management.md](domains/instance-management.md) |
| OQ-2 | `blocksToRemove` is declared and passed to `formatOpenVpnConfig` but never populated (dead code) (js:1298, js:1438) | [domains/instance-management.md](domains/instance-management.md) |
| OQ-3 | First instance is silently auto-enabled at creation; later instances follow wizard/checkbox state — intent? (js:4535-4559) | [domains/instance-management.md](domains/instance-management.md) |
| OQ-4 | Wizard `MESSAGE_TYPE.ERROR` maps to the green `--success-color-high`, so wizard error messages render green — comment/behavior mismatch (wiz:1044-1046) | [domains/wizard.md](domains/wizard.md) |
| OQ-5 | IPv4 gate hole: `checkIp` `parseInt`s the segments *array*, so only the first octet is numeric-checked and `1.999.1.1` passes; wizard reuses it as `networkCallbacks.checkIp` (js:578-612) | [domains/wizard.md](domains/wizard.md) |
| OQ-6 | CA file intentionally bundles key+cert and is reused as `-CA` **and** `-CAkey`; `keymeta` reports "SECRET-KEY-CA BUNDLED" — intended UX unconfirmed (libexec:2179-2185, :2194-2224) | [domains/key-management.md](domains/key-management.md) |
| OQ-7 | `TLSv-Server-Key`/`TLSv2-Client-Key` upload-validation markers carry inline `// ToDo check LIBEXEC.keymeta` comments; exact backend strings unconfirmed (js:3808-3811) | [domains/key-management.md](domains/key-management.md) |
| OQ-8 | Export modal rewrites the `.ovpn` and re-fires `symlink create` on every host-field keystroke; whether the backend deduplicates `link_id`s is unverified (js:2390-2410) | [domains/key-management.md](domains/key-management.md) |
| OQ-9 | Status include card never refreshes after `load()` and can show stale data on long-lived pages; intent unconfirmed (inc:74-176) | [domains/status-monitoring.md](domains/status-monitoring.md) |
| OQ-10 | `getPendingInstances` reacts only to `set … enabled` changes; staged port/proto/displayname edits produce no pending badge (possibly intended) (status:1056-1078) | [domains/status-monitoring.md](domains/status-monitoring.md) |
| OQ-11 | `ovpnPending` exists twice: delegating shim (js:1854-1868) vs authoritative `L.session.isAlive()` version (status:1026-1046); intent unconfirmed | [domains/status-monitoring.md](domains/status-monitoring.md) |
| OQ-12 | Master enable-toggle passes `'0'`/`'1'` strings into `updateStatusBoxVisuals`; after enabling the badge can render "disabled" styling until the next poll (js:3542, js:3550 vs js:3451) | [domains/status-monitoring.md](domains/status-monitoring.md) |
| OQ-13 | DDNS cooldown compares against the persisted uptime, so reboot behavior (fire immediately vs wait a full hour) depends on that comparison (libexec:1813, :1843-1849) | [domains/ddns.md](domains/ddns.md) |
| OQ-14 | `checkport` UDP probe relies on busybox `nslookup -port=` issuing a query so the nft counter ticks; behavior across busybox versions is unverified (libexec:1323) | [domains/firewall-security.md](domains/firewall-security.md) |
| OQ-15 | `checksroute` source-NATs to `<subnet>.254` and pings the WAN router — it requires the WAN router to route/reply, so the verdict is a best-effort heuristic (libexec:1440-1478, :1487) | [domains/firewall-security.md](domains/firewall-security.md) |
