# Architecture — Data Flow

Status: CURRENT

## Purpose

The six canonical flows, each as an actor sequence with its failure paths. Layers and process model: [overview.md](overview.md).

## Invariants

- UI-triggered service/firewall effects must fire only from the patched `L.ui.changes.apply`, never during save (`root/www/luci-static/resources/view/vpn/openvpn.js:1872-1887`).
- `ucisortovpn` must run deferred (~3 s) after the `ovpnservice` request, not concurrently (`openvpn.js:1839-1844`).
- Keygen step N+1 must wait for `LOG: WORKFLOW_SUCCESSFUL` of step N in `/tmp/openvpn.keygen.log` (`root/www/luci-static/resources/view/vpn/openvpn-keygen.js:592-634`; markers at `root/usr/libexec/luci-app-openvpn-plus:2326-2512`).
- `initkeys` must leave a full default key set on disk even if openssl fails — dummy files stand in so OpenVPN still parses (`root/usr/libexec/luci-app-openvpn-plus:2240-2249`).
- Export URLs must be token-scoped, RAM-backed, and revoked when the modal closes (`openvpn.js:2398-2409`, `:2477`; `root/usr/libexec/luci-app-openvpn-plus:810-831`, `:852-867`).
- A failed status poll must never overwrite cached `appData` with empty data (`root/www/luci-static/resources/view/vpn/openvpn-status.js:1779-1782`, `:1790-1792`).
- Boot healing must touch only `enabled=1` instances whose process is absent (`root/etc/hotplug.d/iface/35-luci-app-openvpn-plus-bootup:61-74`).

## F1 — Instance creation

Actors: `openvpn.js` → UCI (rpcd) → libexec → init.d/openvpn.

1. `addNewInstance` computes the next id/dev (`openvpn.js:4586-4588`); servers divert to the keygen modal (F3), everything else falls through to `createInstance` (`openvpn.js:4607-4626`).
2. `createInstance` → `syncInstanceFiles` materializes `<id>.conf` plus per-role key files in parallel (`openvpn.js:1668-1690`); a missing `.conf` is compiled from the loaded `server.default.conf`/`client.default.conf` template (`openvpn.js:1701-1714`).
3. UCI section added and populated (`enabled`, `role`, `config`, `displayname`), first-instance/auto-enable logic applied (`openvpn.js:4535-4559`).
4. `setenv sitetosite`/`floodguard` parsed and the fw4 rule synced (`openvpn.js:4567-4575`); `ucisort` flag set, `L.uci.save()` (`openvpn.js:4578-4580`).
5. `uciSaveApplyRestart` writes the `restart` timestamp, queues `ovpnservice restart|stop` (disabled ⇒ stop), saves, opens the LuCI apply dialog (`openvpn.js:1928-1949`).
6. The patched apply fires `reloadFirewall` + `ovpnServiceStartStop` (`openvpn.js:1880-1882`) → `ovpnservice_async` spawns the worker (`root/usr/libexec/luci-app-openvpn-plus:2554`) → worker runs the init.d sequence (`:2564-2608`); `ucisortovpn` follows ~3 s later (`openvpn.js:1841-1844`).

Failure paths: RPC/exit failure returns `ERROR: CODE_<n>` to the caller (`openvpn.js:421-423`); stale worker killed before respawn (`root/usr/libexec/luci-app-openvpn-plus:2550-2554`).

## F2 — Wizard apply path

Actors: `openvpn-wizard.js` → callbacks in `openvpn.js` → F1 / keygen / import.

1. `openvpn.js` builds `wizardData` from `WIZARD_DATA_TEMPLATE`, injecting `addNewInstanceCallback`, `uciSaveApplyRestartCallback`, `importOvpnClientProfileCallback`, then opens the modal (`openvpn.js:3576-3585`; also `:4452-4462`, `:4514-4524`, `:4669-4679`).
2. Server scenario: Create → `createServerInstance` validates DDNS/IP/port (`openvpn-wizard.js:1167-1245`) → `addNewInstanceCallback` (`:1241`) → F1; server ⇒ keygen modal opens automatically (`openvpn.js:4621-4624`).
3. Client import scenario: `importClientInstance` runs `importOvpnClientProfileCallback` (`openvpn-wizard.js:1109`) → the profile is split into XML/PEM blocks (`openvpn.js:2003-2045`), each block verified by `keymeta` via a temp file in the keys dir (`openvpn.js:2053-2061`), sorted by crypto type, then ca/cert/key files written in parallel (`openvpn.js:2109-2115`); server-backup import additionally writes `<id>.conf` (`openvpn.js:2232-2239`).
4. Finish → `uciSaveApplyRestartCallback` (`openvpn-wizard.js:1119-1121`) → F1 steps 5-6.

Failure paths: `keymeta` invalid ⇒ `key_check_failed` thrown (`openvpn.js:2058`); missing ca/cert/key ⇒ `invalid_file_parts_missing` (`openvpn.js:2093`, `:2214`); missing tls-crypt-v2 ⇒ `window.confirm` gate, decline cancels (`openvpn.js:2098-2099`).

## F3 — Staged keygen

Actors: `openvpn-keygen.js` → libexec `keygen_async`/`keygen` → openssl/openvpn (background subshells); `initkeys` runs independently on view load.

1. On view load `initkeys` is fired async (`openvpn.js:5951` → `root/usr/libexec/luci-app-openvpn-plus:2681`): it regenerates the `*_default.*` set only when files are missing (`:2118-2131`, waterfall `:2177-2222`, lock `:2113`); the UI gates on `keysReady` with a 2 s poll (`openvpn.js:1100-1130`, `:5868`).
2. Server instance creation opens the automated keygen modal with file/UCI callbacks (`openvpn.js:4610-4621`).
3. Step 1 (CA): `keygen.js` calls `[keygen, backendType, instance, bits, days, cn, custom]` (`openvpn-keygen.js:573`) → dispatch `keygen_async` (`root/usr/libexec/luci-app-openvpn-plus:2818`) → worker spawn `:2723` → `keygen()` case on type `:2302`; each type runs a backgrounded subshell appending progress/errors to `/tmp/openvpn.keygen.log` (`:2280`, CA success marker `:2326`).
4. `keygen.js` polls the log via `readfile` with a single-flight, snapshot-consuming poller (`openvpn-keygen.js:626-663`) and chains step 2 (`:676`) and step 3 (`:686`) against staged RAM files `/tmp/openvpn.keygen.*.tmp` (`root/usr/libexec/luci-app-openvpn-plus:2281-2289`); every staged asset is PEM-validated before the chain advances (`:648-657`).
5. `keymeta` classifies any key file before use — CA/cert/private/DH/static-V1(unsupported)/tls-crypt-v2 (`root/usr/libexec/luci-app-openvpn-plus:2005-2101`).
6. `keygenclean` removes the staging area (`root/usr/libexec/luci-app-openvpn-plus:2102-2108`; awaited from `openvpn-keygen.js:512` on every terminal branch BEFORE the chained/terminal callback `:725-742`).

Failure paths: staging nodes missing for signing ⇒ `ERROR: Required multi-stage RAM staging nodes are missing or empty!` in the log (`root/usr/libexec/luci-app-openvpn-plus:2364`), UI aborts and cleans; any error tail is displayed from the log read (`openvpn-keygen.js:638-640`, abort at `:747-754`); `initkeys` openssl failure ⇒ dummy keys (`root/usr/libexec/luci-app-openvpn-plus:2240-2249`).

## F4 — Profile export / QR

Actors: `openvpn.js` export modal → libexec `symlink` → uhttpd; `luci-lib-uqr` renders.

1. The client `.ovpn` export is written to `/etc/openvpn/luci/<id>.ovpn` (`openvpn.js:3283`), download name derived from the display id (`openvpn.js:2461`).
2. Export: `[symlink, id, 'create', link_id]` (`openvpn.js:2398`) → backend requires the profile file (`root/usr/libexec/luci-app-openvpn-plus:797-798`), mints a 9-byte urandom token (`:802-808`), copies it chmod 644 into a RAM session dir `/tmp/luci-ovpn-plus/` (`:810-816`), guards `/www/ovpn-downloads` (chmod 700 + `index.html` redirect against listing, `:818-825`), symlinks the session (`:827-831`) and prints `http://<lanip>/ovpn-downloads/ovpn-tmp-<token>-<inst>/<name>.ovpn` (`:834-845`).
3. The view strips `SUCCESS: ` into `downloadUrl` (`openvpn.js:2402-2406`) and renders it as SVG QR via `uqr.renderSVG` (`openvpn.js:2263-2271`); modal shows URL + QR + download button (`openvpn.js:2300-2340`, invoked `:3314`).
4. On modal close the link is revoked: `[symlink, id, 'delete', link_id]` (`openvpn.js:2477`) → symlinks and RAM dirs removed (`root/usr/libexec/luci-app-openvpn-plus:852-867`).
5. Alternates: direct Blob download of the conf text (`openvpn-keygen.js:458-465`) and CA bundle `keys_<name>.crt` (`openvpn-keygen.js:1348-1351`).

Failure paths: profile missing ⇒ `ERROR: Profile file missing.` (`root/usr/libexec/luci-app-openvpn-plus:798`); token generation failure ⇒ error return (`:805-808`); uqr not loaded ⇒ textual fallback notice (`openvpn.js:2287-2291`); URL dies with the modal window (`openvpn.js:2330-2339`).

## F5 — Status refresh / polling

Actors: `L.Poll` → `openvpn-status.js` → ubus (`service.list`) + libexec (`readstatus`, `getnetstat`).

1. The main view registers a 5 s `L.Poll` poller that runs `refreshLiveDashboard` + log/firewall refresh (`openvpn.js:5888-5901`, `:5929`); the Overview include loads the same engine once and renders the badge (`root/www/luci-static/resources/view/status/include/35_openvpn.js:74-81`, `:156-166`).
2. `refreshLiveDashboard` fetches `service.list` (running instances), `L.uci.changes()`, and `/proc/uptime` in parallel (`openvpn-status.js:1766-1770`; uptime via `readstatus`, `:217-226`, `:340-350`).
3. `readInstanceStatus` fans out one promise per UCI section (`openvpn-status.js:1411-1423`), merging ubus instance data with each instance's status file that OpenVPN itself writes (`status /tmp/run/openvpn.instance.status 5`, `root/etc/openvpn/luci/server.default.conf:43-44`).
4. `refreshNetStat` fires parallel `getnetstat <dev>` calls for running instances (`openvpn-status.js:374`); the backend reads sysfs counters into `rxb|txb|rxp|txp|up|iface` (`root/usr/libexec/luci-app-openvpn-plus:144-161`); rows are parsed into the table (`openvpn-status.js:386-393`).
5. Table + state badge updated from the merged data (`openvpn-status.js:1800-1811`).

Failure paths: ubus blocked (session timeout / tab sleep) ⇒ abort before corrupting `appData` (`openvpn-status.js:1779-1782`); instances vanish while UCI still lists them ⇒ abort (`:1790-1792`); `getnetstat` errors/empties are skipped per row (`:386-388`); RPC 403/code-6 flips the badge to pending (`:1823-1829`); loop errors are logged and the poller continues (`:1814-1816`).

## F6 — Boot-time self-heal (hotplug, no rpcd)

Actors: kernel/netifd hotplug → `bootup` script → `/etc/init.d/openvpn`; OpenVPN daemon hotplug → `lifecycle` script → UCI + libexec `ddnsservice`.

A. `etc/hotplug.d/iface/35-luci-app-openvpn-plus-bootup` — runs on any `ifup` except loopback (`root/etc/hotplug.d/iface/35-luci-app-openvpn-plus-bootup:13-20`):
1. PID-file mutex prevents racing triggers (`:22-31`, pid write `:34`, trap `:37`).
2. Waits 10 s for firewall/routes (`:42`), enumerates UCI `openvpn` sections (`:44`, none ⇒ exit `:47-51`).
3. Per `enabled=1` instance: if `ps` shows no `openvpn(<inst>)` process (`:61-64`) ⇒ init.d `stop`→`restart`→`reload` sequence (`:70-74`).

B. `etc/hotplug.d/openvpn/35-luci-app-openvpn-plus-lifecycle` — runs on tunnel `up`/`down`/`route-pre-down` with the instance in `INSTANCE`/`NAME` (`root/etc/hotplug.d/openvpn/35-luci-app-openvpn-plus-lifecycle:13-25`):
1. `up`, any role: persist the tunnel `devname` into UCI when changed (`:34-38`).
2. `up`, server: kill a stale DDNS worker (`:47-51`), parse `setenv DDNS`/`DDNS_URL` from the instance conf (`:54-56`), spawn `libexec ddnsservice` in background via `start-stop-daemon` (`:60`).
3. `up`, client: extract the server CN from `logread` "Peer Connection Initiated" (`:69-73`) and persist `server_common_name` (`:79-81`).
4. `down`/`route-pre-down`: stop the DDNS worker and remove its pid file (`:95-102`).

Failure paths: concurrent boot triggers exit silently on the live lock (`:25-31`); no DDNS domain/url in conf ⇒ nothing spawned (`lifecycle:58-62`); CN not found in log ⇒ logged, no UCI write (`:87-91`).
