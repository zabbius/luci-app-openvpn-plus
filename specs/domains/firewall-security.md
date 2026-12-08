# Domain: Firewall & Security

Status: CURRENT

## Purpose

The flood-guard nft template and its per-instance instantiation, the fw4 include/zone wiring written per instance, the reachability probes (external port + static route), the layered security model (rpcd ACL split + backend path sandbox), and the one deliberate internet exposure: token-scoped profile download links.

_Citation shorthand: **nft** = `root/etc/openvpn/luci/default.nft` · **js** = `root/www/luci-static/resources/view/vpn/openvpn.js` · **libexec** = `root/usr/libexec/luci-app-openvpn-plus` · **wiz** = `root/www/luci-static/resources/view/vpn/openvpn-wizard.js`._

## Invariants

- The flood-guard template MUST never be loaded raw; it reaches the kernel only as `/etc/openvpn/luci/<id>.nft` via the `openvpn_inc_<id>` fw4 include (`position=table-pre`) — js:4760-4800; include rows in `contracts/uci-model.md`
- Interpolation MUST strip the non-matching proto block (`# === START OF TCP/UDP BLOCK ===` markers), rename `instance0` → `<id>` and substitute `$ovpn_port` — markers nft:42, nft:99; substitutions js:4774-4783
- Generated nft files MUST be written only when the content differs — js:4790-4799, js:4822-4831
- Probe chains MUST be transient and deterministically removed (`luci_app_openvpn_plus_checkport_<ext>_<int>` + jump rule; `…_checksroute_<net>__<wan>`) — libexec:1274, libexec:1297-1310, libexec:1341-1358, libexec:1462, libexec:1501-1503
- Probe success MUST be exact-string gated: `PORT_OPEN` (js:859-870) / `ROUTE_OPEN` (js:875-886)
- Every file operation MUST pass `internal_checkname` → `internal_checkpath` → `internal_securepath`; `readstatus` carries its own stricter whitelist — libexec:111, libexec:179, libexec:263-327, libexec:239-247; full rules in `contracts/filesystem.md`
- The `-status` ACL role MUST be cut down to the five read-only subcommands; everything else requires the config role — `contracts/frontend-rpc.md`
- Firewall UCI writes MUST be diff-based and request a reload only on change (`reloadFirewall.checkRequest`, detached `firewallservice restart`) — js:4895-4936, js:5078-5084, js:4743-4753

## Behavior

### Flood-guard template anatomy (nft:26-132)
- Two timed ban sets `openvpn_block_ipv4_instance0` / `…_ipv6_instance0` (`type ipv4_addr|ipv6_addr; flags timeout`) — nft:30-40.
- TCP chain section (rules gated by `ct packets < 12`): S1 ban-set reject-with-reset (nft:44+), S2 fragment reject, S3 strict TCP-header validation auto-banning 5 min on missing timestamp/maxseg/window/sack-perm (nft:52+), S4 byte-ratio stealth-bot ban (IPv4 < 700 B / IPv6 < 900 B over ≥ 10 packets, nft:67+), S5 TCP-fastopen payload ban, S6 OpenVPN payload-length inspection `@th,256,16` in 0x9b–0x5db, then `tcp dport $ovpn_port accept` (nft:96).
- UDP section: ban-set drop, fragment drop, `udp length < 48` short-packet drop, zero-checksum ban, opcode whitelist `P_CONTROL_HARD_RESET_CLIENT_V1/2/3` via `@th,64,8 & 0xf8` ∈ {0x8, 0x38, 0x50} with `udp length > 250`, catch-all new-connection ban, final `udp dport $ovpn_port accept` (nft:99-128).
- Shebang `#!/usr/sbin/nft -f` plus trailing bare `;` (nft:1, nft:131-132) — fw4 include-fragment style.

### Per-instance instantiation (JS side)
- `generate_nft_file` (js:4760): read `default.nft` → strip the other-proto block → rename instance → substitute port → write `<id>.nft` iff changed; an empty/missing template returns `{changed:false, valid:false}` (js:4765-4769).
- `generate_jmp_nft_file` (js:4802): `<id>.jmp.nft` with the input-chain jump `tcp|udp dport <port> jump openvpn_floodguard_<id>` (fw4 include `chain-pre`, `chain=input`).
- `generate_s2s_nft_file` (js:4833): `<id>.s2s.nft` forward rules for remote subnets (LAN device via `getl3dev`, js:4836); deleted together with the other artifacts on instance deletion (js:5092-5127).
- All three run from `syncInstanceFirewallRule` (js:4876) on create/save; the feature flag is `setenv floodguard on` in the conf (parsed by status:1022).
- Metrics: `getSubChainMetrics` parses `firewallnft` counter lines (js:5130), dashboard chip `refreshFirewall` (js:5201), firewall info box (js:5279).

### Reachability probes (wizard gates)
- `checkport <host> <ext> <int> <proto>` (libexec:1226): temp nft chain + jump rule in `fw4 input`; probe = `uclient-fetch` (TCP, libexec:1320) or `nslookup -port=<ext>` (UDP, libexec:1323); verdict read from the chain counter (libexec:1328); cleanup libexec:1341-1358.
- `checksroute <wan-ip> <subnet>` (libexec:1369): temp SNAT chain to `<subnet>.254` (libexec:1438-1455), single ping of the WAN router (libexec:1487), cleanup libexec:1501-1503.
- Both are consumed by the wizard address check (`runPortForwardingSubCheck` wiz:597, `runStaticRoutingSubCheck` wiz:694) and the per-instance Port Info box (js:4211).

### Security model (layers)
1. rpcd ACL split — config role: full exec of the backend; status role: five read-only prefixes — `contracts/frontend-rpc.md`.
2. Backend sandbox — name/path/securepath gates, `writefile` umask 077 + 0600, `readstatus` whitelist — `contracts/filesystem.md`.
3. Secret hygiene — keys 0600, keys dir 0700, CA keys stripped from exports, secrets never in UCI — `contracts/filesystem.md`, `domains/key-management.md`.

## Exposure risk — profile download links (researched)

`symlink create` publishes a client `.ovpn` — which embeds the client private key and the tls-crypt-v2 client key — over plain HTTP at an unauthenticated URL with a 9-byte urandom token: `http://<lan-ip>/ovpn-downloads/ovpn-tmp-<token>-<inst>/<name>.ovpn` (libexec:795-843). Mitigations in place: RAM-only session copy (chmod 644), 0700 webroot with an `index.html` redirect (no listing), the URL is LAN-scoped (libexec:828-843), and the link is revoked on modal close (js:2477-2496) plus by `cleanup` (libexec:1984-1998). Residual risk: any LAN host that obtains or sniffs the URL (no TLS) can fetch a full profile with embedded secrets — this is the app's deliberate convenience trade-off.

## Key data structures

- Template placeholders/renames: `$ovpn_port`, `instance0` → consumed only by `generate_nft_file` (js:4774-4783)
- Generated nft artifacts: `<id>.nft` (table-pre), `<id>.jmp.nft` (chain-pre/input), `<id>.s2s.nft` (chain-pre/forward) — layout in `contracts/filesystem.md`
- fw4 objects per instance: chain `openvpn_floodguard_<id>`, sets `openvpn_block_ipv4_<id>`/`openvpn_block_ipv6_<id>` (renamed from the `instance0` originals, nft:30-41); UCI section names per `CFG.ID` (js:254-267)
- Transient probe objects: chains `luci_app_openvpn_plus_checkport_<ext>_<int>` / `…_checksroute_<net>__<wan>` in table `inet fw4` (libexec:1274, libexec:1462)

## Edge cases & known quirks

- The `checkport` UDP probe relies on busybox `nslookup -port=` issuing a query so the nft counter ticks; behavior across busybox versions is unverified. **TODO: verify** — libexec:1323
- `checksroute` source-NATs to `<subnet>.254` and pings the WAN router — it requires the WAN router to actually route/reply, so the verdict is a best-effort heuristic. **TODO: verify** — libexec:1440-1478, :1487
- The template carries `instance0`/`$ovpn_port` placeholders by design; no backend code touches them — instantiation is JS-only (libexec has no `nft -f` of the template; `cleanup` only deletes generated `instance*.nft`, libexec:1985).

## Cross-references

- `contracts/uci-model.md` — the seven firewall sections, `lan` masq side effect, idempotent writes
- `contracts/filesystem.md` — sandbox gates, nft file layout, download webroot
- `contracts/backend-cli.md` — `checkport`/`checksroute`/`firewallnft`/`firewallservice` rows
- `domains/instance-management.md` — `syncInstanceFirewallRule` caller and deletion cleanup
- `domains/wizard.md` — address-check gates consuming the probes
- `domains/status-monitoring.md` — flood-guard metrics chip in the polling loop
- `architecture/overview.md` — layer map and ACL transport facts
