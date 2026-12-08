# Domain: Instance Management

Status: CURRENT

## Purpose

Lifecycle of a VPN instance from creation to deletion: id allocation, `/etc/openvpn/luci/<id>.conf` assembly, key-file bootstrap, firewall sync, service effect, in-place editing, deletion and orphan sweeps. Port, proto, subnets and routing are conf-file data, never UCI options (`contracts/uci-model.md`).

_Citation shorthand: **js** = `root/www/luci-static/resources/view/vpn/openvpn.js` · **status** = `root/www/luci-static/resources/view/vpn/openvpn-status.js` · **libexec** = `root/usr/libexec/luci-app-openvpn-plus`._

## Invariants

- Instance ids MUST be `instance<N>` with N the lowest unused number — js:3719 (`getNextInstanceNumber`), js:4585 (`addNewInstance`)
- `createInstance` MUST write a complete UCI section (`enabled`/`role`/`config`/`displayname`) before anything references it — js:4530, option writes js:4551-4559
- Instance conf and per-role key files MUST be materialized in parallel by `syncInstanceFiles`; a missing conf is compiled from the templates — js:1646, task list js:1673-1693, compile path js:1703-1715
- Port/proto/subnets/DDNS/routing MUST be parsed from the conf text, never stored as UCI — status:629 (`parsePortFromConfig`), status:689, status:727, status:912
- Service/firewall effects MUST fire only from the patched `L.ui.changes.apply` hook, with `ucisortovpn` deferred ~3 s — js:1869-1886, js:1836-1844
- Firewall UCI writes MUST be diff-based (`safeUciSet/Add/Remove`) and flag a reload only when something changed — js:4895-4920, js:5078-5084
- Deletion MUST remove the UCI section, all seven `openvpn_*_<id>` firewall sections and the three nft files — js:4035, js:5092-5127
- Instance start/stop/restart MUST run the init.d triple sequence `stop → restart → reload` via the async `ovpnservice` worker — libexec:566-571, libexec:2530-2608
- Backend `cleanup` MUST delete orphan artifacts only when the derived instance name passes `internal_checkname` — libexec:1948-1952, sweep list libexec:1984-1998
- The `iroute` learn-address script (server confs' `client-connect`) MUST trust only the `CLIENT_CNAME_<n>`/`CLIENT_ROUTE_<n>` env injected by the app's own conf, MUST reject non-`iroute`/`iroute-ipv6` routes and subnets the kernel would route locally — libexec:883-1011

## Behavior

### Entry points
Dashboard creation box (`renderInstanceCreationBox` js:4704), wizard modal (`openWizardBtnClick` js:3572), manual client-import modal (js:4634), backup-import (js:4512) — all funnel into `addNewInstance` (js:4585) or `importOvpnClientProfileCallback` (js:1988).

### Creation (`addNewInstance` → `createInstance`)
1. `addNewInstance` (js:4585) computes id/devName, mirrors wizard port/proto; servers divert to the automated keygen modal (js:4621-4624), everything else falls through to `createInstance`.
2. `createInstance` (js:4530) → `syncInstanceFiles` (js:1646): `<id>.conf`, `ca_<id>.crt`, `<server|client>_<id>.{crt,key,tls2.key}` (+ `dh_<id>.pem` for servers) are seeded from the `*_default.*` factory set (`initFile` js:1694-1745).
3. UCI section written with `enabled` (auto-on for the first instance or wizard-driven), `role`, `config`, `displayname` (js:4535-4559).
4. `setenv sitetosite`/`floodguard` parsed from the new conf and `syncInstanceFirewallRule` runs (js:4567-4575); `ucisort` flag set, `L.uci.save()` (js:4578-4580).
5. `uciSaveApplyRestart` (js:1926) writes the `restart` timestamp, queues `ovpnservice restart|stop`, opens the LuCI apply dialog (js:1928-1949); the patched apply fires the workers (js:1880-1882) → libexec `ovpnservice_async` → init.d triple sequence; `ucisortovpn` renumbers sections ~3 s later (js:1841-1844 → libexec:1862-1922).

### Conf assembly
- `generateServerConfig` (js:1248) loads `server.default.conf` and normalizes it (`formatOpenVpnConfig` js:1180); per-instance key filenames, `dev tun<N-1>`, port/proto; the `status` placeholder becomes `/tmp/run/openvpn.instance<N>.status` (js:1286; `CFG.CONF.openvpn_instance_status`).
- Server IPv4 subnet `10.<7+instNum>.0.0/24` (`getServerSubnetFromInstNum` js:1140), IPv6 `fd00:db8:0:<N-1>::/64` (js:1154); data-cipher order flipped to CHACHA-first when `bestcrypto` says no AES (js:1163).
- Strategy branches: full-tunnel pushes (`redirect-gateway`/`block-outside-dns`, js:1325-1352) vs site-to-site blocks — `route`/`route-ipv6`, `script-security 2`, `setenv CLIENT_CNAME_<n>`/`CLIENT_ROUTE_<n>`, `client-connect "/usr/libexec/luci-app-openvpn-plus iroute"` (js:1375-1422).
- `setenv DDNS`/`DDNS_URL` markers and display-name comments land at the tail (js:1424-1440). `generateClientConfig` (js:1492) mirrors this for clients (`remote <server> <port>`).

### Editing
`handleInstanceSave` (js:3932) aborts on unchanged text (js:3938-3946), re-parses port/proto/sitetosite/floodguard **from the edited text** (js:3955-3970), writes the conf (js:3982), updates the RAM cache (js:3985-3997), re-syncs firewall sections (js:4000), then `uciSaveApplyRestart` when enabled or just a firewall reload otherwise (js:4003-4007). The conf file is the single source of truth for port/proto/strategy.

### Deletion
`handleInstanceDeletion` (js:4035): `window.confirm` → `L.uci.remove` (js:4041) + `removeInstanceFirewallRule` (js:4042: 7 firewall sections + 3 nft files, js:5092-5127) → `uciSaveApply` (js:4044-4063). Backend `cleanup` — fired unawaited on every dashboard load (js:5955) — garbage-collects orphan conf/nft/ovpn/key/ddns-status/download-link files of ids that are not active UCI sections (libexec:1962-2001).

## Key data structures

- `INSTANCE_TEMPLATE` — the per-instance RAM record (id, instNum, devName, displayName, ddns, role, port, portExtern, proto, floodGuard, serverSiteToSite, cipher, localIp, remoteClient, remoteSubnets, confContent, isRunning, pid, netstat, …) — status:106-134
- UCI section: `enabled`/`role`/`config`/`displayname` (+ write-only `restart` marker) — schema in `contracts/uci-model.md`
- Firewall name scheme `CFG.ID` (`openvpn_rule_`, `openvpn_inc_`, `openvpn_jmp_inc_`, `openvpn_s2s_inc_`, `openvpn_zone_`, `openvpn_fwd_lan_`, `openvpn_fwd_vpn_`) — js:254-267

## Edge cases & known quirks

- `ovpnstart` without an instance argument probes every `enabled=1` section but then runs `init.d openvpn stop ""`/`restart ""` with an **empty** argument (procd reportedly treats empty as "all"). **TODO: verify** — libexec:543-571
- `blocksToRemove` in `generateServerConfig` is declared and passed to `formatOpenVpnConfig` but never populated (dead code). **TODO: verify** — js:1298, js:1438
- The first instance is silently auto-enabled at creation; later instances follow the wizard/checkbox state. **TODO: verify** intent — js:4535-4559
- `/etc/config/openvpn-def` holds the factory-sample backup / decision marker written once by the first-visit migration modal (`checkAndManageDefaultConfig` js:3357, marker write js:3408) — resolved by research; see `contracts/uci-model.md`.

## Cross-references

- `contracts/uci-model.md` — UCI schema, firewall section table, openvpn-def lifecycle
- `contracts/backend-cli.md` — `ovpnservice`/`ucisortovpn`/`cleanup` semantics
- `contracts/filesystem.md` — instance/key file layout and path sandbox
- `architecture/data-flow.md` F1 — same creation path end-to-end
- `domains/wizard.md` — how wizard params drive creation · `domains/key-management.md` — keygen-modal branch · `domains/firewall-security.md` — what `syncInstanceFirewallRule` writes
