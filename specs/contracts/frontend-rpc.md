# Contract: Frontend → Backend RPC Surface

Status: CURRENT

## Purpose
How the LuCI views reach system state: the two native ubus RPCs they may declare, the exec wrapper semantics, every backend call site, and the rpcd ACL grants that make these calls legal. Command semantics live in `contracts/backend-cli.md`; path rules in `contracts/filesystem.md`.

## Invariants
- Backend exec MUST go through the `luci_app_openvpn_plus()` wrapper — a `file.exec` ubus call with command `/usr/libexec/luci-app-openvpn-plus` and the subcommand as `params` array — root/www/luci-static/resources/view/vpn/openvpn.js:407
- A backend exit code ≠ 0 MUST surface as the string `ERROR: CODE_<code>`; a transport failure MUST surface as `''`; stdout is trimmed (or the single trailing newline stripped when `skipTrim=true`) — root/www/luci-static/resources/view/vpn/openvpn.js:420
- `openvpn.js` owns the canonical RPC helpers and exports them as the frozen `secureFileCallbacks` bag; `openvpn-keygen.js` and `openvpn-wizard.js` MUST NOT declare their own `file.exec` RPCs — they receive the bag as a function argument — root/www/luci-static/resources/view/vpn/openvpn.js:511
- `openvpn-status.js` may declare only its own read-only copies (wrapper + `getmac`, `ovpnver`, `getnetstat`, `readstatus`, `statfile`) — root/www/luci-static/resources/view/vpn/openvpn-status.js:168
- OpenVPN run state MUST come from ubus `service.list` with name `openvpn` (`expect: {'openvpn': {}}`), never from a shell — root/www/luci-static/resources/view/vpn/openvpn.js:438
- System log reads MUST use the dedicated `logreadNativeRpc` (`file.exec` of `/sbin/logread`) with line filters — root/www/luci-static/resources/view/vpn/openvpn.js:5322
- The main view loads exactly two UCI configs, `openvpn` and `firewall`; the status-page include only loads `openvpn` and delegates rendering to `openvpn-status` — root/www/luci-static/resources/view/vpn/openvpn.js:5966
- Long-running actions (service control, keygen, initkeys) MUST be fired detached (`setTimeout(0)` style) against the async wrappers so the UI never blocks on them — root/www/luci-static/resources/view/vpn/openvpn.js:1836

## rpcd ACL grants
Two profiles under `root/usr/share/rpcd/acl.d/`:

**`luci-app-openvpn-plus`** (config role; the menu entry depends on it — root/usr/share/luci/menu.d/luci-app-openvpn-plus.json:6):
- read: `cgi-bin: luci`; `uci: openvpn`; ubus `system info`, `service list`, `network status`; file exec `/sbin/logread`
- write: `uci: openvpn`; file exec `/usr/libexec/luci-app-openvpn-plus`

**`luci-app-openvpn-plus-status`** (read-only role), read only:
- `cgi-bin: luci`; `uci: openvpn`; ubus `system info`, `service list`, `network status`
- file exec restricted to five command prefixes: `… getmac`, `… ovpnver`, `… getnetstat *`, `… readstatus *`, `… statfile *` — root/usr/share/rpcd/acl.d/luci-app-openvpn-plus-status.json:13-17

Consequence: write-capable users can exec every backend subcommand (the second gate is the backend sandbox, `contracts/filesystem.md`); status-only users are cut down to the five read-only commands at the ACL layer.

## Wrapper and helper semantics (openvpn.js)
- `luci_app_openvpn_plus(args, skipTrim)` — args as array or single string; see invariant above for return mapping — root/www/luci-static/resources/view/vpn/openvpn.js:413
- `secureReadFile(path)` → string or `null` (readfile, skipTrim) — root/www/luci-static/resources/view/vpn/openvpn.js:458
- `secureWriteFile(path, content)` → 0, or -1 when stdout contains `ERROR:` — root/www/luci-static/resources/view/vpn/openvpn.js:470
- `secureRemoveFile(path)` → bool — root/www/luci-static/resources/view/vpn/openvpn.js:483
- `secureStatFile(path)` → parsed statfile JSON or `null` — root/www/luci-static/resources/view/vpn/openvpn.js:495
- `sha256sum(text)` → hash via `openssldgst -sha256` — root/www/luci-static/resources/view/vpn/openvpn.js:553

## Call-site map
Every JS→backend call in the repo (`CFG.LIBEXEC.*` values are the subcommand words, `CFG.FILE.*` the sandboxed paths):

| Subcommand | Call sites (view:line) | Purpose |
|---|---|---|
| `readfile` | openvpn.js:461 | conf/key/log content (secureReadFile) |
| `writefile` | openvpn.js:473 | instance confs, key files, `.ovpn` bundles, nft scripts, `/etc/config/openvpn-def` marker |
| `removefile` | openvpn.js:486 | nft script deletion when firewall sections drop |
| `statfile` | openvpn.js:498; openvpn-status.js:233 | existence/mtime probes (keygen lock at openvpn.js:5796, `/proc/<pid>` liveness at openvpn-status.js:1253) |
| `openssldgst` | openvpn.js:555 | DDNS token hashing (dynu) |
| `getl3dev` | openvpn.js:4836 | LAN device name for nft metrics |
| `getmac` | openvpn-status.js:294 | status page MAC display |
| `lanip` | openvpn.js:675, :700 (`cidr`) | LAN IP + subnet math |
| `getnetstat` | openvpn-status.js:374 | per-instance interface counters |
| `bestcrypto` | openvpn.js:1164 | AES/CHACHA cipher-order choice |
| `publicip` | openvpn.js:748 | default DDNS endpoint |
| `checkddns` | openvpn.js:797, :833 | DDNS reachability (existing hosts; wizard validation) |
| `cleanipdns` | openvpn.js:816 | host string sanitizer |
| `checkport` | openvpn.js:859 | wizard external-port probe |
| `checksroute` | openvpn.js:880 | wizard static-route probe |
| `wgetddns` | openvpn.js:900 | manual DDNS update trigger |
| `ovpnservice` | openvpn.js:1836 | detached start/stop/restart per instance |
| `ucisortovpn` | openvpn.js:1843 | section renumber after add (3 s delay) |
| `symlink` | openvpn.js:2398 (`create`), :2477 (`delete`) | mobile download links |
| `keymeta` | openvpn.js:3788 | key editor validation |
| `firewallservice` | openvpn.js:4750 (`restart`) | detached firewall reload after UCI sync |
| `firewallnft` | openvpn.js:5132 | flood-guard sub-chain counters |
| `readstatus` | openvpn-status.js:222 | status/openvpn-instance status files |
| `ovpnver` | openvpn-status.js:310 | version + capability parse |
| `keygen` | openvpn-keygen.js:573, :624, :634 | PKI/TLSv2 generation steps |
| `keygenclean` | openvpn-keygen.js:512 | staging cleanup |
| `initkeys` | openvpn.js:5951 | detached default-key bootstrap |
| `cleanup` | openvpn.js:5955 | detached orphan sweep |

Views without backend calls: `openvpn-wizard.js` (pure UI + callbacks from openvpn.js — `WIZARD_DATA_TEMPLATE` carries `networkCallbacks`/`addNewInstanceCallback`, root/www/luci-static/resources/view/vpn/openvpn-wizard.js:256) and `status/include/35_openvpn.js` (loader only — root/www/luci-static/resources/view/status/include/35_openvpn.js:77).

## Non-exec interactions
- `service.list` → `rpcGetServiceStatus()` returns the procd instance data of service `openvpn` — root/www/luci-static/resources/view/vpn/openvpn.js:447
- `logread` exec is filtered (e.g. dropping `--script-security` noise) before rendering — root/www/luci-static/resources/view/vpn/openvpn.js:5349
- UCI reads/writes go through `L.uci.*` with config names `openvpn` and `firewall` only; schema in `contracts/uci-model.md`
