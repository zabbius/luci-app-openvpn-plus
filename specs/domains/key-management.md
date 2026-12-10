# Domain: Key Management & Profile Export

Status: CURRENT

## Purpose

The PKI/TLS key lifecycle: factory `initkeys` bootstrap, staged `keygen`, `keymeta` classification, key editor, upload validation, client-profile import, and the client `.ovpn` export bundle with QR/mobile/s2s/backup variants.

_Citation shorthand: **keygen** = `root/www/luci-static/resources/view/vpn/openvpn-keygen.js` · **js** = `root/www/luci-static/resources/view/vpn/openvpn.js` · **libexec** = `root/usr/libexec/luci-app-openvpn-plus`._

## Invariants

- `initkeys` MUST be a singleton (lock `/var/run/openvpn.keygen.lock` + pidfile test-kill) and MUST leave a complete default key set even when openssl/openvpn fail — dummy files stand in so OpenVPN still parses — libexec:2113, libexec:2140-2141, libexec:2673-2681, dummies libexec:2240-2249
- keygen step N+1 MUST wait for `LOG: WORKFLOW_SUCCESSFUL` of step N in `/tmp/openvpn.keygen.log`; polling aborts on `ERROR:` and hard-stops after 3000 polls — keygen:626-768, markers libexec:2326-2512
- keygen polling MUST be single-flight: a tick is skipped while the previous log→tmp read chain is still in flight (rpcd latency exceeds the 200 ms tick) — keygen:622-623, keygen:629-635
- Each log snapshot MUST be consumed exactly once (`lastSeenLog` freshness filter), so the stale `WORKFLOW_SUCCESSFUL` marker between stage dispatch and backend log truncation is never re-processed — keygen:638, keygen:663
- A staged asset MUST match its stage's PEM shape (`assetLooksValid`) before the chain may advance; an empty, torn or wrong-type tmp file keeps the poller waiting instead — keygen:595-606, keygen:648-657
- `keygenclean` MUST be awaited BEFORE the terminal `finalCallback` fires, so a chained generator (client tls-crypt-v2) starts only after the shared tmp/log pool is wiped; each terminal branch fires at most once (`terminalFired`) — keygen:725-728, keygen:739-742, keygen:751-752, keygen:512
- Generated key material MUST be 0600 and `/etc/openvpn/keys` 0700 — libexec:2249-2251, libexec:2144-2147
- Uploaded keys MUST be validated in a tmp path via `keymeta` first; a type mismatch requires an explicit confirm modal before the real path is written — js:3776-3829
- Client imports lacking CA+cert+key MUST abort; missing tls-crypt-v2 requires `window.confirm`, decline cancels the import — js:2090-2093, js:2094-2100, backup path js:2175-2178
- Secrets MUST be stripped before export: CA private keys are regex-removed from client profiles and keygen bundles — js:1605-1608, keygen:1326-1329
- Export artifacts MUST be RAM-only, token-randomized and revoked when the modal closes — js:2477-2496, libexec:810-867
- Editor Save MUST re-validate via `keymeta`; invalid content keeps Save blocked; the restart fires only when something was saved — keygen:420-440, keygen:456-462

## Behavior

### Factory bootstrap (`initkeys`)
Fired unawaited on dashboard load (js:5951). The worker (pidfile `/var/run/openvpn.initkeys.pid`, libexec:2673) generates the eight `*_default.*` files only when missing (waterfall libexec:2118-2222): CA (key+cert **concatenated** into `ca_default.crt`, libexec:2179-2185), EC server/client keys + CSRs signed with server/client ext files (libexec:2166-2224), `dhparam -dsaparam 2048`, tls-crypt-v2 server key and derived client key (libexec:2225-2240). Hostname is sanitized for subjects (libexec:2160-2162). Failure → dummy placeholders (libexec:2237-2248); the dashboard polls `keysReady` every 2 s behind the lock-screen overlay (js:5851-5873, js:5730).
**TODO: verify** — the CA file intentionally bundles key+cert and is reused as `-CA` **and** `-CAkey` for signing; `keymeta` reports it as "SECRET-KEY-CA BUNDLED" (libexec:2026-2033). Intended UX unconfirmed — libexec:2179-2185, libexec:2194-2224

### Staged keygen (`keygen`)
Eight types `ca|server-key|server-cert|client-key|client-cert|dh|server-tls2|client-tls2` (libexec:2302). Each stage runs as a background subshell writing `/tmp/openvpn.keygen.<asset>.tmp` plus a `[CMD]` trail in `/tmp/openvpn.keygen.log` (libexec:2280-2296). `executeAsynchronousKeyGen` (keygen:502) chains `pki` (ca → server-key → server-cert), `client_pki` (client-key → client-cert signed by the instance CA file `ca_<id>.crt`, libexec:2426-2427) or single modes; custom CLI options are split on `;` into per-stage openssl flags (keygen:520-531). The frontend poller is a race-guarded state machine (single-flight ticks, one-shot log snapshots, PEM-validated stage assets, awaited `keygenclean` before the terminal callback — keygen:595-768, invariants above).
Security note (researched): the `$custom` string is expanded **unquoted** into openssl/dhparam command lines (libexec:2322, libexec:2358-2360, libexec:2441-2447); `internal_checkname` bounds it (no spaces/metacharacters possible) — libexec:111-130.

### Save & modals
- `saveKeysToDisk` (keygen:785-823): `pki` → `ca_<id>.crt`/`server_<id>.key`/`server_<id>.crt`; `dh` → `dh_<id>.pem`; tls2 → `<server|client>_<id>.tls2.key`.
- Automated post-creation modal (`openAutomatedPostKeyGenModal` keygen:824-996) opens for every new server (js:4621-4624): *Yes* → `createInstance` then chained `pki`+`server_tls2` generation and save (keygen:916-964); *No* → clone default keys (keygen:903-908); *Backup* → `importBackupInstance` (keygen:893-897); *Close* → `uciSaveApplyRestart` (keygen:966-970). Only server-backup imports skip this modal (js:4592-4617).
- Manual generator (`openKeyGenModal` keygen:1380-1428): mode/strength/validity/CN selects; Save is two-click confirmed for destructive modes ("…will instantly break all active VPN tunnels", keygen:1290-1318); export bundle strips the CA key (keygen:1326-1329); close warns about unsaved keys (keygen:1364-1371).

### Editor & upload validation
- Key editor (`openKeyEditorModal` keygen:279-500) shows/edits `/etc/openvpn/keys/<file>`; Save → `secureWriteFile` + `keymeta` re-validation; Download via browser Blob.
- Upload (`renderKeyButtons` js:3744): file → tmp → `keymeta` → type-mismatch confirm → write real path → `uciSaveApplyRestart` (js:3776-3829).
- **TODO: verify** — the `TLSv-Server-Key`/`TLSv2-Client-Key` markers used for upload validation carry inline `// ToDo check LIBEXEC.keymeta` comments; the exact backend strings are unconfirmed — js:3808-3811

### Client import
`importOvpnClientProfile` (js:1988): profile split into XML/PEM blocks (js:2003-2045), each block verified by `keymeta` through a temp file in the keys dir (js:2053-2061), sorted by crypto type, then ca/cert/key written in parallel (js:2109-2115). Server-backup import (`importOvpnBackupProfile` js:2147) additionally writes `<id>.conf` (js:2232-2239).

### Export bundle / QR
`downloadClientOvpnProfile` (js:3211): reads the five server assets in parallel (`SERVER_FILES_TEMPLATE`: conf, ca, cert, key, tlsCrypt — js:2497-2503, reads js:3238-3245), aborts with an error notification if conf/keys are missing (js:3250-3253), resolves the host (DDNS/`PUBLIC_*`/live lookup, js:3272-3291), then routes to mobile export (`openMobileExportModal` js:2508 — fresh `client_pki`+`client_tls2` for a user-entered CN), site-to-site modal (`openSiteToSiteExportModal` js:2821 — offices rewrite `route`/`setenv CLIENT_*` blocks via `siteToSiteExportUpdateClients` js:2650) or direct backup (includes `<dh>`; `compileOvpnProfileText` js:1548-1644). The compiled `.ovpn` is written to `/etc/openvpn/luci/<id>.ovpn` (js:3283), served by `symlink create` (js:2398) as URL + QR (`renderClientOvpnProfileQr` js:2260), revoked on close (`symlink delete` js:2477).
**TODO: verify** — the export modal re-writes the `.ovpn` and re-fires `symlink create` on every keystroke of the host field; whether the backend deduplicates link_ids is unverified — js:2390-2410

## Key data structures

- `KEYTYPE` generation modes + strength/validity tokens (`rsa2048_ec`, `ec`, `100`, …) — keygen:155-177
- `CRYPTO_TYPE` classification enum (`CA_TRUE`, `STANDARD_CERTIFICATE`, `PUBLIC_KEY`, `PRIVATE-KEY`, `TLS2_SERVER_KEY`, `TLS2_CLIENT_KEY`, `DH_PARAMETERS`, `INVALID_KEY`) — keygen:199-208
- Keygen modal state `{mode, isGenerated, hasSaved, pkiData, singleData}` — keygen:1385-1391
- On-disk naming: `/etc/openvpn/keys/{ca,server,client}_<id>.*`, `dh_<id>.pem`, defaults `*_default.*` — libexec:2115-2123; layout in `contracts/filesystem.md`

## Edge cases & known quirks

- `keymeta` reports OpenVPN static key V1 as "TLS-CRYPT V1 Unsupported" and classifies tls-crypt-v2 server/client keys via base64 integrity tests — libexec:2005-2100.
- The initkeys dummy fallback means a broken openssl environment still "succeeds" with non-functional keys; the lock screen clears anyway — libexec:2237-2248.

## Cross-references

- `contracts/backend-cli.md` — `keygen`/`initkeys`/`keymeta`/`symlink` dispatch rows
- `contracts/filesystem.md` — keys dir layout, staging files, download webroot
- `domains/instance-management.md` — keygen-modal branch inside creation
- `domains/wizard.md` — import detection feeding this domain
- `domains/firewall-security.md` — export exposure risk and sandbox model
- `architecture/data-flow.md` F3/F4 — staged keygen and export flows
