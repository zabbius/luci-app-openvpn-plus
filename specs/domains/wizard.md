# Domain: Setup Wizard

Status: CURRENT

## Purpose

The three-scenario "OpenVPN Setup Wizard" modal (`openvpn-wizard.js`): scenario selection, staged input validation, network reachability gates, `.ovpn`/`.crt` import detection, and hand-off of validated params to the instance-creation/import callbacks. The wizard owns no backend calls and writes nothing itself.

_Citation shorthand: **wiz** = `root/www/luci-static/resources/view/vpn/openvpn-wizard.js` · **js** = `root/www/luci-static/resources/view/vpn/openvpn.js` · **status** = `root/www/luci-static/resources/view/vpn/openvpn-status.js`._

## Invariants

- The wizard MUST NOT declare backend RPCs and MUST NOT write UCI or files; all effects flow through the `wizardData` callbacks (`addNewInstanceCallback`, `uciSaveApplyRestartCallback`, `importOvpnClientProfileCallback`, `networkCallbacks`) — wiz:258-268, module exports wiz:2890-2897; rule in `contracts/frontend-rpc.md`
- Creation MUST happen only in `createServerInstance`/`importClientInstance`, after per-step validators pass — wiz:1167-1255, wiz:1083-1165
- The network check MUST pass or be explicitly bypassed before Create unlocks — `lockCreateButton` wiz:2615, `unlockCreateButton` wiz:2626, `setupAddressValidator` wiz:2637-2783
- `connect_server` MUST force TCP with the `getPortsTcp` port cascade; `sitetosite_server` MUST force UDP with the MAC-seeded `calcPortFromId` port — wiz:2350-2354, wiz:2270-2308, wiz:2355-2359, status:606
- Site-to-site server MUST collect offices via "Add Office" before Next (inline input is blocked from validation) — wiz:1620-1650
- The modal always enters via `openWizardModal`, starting at step 2 when `forcedScenario` is set — wiz:2804, wiz:2822

## Behavior

### Stage machine
1. **Step 1** — display name + scenario radios: `connect_server` ("For Phones & Laptops"), `sitetosite_server` ("Server for Main Office"), `sitetosite_client` ("Client for Branch Office"); client radio hidden with `hideClient` — `buildWizardStep1Row` wiz:1715, hide wiz:1717-1719.
2. **Step 2** — scenario panel via `updateStepVisibility` (wiz:2128) / `syncScenarioSubNodeVisibility` (wiz:2110):
   - `connect_server` (`renderOptionConnectServer` wiz:1257): strategy radios `redirect` "Secure Full Tunnel" (default) vs `standard` "Split Tunnel"; embeds the port-forwarding alert node; params `{role:server, strategy, isApMode}` (wiz:1295-1300).
   - `sitetosite_server` (`renderOptionSiteServer` wiz:1302): branch-office table fed by `renderSubnetInputs` (wiz:398) with CIDR/netmask math incl. prefix→mask conversion (wiz:455-535), duplicate name/subnet checks and local-LAN/WAN collision check via `checkNetworkStructure` (wiz:1372-1388, js:937); params `{strategy:sitetosite, clients[]}` (wiz:1664-1670).
   - `sitetosite_client` (`renderOptionSiteClient` wiz:1515): file upload classified into four detection paths (wiz:1585-1672) — see below.
3. **Step 3** (`buildWizardStep3Row` wiz:1771) — connection type (ip/ddns), public IP/domain (pre-filled from `getDdnsOrPublicIp`, wiz:2838-2846), "Public Static IP" checkbox, provider dropdown (wiz:1958-1978), internal/external ports (extern row only under double-NAT/AP, `updateDefaultWizardPorts` wiz:2036), UDP/TCP radios.
4. **Next/Create** (`handleButtonNextClick` wiz:2310): name regex `^[a-zA-Z0-9_-]*$` (wiz:2316); step-2 sub-validation; proto/port forcing (wiz:2350-2359); step-3 IP/DDNS validation; raw numeric IP without the static checkbox raises the warning box (`renderIpValidationWarning` wiz:2222) offering *Switch to DDNS* / *Keep IP Setup anyway* before `createServerInstance` is allowed (wiz:2391-2401).

### Import detection (step 2, `sitetosite_client`)
Upload of `.ovpn`/`.crt` is classified into four paths (wiz:1585-1672):
1. full client profile (`remote …` line) → full import;
2. server backup (`^server\s` / `^server-ipv6`) → `isServerBackup` import incl. conf;
3. key-only bundle (`<ca>` block or `.crt` extension) → "Key Update Active" warning, crypto-update-only import;
4. anything else → corrupt-file error.
`importClientInstance` (wiz:1083) calls `importOvpnClientProfileCallback` (js:1988) and either reports key-update success + restart or builds full `wizardParams` → `addNewInstanceCallback`.

### Address validation gates
- "Check Address Status" (`setupAddressValidator` wiz:2637 → `triggerWizardNetworkCheck` wiz:2208) runs the port-forwarding probe (`runPortForwardingSubCheck` wiz:597 via `networkCallbacks.checkPort`), `checkDdns` (wiz:2748) and — in DDNS mode — a **live provider login test** through `updateDdnsProvider` (wiz:2729-2741) with masked token display.
- Success unlocks Create; failure shows an error box with a *Skip Check & Unlock Create Button* bypass (wiz:2760-2774). CN inputs are validated by `getValidCommonName` (wiz:369).

### Server creation hand-off
`createServerInstance` (wiz:1167) sanitizes inputs, builds the provider update URL (`buildDdnsUpdateUrl` wiz:302-352; dynu password auto-SHA256 via `networkCallbacks.sha256sum`), assembles `wizardParams` and calls `addNewInstanceCallback('server', …)` (wiz:1241) → the instance-management apply path.

## Key data structures

- `WIZARD_DATA_TEMPLATE` — callbacks + `instanceNumber`/`forcedScenario`/`forcedScenarioTitle` — wiz:258-268
- `WIZARD_PARAMS_TEMPLATE` — the validated result (`role`, `port`, `portExtern`, `proto`, `displayName`, `strategy`, `remoteServer`, `remoteServerLan`, `clients[]`, `isApMode`, `connectionType`, `isStaticIp`, `ddnsProvider`, `ddnsUrl`, `importedRawOvpn`, `isServerBackup`) — wiz:273-296
- `ALERT_DATA_TEMPLATE` — probe state (`doubleNat`, `publicIp`, `wanRouterIp`, `isPortOpen`, `sRouteValid`, lock flags, status texts/icons) — wiz:571-591

## Edge cases & known quirks

- `MESSAGE_TYPE.ERROR` maps to the green `--success-color-high`, so wizard error messages render green (comment/behavior mismatch). **TODO: verify** — wiz:1044-1046
- IPv4 gate hole: the JS `checkIp` validates octets 2-4 with `parseInt(segments, 10)` on the *array*, so only the first octet is numeric-checked and e.g. `1.999.1.1` passes; the wizard consumes it as `networkCallbacks.checkIp` for office-subnet validation (wiz:462, js:1085). **TODO: verify** — js:578-612
- TCP port cascade: first instance 444 external/443 internal, subsequent 445-449 while `< 450`, else the MAC-seeded fallback (`getPortsTcp` wiz:2270-2308).
- The public-IP field is pre-filled at open from the DDNS-or-public lookup (wiz:2838-2840), so it may show a resolved DDNS name rather than a raw IP.

## Cross-references

- `domains/instance-management.md` — `addNewInstance`/`createInstance` apply path
- `domains/key-management.md` — `keymeta` verification behind the import; automated keygen modal
- `domains/ddns.md` — provider URL templates, DDNS reachability helpers
- `domains/firewall-security.md` — port/static-route probes behind the alert box
- `architecture/data-flow.md` F2 — end-to-end apply path
