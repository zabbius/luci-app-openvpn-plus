# Contract: Backend CLI (`/usr/libexec/luci-app-openvpn-plus`)

Status: CURRENT

## Purpose
The single privileged backend of the app: a POSIX shell script dispatched by `case "$1"` at the bottom of the file. LuCI views exec it over rpcd `file.exec`, the openvpn hotplug hook launches its DDNS worker, and the OpenVPN daemon invokes `iroute` as a `client-connect` script. This document enumerates every dispatchable command with args, output shape and exit codes. Anything not listed here is not callable.

## Invariants
- Every dispatchable `$1` MUST be one of the 39 words in the dispatcher; unknown words print usage and return 1 — root/usr/libexec/luci-app-openvpn-plus:2778
- Free-form name arguments (instance, chain, display name, keygen params) MUST pass `internal_checkname`: non-empty, no `/`, no `..`, every char in `[a-zA-Z0-9._=+\@~-]` — root/usr/libexec/luci-app-openvpn-plus:111
- Path arguments MUST pass `internal_checkpath`: non-empty, no `..`, no backslash, none of `; & | $ \` ´ < > @ space`, no tab/newline/CR, no `*` or `?` wildcards — root/usr/libexec/luci-app-openvpn-plus:179
- `readfile`/`writefile`/`removefile`/`statfile` paths MUST be accepted by `internal_securepath`; everything outside its whitelist fails with `ERROR: Access denied. Protected path.` — root/usr/libexec/luci-app-openvpn-plus:263
- Validation and access failures MUST print `ERROR: ...` to stderr and return nonzero; success data goes to stdout only — root/usr/libexec/luci-app-openvpn-plus:220
- Optional delay arguments MUST be digits 1–60 (`internal_validatesleep`) — root/usr/libexec/luci-app-openvpn-plus:489
- Service control and key generation MUST run detached via the `_async` wrappers (`start-stop-daemon -S -b -m` + pidfile); the `_worker` forms are the only long-running processes — root/usr/libexec/luci-app-openvpn-plus:2530
- The process MUST exit with the dispatcher's return code — root/usr/libexec/luci-app-openvpn-plus:2825

## Dispatch protocol
- The dispatcher maps `$1` to a function and hands over the full argument list (`"$@"`); each function `shift`s off the command word before reading arguments — root/usr/libexec/luci-app-openvpn-plus:2778
- The public command list is mirrored verbatim in `usage()`; keep both in sync when adding commands — root/usr/libexec/luci-app-openvpn-plus:2766

## Sync commands (31)
| `$1` | Arguments | stdout on success | exit |
|---|---|---|---|
| `getl3dev` | — | l3_device of `lan` via ubus; fallback `br-lan` | 0; 1 on fallback — :13 |
| `getmac` | — | LAN device MAC; `00:00:00:00:00:00` fallback | 0; 1 on fallback — :41 |
| `lanip` | `[cidr]` | LAN IP (+`/mask` with `cidr`); IPv4 first, IPv6 fallback; `0.0.0.0[/0]` fallback | 0; 1 on fallback — :61 |
| `getnetstat` | `<iface>` | `rxb\|txb\|rxp\|txp\|true\|iface` from sysfs; `0\|0\|0\|0\|false\|unknown` on argc error, `\|invalid` on bad name, `\|false\|iface` when sysfs missing | 0; 1 on param errors — :132 |
| `bestcrypto` | — | `AES` if `/proc/cpuinfo` has aes/pmull, else `CHACHA` | 0 — :167 |
| `readstatus` | `<path>` | cat of whitelisted path; blank line if missing | 0; 1 on validation/denial — :217 |
| `readfile` | `<path>` | cat; blank line if missing | 0; 1 on sandbox denial — :329 |
| `writefile` | `<path> <content>` | — (creates parent dir 0755, file 0600 via umask 077 subshell) | 0; 1 on sandbox denial — :360 |
| `removefile` | `<path>` | — (`rm -f`, no error if absent) | 0; 1 on sandbox denial — :401 |
| `statfile` | `<path>` | `{"type":"file\|directory\|symlink\|none","size":N,"mtime":N}` | 0; 1 when missing (JSON `none`) — :427 |
| `ovpnver` | — | `openvpn --version` output | 0; 1 if binary missing — :478 |
| `ovpnstart` | `[instance] [sleep]` | — (if `openvpn(<inst>)` not in ps: init.d stop→restart→reload) | 0 — :510 |
| `ovpnrestart` | `[instance] [sleep]` | — (unconditional stop→restart→reload) | last init.d command's status — :577 |
| `ovpnstop` | `[instance] [sleep]` | — (stop run twice) | 0 — :610 |
| `firewallnft` | `<chain>` | `nft list chain inet fw4 <chain>` | 0; 1 on validation — :670 |
| `openssldgst` | `<-sha256\|-sha512\|-sha384\|-sha1\|-md5> <content>` | clean hex digest (no ` *stdin` suffix) | 0; 1 on errors — :697 |
| `symlink` | `<instance> <create\|delete> [display-name]` | `SUCCESS: http://<lanip>/ovpn-downloads/ovpn-tmp-<token>-<instance>/<name>.ovpn` or `SUCCESS: Link directory and static profile deleted from RAM.` | 0; 1 on errors — :761 |
| `iroute` | `<tmpfile>`; env `common_name`, `CLIENT_CNAME_n`, `CLIENT_ROUTE_n` | — (writes `iroute …` line for the matching CN; logs tag `openvpn-luci`) | 0 authorized; 1 rejected — :945 |
| `cleanipdns` | `<string>` | input stripped of spaces/scheme/path/port/brackets | 0; 1 when empty — :1021 |
| `checkip` | `<ip>` | cleaned lower-case IPv4/IPv6 | 0; 1 invalid — :1071 |
| `resolveip` | `<host>` | resolved + validated IP (dual-stack nslookup) | 0; 1 unresolvable — :1182 |
| `checkport` | `<host> <ext> <int> <tcp\|udp> [-debug]` | `PORT_OPEN` / `PORT_CLOSED` (probe via temp nft chain `luci_app_openvpn_plus_checkport_<ext>_<int>`) | 0 open; 1 closed/errors — :1226 |
| `checksroute` | `<wan-ip> <subnet> [-debug]` | `ROUTE_OPEN` / `ROUTE_CLOSED` (temp NAT snat chain + single ping) | 0 open; 1 closed/errors — :1369 |
| `checkddns` | `<domain\|ip>` | resolved IP if pingable (1–2 pings) | 0; 1 — :1510 |
| `publicip` | — | public WAN IP (Google TXT reflection, OpenDNS fallback) | 0; 1 — :1543 |
| `wgetddns` | `<url> <domain>` | human status sentence; 3 wget attempts; provider-response classification (good/nochg/badauth/nohost/…) | 0/1 — :1588 |
| `ddnsservice` | `<domain> <url> <instance>` | — (infinite 60 s loop; 3600 s cooldown; two-line status file) | never returns — :1743 |
| `ucisortovpn` | — | — (`uci reorder` of numbered `openvpn.*` sections + `uci commit openvpn` when out of order) | 0 — :1862 |
| `cleanup` | — | — (deletes orphan instance conf/nft/ovpn/key/ddns-status/download-link files) | 0 — :1962 |
| `keymeta` | `<filename>` | `TYPE:…` / `WARNING:…` / `ERROR:…` / `INVALID:…` inspection lines for `/etc/openvpn/keys/<filename>` | 0; 1 empty/missing — :2005 |
| `keygenclean` | — | — (`rm -f /tmp/openvpn.keygen.*`) | 0 — :2102 |

Note: `$1 firewallservice` is **not** the sync engine; the dispatcher routes it to `firewallservice_async`. The sync `firewallservice()` function at :643 is reachable only via its worker.

## Async wrappers (public) and workers (internal)
| `$1` (public) | Arguments | Pidfile | Worker (`$1 <name>_worker`) → engine |
|---|---|---|---|
| `firewallservice` | `<start\|stop\|restart>` | `/var/run/luci-app-openvpn-plus-firewall-service.pid` | `firewallservice_worker` → `firewallservice <cmd> 3` — :2610, :2639, :643 |
| `ovpnservice` | `<start\|stop\|restart> <instance>` | `/var/run/luci-app-openvpn-plus-ovpn-service.pid` | `ovpnservice_worker` → `ovpnstart`/`ovpnrestart`/`ovpnstop <instance> 3` — :2530, :2564 |
| `initkeys` | — | `/var/run/openvpn.initkeys.pid` (exit 0 if already running) | `initkeys_worker` → `initkeys` — :2673, :2685, :2109 |
| `keygen` | `<type> [instance] [bits] [days] [cname] [custom]` (≤6 args, all checkname-clean) | `/var/run/openvpn.keygen-<instance>.pid` | `keygen_worker` → `keygen` — :2697, :2728, :2259 |

- Wrappers kill a stale worker (`start-stop-daemon -K`) before relaunching, then start detached with `-S -b -m -p <pidfile> -x "$0" -- <worker> <args>` — root/usr/libexec/luci-app-openvpn-plus:2554
- Workers install `trap 'rm -f "$pidfile"' EXIT INT TERM` so the pidfile never outlives the process — root/usr/libexec/luci-app-openvpn-plus:2582
- `keygen` types (`case "$type"`): `ca`, `server-key`, `server-cert`, `client-key`, `client-cert`, `dh`, `server-tls2`, `client-tls2`; each type stages into `/tmp/openvpn.keygen.<asset>.tmp` with a run log at `/tmp/openvpn.keygen.log` — root/usr/libexec/luci-app-openvpn-plus:2302
- `initkeys` generates the eight `*_default.*` key files (or non-functional dummy fallbacks if openssl/openvpn fail) under `/etc/openvpn/keys` guarded by lock `/var/run/openvpn.keygen.lock` — root/usr/libexec/luci-app-openvpn-plus:2109

## Non-LuCI callers
- The OpenVPN daemon calls `iroute`: generated server confs contain `script-security 2` and `client-connect "/usr/libexec/luci-app-openvpn-plus iroute"` — root/www/luci-static/resources/view/vpn/openvpn.js:1366
- The openvpn hotplug hook launches `ddnsservice <domain> <url> <instance>` detached on tunnel `up` and kills it on `down` — root/etc/hotplug.d/openvpn/35-luci-app-openvpn-plus-lifecycle:60
- The iface bootup hotplug restarts stopped enabled instances directly via `/etc/init.d/openvpn` (it does not call this script) — root/etc/hotplug.d/iface/35-luci-app-openvpn-plus-bootup:61-74
