# Domain: Status Monitoring

Status: CURRENT

## Purpose

The shared status engine (`openvpn-status.js`) and its consumers: the main dashboard table, the Status-Overview include card, the log terminal, plus the caches and polling cadence behind them. Data sources are strictly ubus `service.list`, whitelisted status files and sysfs counters — never the OpenVPN management socket.

_Citation shorthand: **status** = `root/www/luci-static/resources/view/vpn/openvpn-status.js` · **js** = `root/www/luci-static/resources/view/vpn/openvpn.js` · **inc** = `root/www/luci-static/resources/view/status/include/35_openvpn.js` · **libexec** = `root/usr/libexec/luci-app-openvpn-plus`._

## Invariants

- A failed refresh MUST NOT overwrite cached `appData` with empty data: Check A aborts on ubus/session failure, Check B aborts when the instance array is empty while UCI lists profiles — status:1773-1780, status:1790-1797
- Both pollers MUST be re-entrancy locked so overlapping ticks cannot stack — js:5851-5873 (`pollKeyReadyLocked`), js:5888-5930 (`pollRefreshLocked`)
- RPC failures MUST resolve instead of throwing: every declared call sits behind `L.resolveDefault` — status:177-217; rule in `contracts/frontend-rpc.md`
- The include card MUST NOT register its own poller; it renders once per `load()` — inc:74-81, inc:156-171
- The client-list cache MUST invalidate when the status file is older than `clientRefresh * 5` — status:1316-1322
- Netstat rows MUST be skipped on backend error/empty output, never rendered as zero traffic — status:386-393
- Log reads MUST use the dedicated `/sbin/logread` exec with pattern filters — js:5322-5340

## Behavior

### Refresh pipeline (`refreshLiveDashboard` status:1763-1820)
1. `Promise.all([rpcGetServiceStatus, L.uci.changes(), getSystemUptime])` (status:1766-1770; uptime via `readstatus /proc/uptime`, status:340-350).
2. Guards (Check A/B above) → `readInstanceStatus` fan-out, one promise per UCI section (status:1407-1436), each merging: `service.list` running/pid, conf parse (`getInstanceConfig` status:1144-1248, mtime/size-cached), client list from the OpenVPN status file (`getConnectedClientsStatus` status:1297-1356), process start time from `statfile /proc/<pid>` + uptime delta (status:1250-1295).
3. `refreshNetStat` (status:351-446) fires parallel `getnetstat <dev>` calls for running instances; a DCO sanity fix compares client session bytes against the device counters (status:424-443).
4. `getStatusTable` replaces the table node, then `getCurrentOvpnState` + `getTooltipNode` fire the consumer callback (status:1800-1811).

### Polling cadence
- Main dashboard: 5 s `L.Poll` running dashboard + log + firewall refresh (`setupMainRefresh` js:5888-5930, registration js:5929); factory-keys lock screen: 2 s poll (`setupPollDefaultKeysReady` js:5851-5873).
- Include card: no poller — single `refreshLiveDashboard` run in `load()` (inc:156-171); `onLoad` only registers a `luci-request-error` listener (403 / code 6 → pending badge) and fetches version info (status:1822-1841).
- **TODO: verify** — the include never refreshes afterwards and can show stale data on long-lived pages; intent unconfirmed — inc:74-176

### Parsers (conf text → instance fields)
port status:629 · proto status:689 · ddns status:727 · remote subnets status:912 · clientRefresh status:992 · site-to-site status:1014 · floodguard status:1022 · MAC-seeded default port `calcPortFromId` = `0xE000 + seed + N` (status:606).

### Tables & include card
- `getStatusTable` (status:1538-1677) — 9 columns: VPN #, Instance, Type badge, Status (Pending / Running (PID) / Creating / Error / Disabled), Local IP/Port, Remote node (connected clients with CN/since/session bytes via `renderRemoteNode` status:1438-1495), Encryption, Transfer (▲tx/▼rx bytes+packets), UpTime (status:1517).
- Include card renders the state badge box + table (inc:99-141); pending state comes from `getPendingInstances` over `L.uci.changes()` (status:1056-1078).
- **TODO: verify** — `getPendingInstances` reacts only to `set … enabled` changes; staged port/proto/displayname edits produce no pending badge (possibly intended) — status:1056-1078
- **TODO: verify** — `ovpnPending` exists twice: delegating shim js:1854-1868 vs authoritative `L.session.isAlive()` version status:1026-1046; the shim depends on `ovpnPending.init(appData)` at load (js:5979). Intent unconfirmed.

### Log terminal
`renderLogBox` (js:5476) renders `colorizeLogLines` output (js:5391); "Clear Log" stores a timestamp cutoff in `sessionStorage['openvpn_log_stamp']` (js:5443, key constant js:256); `parseLogLines` (js:5601) applies the cutoff; the refresh loop uses `callLogRead` (js:5331-5340) over `logreadNativeRpc` (js:5322-5326).

## Key data structures

- `INSTANCE_TEMPLATE` / `CLIENT_TEMPLATE` — status:106-134, status:136-144
- `openVpnInfo` — MAC seed, OpenVPN/OpenSSL/mbedTLS/wolfSSL/DCO versions (status:280-287, via `getmac` status:294 / `ovpnver` status:310)
- `getnetstat` pipe `rxb|txb|rxp|txp|true|iface` — libexec:132-165; semantics in `contracts/backend-cli.md`
- Caches: `netCache` 60 s TTL (js:653-662), `networkStructure` 10 s promise cache (js:925-933), `configAssetCache`/`statusFileCache` keyed by mtime+size (status:154-155)

## Edge cases & known quirks

- Status-file path duality: the daemon writes `/tmp/run/openvpn.<inst>.status` while parts of the UI read the `/var/run/…` spelling; both spellings are whitelisted in `readstatus` — libexec:239-247; noted in `contracts/filesystem.md`
- The master enable-toggle passes `'0'`/`'1'` strings into `updateStatusBoxVisuals`, so after enabling the badge can render "disabled" styling until the next poll. **TODO: verify** — js:3542, js:3550 vs js:3451
- Version/capability display depends on `ovpnver` passthrough; a missing openvpn binary degrades the info box, not the table — libexec:478-487.

## Cross-references

- `contracts/frontend-rpc.md` — status-role ACL and the five read-only commands
- `contracts/backend-cli.md` — `getnetstat`/`readstatus`/`statfile`/`getmac`/`ovpnver` rows
- `domains/instance-management.md` — the parsed conf fields feed `INSTANCE_TEMPLATE`
- `domains/firewall-security.md` — flood-guard metrics chip in the refresh loop
- `architecture/data-flow.md` F5 — refresh flow with failure paths
