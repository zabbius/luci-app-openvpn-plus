# Contract: On-Disk Files & Path Sandbox

Status: CURRENT

## Purpose
Every file this app creates or consumes at runtime, who writes it, who reads it, and the three validation gates that form the path sandbox between the JS views and the root backend. Command surface in `contracts/backend-cli.md`; UCI schema in `contracts/uci-model.md`.

## Invariants
- All RPC file operations MUST resolve inside the `internal_securepath` whitelist; there is no way for LuCI callers to read or write anything else — root/usr/libexec/luci-app-openvpn-plus:263
- Files created via `writefile` MUST be 0600 (umask-077 subshell) and missing parents created 0755 — root/usr/libexec/luci-app-openvpn-plus:360
- `/etc/openvpn/keys` MUST be 0700 and generated key material 0600 — root/usr/libexec/luci-app-openvpn-plus:2146
- Download exposure MUST be token-randomized: `ovpn-tmp-<9-byte-hex>-<instance>` session dirs in RAM, symlinked from a 0700 `/www/ovpn-downloads` with an `index.html` that redirects to `/` (no directory listing) — root/usr/libexec/luci-app-openvpn-plus:822
- Orphan sweeps MUST keep only artifacts whose instance id is an active UCI section (`internal_cleaninst` re-checks each name before `rm -rf`) — root/usr/libexec/luci-app-openvpn-plus:1924
- Instance artifacts MUST live under `/etc/openvpn/luci/` and keys under `/etc/openvpn/keys/` with the `<instance-id>` naming scheme so `cleanup` and the views can address them — root/usr/libexec/luci-app-openvpn-plus:1962

## Shipped (read-only) templates — `root/etc/openvpn/luci/`
| File | Role |
|---|---|
| `server.default.conf` | Server instance template: `dev tun`, `proto udp`, `port 1194`, `server 10.8.0.0 255.255.255.0`, key paths in `/etc/openvpn/keys/*_default.*`, `status /tmp/run/openvpn.instance.status 5`, `setenv floodguard on`, `setenv logfilter on` — root/etc/openvpn/luci/server.default.conf:1 |
| `client.default.conf` | Client template: `remote 127.0.0.1 1194`, same status/key layout, `remote-cert-tls server` — root/etc/openvpn/luci/client.default.conf:1 |
| `default.nft` | Flood-guard nft template with `$ovpn_port` placeholder and per-instance names `openvpn_block_ipv4_instance0`, `openvpn_block_ipv6_instance0`, `openvpn_floodguard_instance0` — root/etc/openvpn/luci/default.nft:34 |

Not shipped and never in the repo: `/etc/config/openvpn`, key files, instance files — all runtime-created (see `contracts/uci-model.md`).

## Runtime layout
| Path | Writer | Reader | Notes |
|---|---|---|---|
| `/etc/openvpn/luci/<id>.conf` | JS `writefile` — root/www/luci-static/resources/view/vpn/openvpn.js:2233 | openvpn init.d (UCI `config` option), hotplug (greps `setenv DDNS`/`DDNS_URL`), status parser | Generated from templates; `status` placeholder becomes `openvpn.instance<N>.status` (:1286) and `dev tun` becomes `dev tun<N-1>`; s2s servers get `script-security 2` + `client-connect … iroute` (:1366, :1384) |
| `/etc/openvpn/luci/<id>.ovpn` | JS — root/www/luci-static/resources/view/vpn/openvpn.js:3283 | `symlink create` copies it into the RAM session dir | Inline client export uses a browser Blob, not this file |
| `/etc/openvpn/luci/<id>.nft` | JS `generate_nft_file` — root/www/luci-static/resources/view/vpn/openvpn.js:4760 | fw4 include (`table-pre`) | Flood-guard rules |
| `/etc/openvpn/luci/<id>.jmp.nft` | JS — root/www/luci-static/resources/view/vpn/openvpn.js:4802 | fw4 include (`chain-pre`, `input`) | Jump rule into the flood chain |
| `/etc/openvpn/luci/<id>.s2s.nft` | JS — root/www/luci-static/resources/view/vpn/openvpn.js:4833 | fw4 include (`chain-pre`, `forward`) | Site-to-site forwarding; deleted when no remote subnets |
| `/etc/openvpn/keys/{ca,server,client}_<id>.*`, `dh_<id>.pem`, `<id>.tls2.key` | JS (key editor/save) + keygen staging — root/www/luci-static/resources/view/vpn/openvpn-keygen.js:792 | conf files | 0600; names validated by `internal_checkname` |
| `/etc/openvpn/keys/*_default.*` (8 files) | backend `initkeys` — root/usr/libexec/luci-app-openvpn-plus:2109 | default templates | Real CA/server/client/dh/tls2 set; dummy fallback bodies if openssl fails |
| `/etc/config/openvpn`, `/etc/config/openvpn-def` | JS via writefile — root/www/luci-static/resources/view/vpn/openvpn.js:3408 | views, backend | See `contracts/uci-model.md` |
| `/var/run/openvpn.instance<N>.status` | openvpn daemon (`status /tmp/run/openvpn.instance<N>.status 5` directive) | JS `readstatus` — root/www/luci-static/resources/view/vpn/openvpn-status.js:1333 | the daemon writes under `/tmp/run/…` while the views read `/var/run/…`; both spellings are whitelisted in the backend (:239) |
| `/var/run/openvpn-ddns-<id>.status` | backend `ddnsservice` — root/usr/libexec/luci-app-openvpn-plus:1743 | same | Line 1: uptime at last update; line 2: update URL; 3600 s cooldown |
| `/var/run/openvpn-ddns-<id>.pid` | hotplug hook (`start-stop-daemon`) — root/etc/hotplug.d/openvpn/35-luci-app-openvpn-plus-lifecycle:60 | hook, backend wrapper | DDNS worker lifecycle |
| `/var/run/luci-app-openvpn-plus-ovpn-service.pid`, `…-firewall-service.pid`, `/var/run/openvpn.initkeys.pid`, `/var/run/openvpn.keygen-<id>.pid` | async wrappers — root/usr/libexec/luci-app-openvpn-plus:2530 | wrappers | Removed by worker traps |
| `/var/run/openvpn.keygen.lock` | backend `initkeys` — root/usr/libexec/luci-app-openvpn-plus:2109 | initkeys/keygen | Concurrency lock; read-only zone in sandbox |
| `/var/run/luci-app-openvpn-plus-bootup.lock` | iface hotplug — root/etc/hotplug.d/iface/35-luci-app-openvpn-plus-bootup:22 | hotplug | PID-mutex against parallel boot checks |
| `/proc/uptime`, `/proc/<pid>` | kernel | `readstatus`; `statfile` for process start time — root/www/luci-static/resources/view/vpn/openvpn-status.js:1253 | `/proc/<pid>` restricted to numeric PIDs |
| `/tmp/luci-ovpn-plus/ovpn-tmp-<token>-<id>/<name>.ovpn` | backend `symlink create` — root/usr/libexec/luci-app-openvpn-plus:761 | uhttpd via webroot symlink | RAM copy, chmod 644 |
| `/www/ovpn-downloads/ovpn-tmp-<token>-<id>` → symlink to the RAM dir | backend `symlink create` — root/usr/libexec/luci-app-openvpn-plus:761 | mobile clients | Webroot 0700 + redirect `index.html`; deleted per instance by `symlink delete`/`cleanup` |
| `/tmp/openvpn.keygen.log`, `/tmp/openvpn.keygen.<asset>.tmp` | backend `keygen` — root/usr/libexec/luci-app-openvpn-plus:2259 | JS polls log/asset content — root/www/luci-static/resources/view/vpn/openvpn-keygen.js:595 | Read-only in sandbox; `keygenclean` wipes them |

## Sandbox gates (exact rules)
**`internal_checkname(name)`** — root/usr/libexec/luci-app-openvpn-plus:111
Reject: empty; contains `..`; contains `/`.
Allow: only characters `a-zA-Z0-9._=+\@~-` (case pattern `*[!a-zA-Z0-9._=+\@\~-]*` rejects everything else).

**`internal_checkpath(path)`** — root/usr/libexec/luci-app-openvpn-plus:179
Reject: empty; `..`; backslash; any of `; & | $ \` ´ < > @` or space; tab/newline/CR; wildcards `*` and `?` (checked outside `case`, since those are glob operators).

**`internal_securepath(path, mode)`** — root/usr/libexec/luci-app-openvpn-plus:263, whitelist `case` at :281
- `/proc/uptime` — read only; write blocked
- `/proc/<digits>` — read only; non-numeric PIDs rejected
- Read-only zone (write blocked): `/var/run/openvpn.keygen.lock`, `/var/run/fw4.state`, `/var/run/openvpn.*.status`, `/tmp/openvpn.keygen*`, `/tmp/run/openvpn.*.status`
- Full read+write: `/etc/config/openvpn`, `/etc/config/openvpn-def`, `/etc/openvpn/luci/*`, `/etc/openvpn/keys/*`
- Everything else: `ERROR: Access denied. Protected path.`

**`readstatus` whitelist (stricter than securepath)** — root/usr/libexec/luci-app-openvpn-plus:239
Exactly: `/proc/uptime`, `/var/run/openvpn.*.status`, `/tmp/run/openvpn.*.status`, `/etc/openvpn/luci/*.conf`.

Layering: rpcd ACL prefix rules (`contracts/frontend-rpc.md`) decide **who** may exec which command; these gates decide **what** the command may touch.
