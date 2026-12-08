# Contract: UCI Model (`/etc/config/openvpn` + firewall writes)

Status: CURRENT

## Purpose
The UCI data owned by this app: the `openvpn` config (section schema, creation, runtime-managed options) and the `firewall` sections the views synthesize per instance. Port, protocol and topology are **not** UCI options — they live in the instance conf files.

## Invariants
- The repo MUST NOT ship `/etc/config/openvpn`; the file is created at runtime (factory-sample migration or fresh base) — repo ships no `root/etc/config/` file; creation at root/www/luci-static/resources/view/vpn/openvpn.js:3410
- `/etc/config/openvpn-def` MUST exist as the marker/backup file: factory `openvpn` samples are moved there, or a comment marker records the user's choice; it is write-once per decision — root/www/luci-static/resources/view/vpn/openvpn.js:3408
- Instance sections MUST be named `instance<N>` with type `openvpn`, created only via `createInstance` — root/www/luci-static/resources/view/vpn/openvpn.js:4536
- Every instance section MUST set `enabled`, `role` and `config` at creation; `config` always points at `/etc/openvpn/luci/<section-id>.conf` — root/www/luci-static/resources/view/vpn/openvpn.js:4551
- `openvpn.<id>.restart` is write-only within the app: set to an ISO timestamp when a save needs a service restart; nothing in the repo reads it — root/www/luci-static/resources/view/vpn/openvpn.js:1932
- `devname` and `server_common_name` are runtime-managed: written and committed by the openvpn hotplug hook only (never by the views) — root/etc/hotplug.d/openvpn/35-luci-app-openvpn-plus-lifecycle:36
- Firewall sections MUST use the `openvpn_*_<instance-id>` name scheme from `CFG.ID` and be fully removed by `removeInstanceFirewallRule` (save + reload request) — root/www/luci-static/resources/view/vpn/openvpn.js:258
- Views may only `uci.load`/read/write configs `openvpn` and `firewall` (plus read-only `network.lan.*` and `ddns.*.lookup_host` lookups) — root/www/luci-static/resources/view/vpn/openvpn.js:5966
- Numeric section ordering MUST be restored by the backend (`ucisortovpn` runs `uci reorder` + `uci commit openvpn`) rather than by the UI — root/usr/libexec/luci-app-openvpn-plus:1862

## `/etc/config/openvpn` schema
Section type `openvpn`, one section per VPN instance (`instance1`, `instance2`, …):

| Option | Set by | Meaning |
|---|---|---|
| `enabled` | views (create/checkbox/bulk-toggle) — root/www/luci-static/resources/view/vpn/openvpn.js:4389 | `'1'`/`'0'`; read by status views (:521) and backend self-healing (:510) |
| `role` | views at creation — root/www/luci-static/resources/view/vpn/openvpn.js:4552 | `server` \| `client` (constant `OPENVPN.ROLE`) |
| `config` | views at creation — root/www/luci-static/resources/view/vpn/openvpn.js:4553 | `/etc/openvpn/luci/<id>.conf` path handed to the openvpn init script |
| `displayname` | views (creation/rename) — root/www/luci-static/resources/view/vpn/openvpn.js:4373 | optional human label; UI falls back to `Instance <N>` |
| `restart` | views on service-relevant saves — root/www/luci-static/resources/view/vpn/openvpn.js:1932 | ISO-8601 UTC timestamp marker (`YYYY-MM-DDTHH:MM:SSZ`), write-only |
| `devname` | hotplug hook on tunnel `up` — root/etc/hotplug.d/openvpn/35-luci-app-openvpn-plus-lifecycle:36 | real tun device (e.g. `tun0`); read by status view (openvpn-status.js:252) |
| `server_common_name` | hotplug hook on client tunnel `up` — root/etc/hotplug.d/openvpn/35-luci-app-openvpn-plus-lifecycle:79 | CN parsed from logread `Peer Connection Initiated … [CN]`; read by status view (openvpn-status.js:490) |

Port, protocol, subnets, DDNS and routing data are parsed from the conf file contents, not stored as UCI options.

## Firewall sections (written by `syncInstanceFirewallRule`, openvpn.js:4875)
Section names = `CFG.ID` prefix + instance id (openvpn.js:258):

| Section (type) | Name | Options written |
|---|---|---|
| `rule` | `openvpn_rule_<id>` | `name=openvpn_server_<id>`, `src=wan`, `dest_port`, `proto` (udp/tcp), `target=ACCEPT`, `enabled=1` (server only; removed on role change) — openvpn.js:4943 |
| `include` | `openvpn_inc_<id>` | flood-guard script: `type=nftables`, `path=/etc/openvpn/luci/<id>.nft`, `position=table-pre`, `enabled=1` — openvpn.js:4965 |
| `include` | `openvpn_jmp_inc_<id>` | jump include: `type=nftables`, `path=<id>.jmp.nft`, `position=chain-pre`, `chain=input`, `enabled=1` — openvpn.js:4978 |
| `include` | `openvpn_s2s_inc_<id>` | site-to-site include: `type=nftables`, `path=<id>.s2s.nft`, `position=chain-pre`, `chain=forward`, `enabled=1` — openvpn.js:5014 |
| `zone` | `openvpn_zone_<id>` | `name=vpn_zone_<id>`, `device=<devname>`, `input/output/forward=ACCEPT`, `mtu_fix=1`, `enabled=1` — openvpn.js:5032 |
| `forwarding` | `openvpn_fwd_lan_<id>` | `src=lan`, `dest=vpn_zone_<id>`, `enabled=1` — openvpn.js:5061 |
| `forwarding` | `openvpn_fwd_vpn_<id>` | `src=vpn_zone_<id>`, `dest=lan`, `enabled=1` — openvpn.js:5067 |

Side effects on the shared config: `lan` zone `masq` is set to `1` in AP/double-NAT topologies and `0` otherwise (openvpn.js:5053); any change saves the buffer and flags a firewall reload (openvpn.js:5073). Instance deletion removes all seven sections plus the three nft files and requests reload (openvpn.js:5122).

All firewall sections are created idempotently (`safeUciAdd`/`safeUciSet` compare before writing) so repeated saves don't dirty the changeset.

## Lifecycle of `/etc/config/openvpn`
1. First visit of the dashboard: if `/etc/config/openvpn-def` is absent the migration modal offers to move factory `openvpn` samples to `openvpn-def` and start a clean base config, or to keep them (marker only) — root/www/luci-static/resources/view/vpn/openvpn.js:3360
2. Instance creation (`createInstance`): `L.uci.add('openvpn','openvpn','instance<N>')` + the three mandatory options above; wizard results (`WIZARD_PARAMS_TEMPLATE`) feed `displayname` — root/www/luci-static/resources/view/vpn/openvpn.js:4556
3. Saves go through `L.uci.save()` + the standard LuCI apply flow; the `restart` timestamp records why a service restart is pending — root/www/luci-static/resources/view/vpn/openvpn.js:1894
4. Numbering repairs and commit run in the backend (`ucisortovpn`) — root/usr/libexec/luci-app-openvpn-plus:1862
