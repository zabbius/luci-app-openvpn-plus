# ADR 0002 — Frontend owns config/profile/nft assembly; backend owns PKI, services, probes

Status: Accepted

## Context

Browser writes must cross rpcd: LuCI can write UCI directly, but arbitrary files under `/etc` require a privileged helper. OpenVPN profile content, however, is UI-coupled — the wizard, client-profile import, loopback test instances and per-instance port/proto changes all reshape `instance*.conf`, exported `*.ovpn` profiles and the flood-guard nft files from view logic. PKI generation, service control and system probes need binaries and init.d and must run as root with no content opinions.

## Decision

Split by *who produces content* versus *who holds privilege*:

- **Frontend owns assembly of configuration content.** `openvpn.js` compiles `instance<N>.conf` from the shipped `server.default.conf`/`client.default.conf` templates on first materialization (`root/www/luci-static/resources/view/vpn/openvpn.js:1701-1714`, inside `initFile` `:1694`), queues parallel materialization of the per-role key files with the `*_default.*` set as fallback sources (`:1673-1685`), interpolates the per-instance nft script and jump fragment (`generate_nft_file` `:4760`, `generate_jmp_nft_file` `:4802`, see ADR 0004), and owns all firewall UCI via `safeUciAdd`/`safeUciSet` (`:4962-4966`, `:4975`). File writes cross the privilege boundary through the backend's content-agnostic `writefile` (`root/usr/libexec/luci-app-openvpn-plus:360`) via the `secureWriteFile` wrapper (`openvpn.js:471`).

- **Backend owns privileged actions.** PKI: `initkeys` (`:2109`), staged `keygen` with its log file (`:2301`), `keymeta` classification (`:2005`). Service control strictly via the distro init.d — never a custom daemon: `ovpnstart` (`:510`), `ovpnrestart` (`:577`), `ovpnstop` (`:610`) drive `/etc/init.d/openvpn` stop/restart/reload sequences (`:566-570`, `:602-606`, `:635-637`), and `firewallservice` (`:643`) drives `/etc/init.d/firewall` (`:660`). Probes that read system state: `getnetstat` sysfs counters (`:132`, read `:157-160`), `readstatus` over a whitelisted file set (`:239-243`), `statfile` (`:427`), `checkport` temp-chain probe (`:1226`).

- The backend never authors OpenVPN configuration text: `writefile` stores whatever passes its sandbox (`internal_checkpath` `:179-215`, `internal_checkname` `:111`), and exports are token-scoped copies, not regenerations (`symlink` profile copy `:810-816`).

## Consequences

+ Config logic stays in one JS module beside the UI state that drives it; template or policy tweaks need no backend change.
+ The privileged surface stays small and uniform (argv + text), so the backend sandbox is the single security boundary for everything the browser sends.
− Profile contents transit as RPC strings; large client-profile imports are therefore split client-side into XML/PEM blocks before per-block verification (`openvpn.js:2003-2061`).
− Security rests entirely on per-call input validation, since file content arrives arbitrary from rpcd's viewpoint (`internal_securepath` read/write zones `:263`, `:281`).

`inferred`: "small privileged surface" as a goal is not stated in any comment; it is inferred from the division of labor above.

## Status

Accepted 2026-12-08. Supersedes nothing. A move of assembly logic into the backend (server-side templating) would supersede this ADR.
