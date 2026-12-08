# Domain: Dynamic DNS (DDNS)

Status: CURRENT

## Purpose

Keeping a stable name for the server endpoint: the backend `ddnsservice` daemon, the universal provider update engine (`wgetddns`), the lifecycle hotplug that spawns/stops the daemon, the conf `setenv DDNS`/`DDNS_URL` markers, and the UI reachability/update helpers shared by dashboard and wizard.

_Citation shorthand: **libexec** = `root/usr/libexec/luci-app-openvpn-plus` · **lifecycle** = `root/etc/hotplug.d/openvpn/35-luci-app-openvpn-plus-lifecycle` · **js** = `root/www/luci-static/resources/view/vpn/openvpn.js` · **wiz** = `root/www/luci-static/resources/view/vpn/openvpn-wizard.js` · **status** = `root/www/luci-static/resources/view/vpn/openvpn-status.js`._

## Invariants

- `ddnsservice` MUST NOT update more often than the 3600 s cooldown unless the update URL changed, and MUST persist uptime+URL to its status file — libexec:1810-1839
- DDNS/wget URLs containing `..` MUST be rejected before use — libexec:1601-1607, libexec:1768-1774
- The daemon MUST be spawned only by the lifecycle hotplug for server-role instances whose conf declares `setenv DDNS` + `DDNS_URL`, and killed on `down`/`route-pre-down` — lifecycle:47-60, lifecycle:95-102, libexec:1743
- Update decisions MUST compare the live public IP against the DNS answer (dual-stack `internal_nslookup`), updating only on change — libexec:1121-1180, libexec:1795-1826
- Public-IP discovery MUST try the Google anycast TXT reflection, then OpenDNS, validating the result with `checkip` — libexec:1543-1586
- UI display of the DDNS name MUST come from the conf markers parsed by the status engine (`parseDdnsFromConfig`), not from the daemon's status file — status:727, `ddns` field status:106-134; the state file is daemon-internal (libexec:1755)

## Behavior

### Conf markers & hotplug wiring
- Generated server confs embed `setenv DDNS "<domain>"` and `setenv DDNS_URL "<url>"` at creation time (js:1424-1440, values from wizard params). On tunnel `up` the lifecycle hook greps them from `/etc/openvpn/luci/<inst>.conf` (lifecycle:54-56), kills a stale worker (lifecycle:47-51), then daemonizes `ddnsservice <domain> <url> <instance>` via `start-stop-daemon` with pidfile `/var/run/openvpn-ddns-<inst>.pid` (lifecycle:60). `down`/`route-pre-down` stop it and remove the pidfile (lifecycle:95-102). Missing domain/url ⇒ nothing is spawned (lifecycle:58-62).

### Daemon loop (`ddnsservice` libexec:1743)
Every 60 s: resolve the current public IP (`publicip`), resolve the DNS answer for the domain (v4+v6 via `internal_nslookup`, libexec:1121-1180); if changed and the cooldown (≥ 3600 s, uptime-based) passed — or the URL changed — push an update through the provider engine; persist two-line state to `/var/run/openvpn-ddns-<inst>.status` (line 1 = `/proc/uptime` at update, line 2 = URL, libexec:1838-1839); stale status files are deleted (libexec:1843-1849). Errors are `logger -t openvpn-luci` logged (libexec:1770-1825).

### Universal provider engine (`wgetddns` libexec:1588)
Three `uclient-fetch` attempts (`-T 10`, browser user-agent, libexec:1588-1680); responses are classified in one case block (good/nochg/badauth/nohost/abuse/…) into a human status line (libexec:1685-1740). Providers are URL-template driven: the wizard builds the URL in `buildDdnsUpdateUrl` (wiz:302-352) for `duckdns, ipv64, dynv6, dynu, noip, freemyip, custom` (dropdown with data-attributes, wiz:1958-1978); the dynu password is auto-SHA256'd via `networkCallbacks.sha256sum` → `openssldgst` (js:555).

### UI helpers (dashboard + wizard)
- `getDdnsOrPublicIp` (js:765): prefer the instance's `setenv DDNS` name, validate reachability with `checkddns` (js:797), else fall back to `publicip` (js:748, cached 60 s in `netCache` js:653).
- `checkDdns` (js:828) · `cleanIpOrDomain` (js:812 → `cleanipdns`) · `updateDdnsProvider` (js:896 → `wgetddns`, success iff the response contains "success").
- The wizard's step-3 gates consume the same helpers — see `domains/wizard.md`.

## Key data structures

- DDNS state file `/var/run/openvpn-ddns-<inst>.status`: line 1 = uptime at last update, line 2 = update URL — libexec:1838-1839
- `WIZARD_PARAMS_TEMPLATE` fields `connectionType` (ip|ddns), `ddnsProvider`, `ddnsUrl`, `ddnsOrPublicIp`, `isStaticIp` — wiz:273-296
- Conf markers: `setenv DDNS`, `setenv DDNS_URL` (written js:1424-1440; parsed by the hotplug lifecycle:54-56 and by the status engine status:727)

## Edge cases & known quirks

- `checkddns` reachability = resolve + ping (1-2 attempts): a host that blocks ICMP reads as unreachable even though DDNS updates work — libexec:1510-1541.
- The cooldown compares against the persisted uptime, so the reboot behavior (fire immediately vs wait a full hour) depends on that comparison. **TODO: verify** intent — libexec:1813, :1843-1849
- The daemon itself is role-agnostic — the server-role restriction is enforced only by the hotplug spawn path (lifecycle:28, lifecycle:47-60).

## Cross-references

- `contracts/backend-cli.md` — `checkddns`/`publicip`/`wgetddns`/`ddnsservice` rows
- `domains/wizard.md` — step-3 gates, provider dropdown, live provider login test
- `domains/status-monitoring.md` — `ddns` field and host resolution in the export path
- `domains/key-management.md` — DDNS name resolution inside the export host picker (js:3272-3291)
- `architecture/data-flow.md` F6B — hotplug spawn path with failure modes
