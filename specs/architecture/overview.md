# Architecture — Overview

Status: CURRENT

## Purpose

What this package installs, how the layers stack (LuCI views → rpcd/ubus → libexec shell CLI → OpenVPN/fw4), and the process model that manages OpenVPN without shipping an init script of its own. Flows are described in [data-flow.md](data-flow.md).

## Invariants

- The browser must reach the system only via ubus: `file` exec of `/usr/libexec/luci-app-openvpn-plus`, `service` list, `system` info, `network` status, plus `uci openvpn`; the only other exec grant is `/sbin/logread` (`root/usr/share/rpcd/acl.d/luci-app-openvpn-plus.json:8-13`, `:19`).
- The read-only `-status` ACL group must exec only the five whitelisted subcommands `getmac`, `ovpnver`, `getnetstat *`, `readstatus *`, `statfile *` (`root/usr/share/rpcd/acl.d/luci-app-openvpn-plus-status.json:13-17`).
- Every libexec call must be an argv array over ubus `file.exec`; a nonzero exit code must surface to the UI as the string `ERROR: CODE_<n>` (`root/www/luci-static/resources/view/vpn/openvpn.js:407-423`).
- The package must not ship an init script or `/etc/config/openvpn`; instance lifecycle goes through the `openvpn-openssl` package's `/etc/init.d/openvpn`, and the UCI config is created at runtime by the views (`Makefile:45-72` has no init.d/config entry; `root/etc/hotplug.d/iface/35-luci-app-openvpn-plus-bootup:70-74` drives init.d directly).
- Long-running libexec work must run behind a `*_async` + `*_worker` pair spawned with `start-stop-daemon -S -b -m -p <pidfile> -x "$0"` so rpcd `file.exec` returns immediately (`root/usr/libexec/luci-app-openvpn-plus:2554`, `:2628`, `:2681`, `:2723`).
- `readstatus` must read only `/proc/uptime`, `/var/run/openvpn.*.status`, `/tmp/run/openvpn.*.status`, `/etc/openvpn/luci/*.conf` (`root/usr/libexec/luci-app-openvpn-plus:238-251`).
- The whole UI must hang off the single menu entry `admin/vpn/openvpn`, gated by the `luci-app-openvpn-plus` ACL (`root/usr/share/luci/menu.d/luci-app-openvpn-plus.json:2-6`).

## Package anatomy

`DEPENDS:=+luci-base +luci-lib-uqr +openvpn-openssl +openssl-util +firewall4 +uclient-fetch`, `PKGARCH:=all` (`Makefile:25-26`). All 14 installed files:

| Installed file | Layer | Role (anchor) |
| --- | --- | --- |
| `etc/hotplug.d/iface/35-luci-app-openvpn-plus-bootup` | kernel hotplug | boot self-heal on `ifup` (`Makefile:45`) |
| `etc/hotplug.d/openvpn/35-luci-app-openvpn-plus-lifecycle` | OpenVPN daemon hotplug | devname/server-CN capture, DDNS worker (`Makefile:48`) |
| `etc/openvpn/luci/server.default.conf` | conf template | server defaults incl. `status /tmp/run/openvpn.instance.status 5` (`Makefile:51`, `root/etc/openvpn/luci/server.default.conf:43`) |
| `etc/openvpn/luci/client.default.conf` | conf template | client defaults (`Makefile:52`) |
| `etc/openvpn/luci/default.nft` | fw4 template | per-instance flood-guard chain + ban sets (`Makefile:53`, `root/etc/openvpn/luci/default.nft:26-35`) |
| `usr/libexec/luci-app-openvpn-plus` | backend CLI | single POSIX-sh `case` dispatch, ~40 actions (`Makefile:56`, `root/usr/libexec/luci-app-openvpn-plus:2779-2821`) |
| `usr/share/luci/menu.d/luci-app-openvpn-plus.json` | LuCI menu | one entry (`Makefile:59`) |
| `usr/share/rpcd/acl.d/luci-app-openvpn-plus.json` | rpcd ACL | config-role grants (`Makefile:62`) |
| `usr/share/rpcd/acl.d/luci-app-openvpn-plus-status.json` | rpcd ACL | read-only status grants (`Makefile:63`) |
| `www/.../view/vpn/openvpn.js` | LuCI view | main view + RPC transport + instance/QR/profile logic (`Makefile:66`) |
| `www/.../view/vpn/openvpn-status.js` | LuCI view module | status engine: polling, netstat, table (`Makefile:67`) |
| `www/.../view/vpn/openvpn-keygen.js` | LuCI view module | staged keygen UI (`Makefile:68`) |
| `www/.../view/vpn/openvpn-wizard.js` | LuCI view module | wizard UI, returns params via callbacks (`Makefile:69`) |
| `www/.../view/status/include/35_openvpn.js` | LuCI status include | Overview-page card; reuses the status engine (`Makefile:72`) |

External dependencies relied on at runtime: rpcd (ubus `file`/`service`), `openvpn-openssl` init.d, fw4/nft, uhttpd (serves `/www`, including the export symlink root), `luci-lib-uqr` (QR), `openssl-util`, `uclient-fetch`.

## Layer map

```
 Browser (LuCI views, 5 JS files)
   |  L.rpc / L.uci / L.Poll            ACL-checked by rpcd
   v
 rpcd (ubus: file.exec | service.list | system.info | network.status | uci openvpn)
   |  file.exec "/usr/libexec/luci-app-openvpn-plus <action> [args]"
   v
 libexec CLI (POSIX sh, single dispatch :2779-2821)
   |  sync: readstatus/readfile/writefile/statfile/getnetstat/keymeta/...
   |  async: ovpnservice / firewallservice / initkeys / keygen (+_worker via start-stop-daemon)
   v
 system: /etc/init.d/openvpn (stop|restart|reload per instance :562-644)
         /etc/init.d/firewall (start|stop|restart|reload :659-663)
         /tmp/run/openvpn.*.status (written by openvpn, read via readstatus)
         sysfs /sys/class/net/<dev>/statistics (read by getnetstat :144-161)
         openssl / openvpn --genkey (keymeta :2005, initkeys :2109, keygen :2259)

 out-of-band: hotplug scripts call /etc/init.d/openvpn and libexec ddnsservice
              directly, without rpcd (bootup:70-74, lifecycle:60)
```

## Process model — no init.d of its own

- User-initiated restarts: the view writes a `restart` timestamp option into UCI and queues `ovpnservice`; the patched `L.ui.changes.apply` fires the queued workers just before LuCI applies (`openvpn.js:1880-1882`, `:1930-1941`).
- Instance control is always the distro init.d driven by libexec engines `ovpnstart`/`ovpnrestart`/`ovpnstop` with sequential stop→restart→reload sequences (`root/usr/libexec/luci-app-openvpn-plus:562-644`).
- App-spawned background jobs are short-lived libexec workers identified by pid files in `/var/run` (`ovpn-service` :2538, `firewall-service` :2618, `initkeys` :2675, `keygen-<instance>` :2720, DDNS via the lifecycle hook :23/:60); boot healing is hotplug-triggered with its own mutex lock (`root/etc/hotplug.d/iface/35-luci-app-openvpn-plus-bootup:22-31`).
- Boot-time self-heal therefore exists because nothing watches OpenVPN at boot otherwise — see [data-flow.md](data-flow.md) F6.

## Transport facts

- `file.exec` declared once (`object:'file', method:'exec', params:['command','params']`, `openvpn.js:407-411`); wrapper normalizes argv and returns trimmed stdout, or `ERROR: CODE_<n>` on nonzero exit (`openvpn.js:416-433`).
- `service.list` with `expect:{openvpn:{}}` gives running instances; declared at `openvpn.js:438-443`, wrapped at `:448-455`.
- Input hardening before any shell use: `internal_checkpath` blocks traversal/metacharacters (`root/usr/libexec/luci-app-openvpn-plus:179-215`), names/args pass `internal_checkname` (e.g. `:773`, `:2265-2272`), sleeps pass `internal_validatesleep` (:489).
- Status data sources are strictly: ubus `service.list`, whitelisted status files, and sysfs counters — never the OpenVPN management interface.
