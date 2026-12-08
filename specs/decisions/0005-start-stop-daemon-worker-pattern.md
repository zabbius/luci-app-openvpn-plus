# ADR 0005 — start-stop-daemon worker pattern for all long-running jobs

Status: Accepted

## Context

rpcd `file.exec` is synchronous from the caller's viewpoint: the browser-side promise awaits the exec result (`root/www/luci-static/resources/view/vpn/openvpn.js:418`), so a slow backend call hangs the UI call. The heaviest actions are inherently slow by design: the init.d engines run hard-reset sequences with `sleep 1` between stop/restart/reload (`root/usr/libexec/luci-app-openvpn-plus:566-570`, `:602-606`, `:635-637`), staged keygen runs openssl for minutes while streaming progress to a log (`:2301`), and the DDNS worker spawned by hotplug must outlive its trigger script.

## Decision

Every long job is a pair of dispatch words of the same CLI (ADR 0001): `firewallservice`/`firewallservice_worker`, `ovpnservice`/`ovpnservice_worker`, `initkeys`/`initkeys_worker`, `keygen`/`keygen_worker` (`:2812-2819`). The `*_async` wrapper does only:

1. kill any stale/ghost worker of the same kind and drop its pidfile — `start-stop-daemon -K -q -p` + `rm -f` (`:2550-2551`, `:2624-2625`);
2. respawn the worker detached: `start-stop-daemon -S -b -m -p <pidfile> -x "$0" -- <worker> <args>` (`:2554`, `:2628`, `:2681`, `:2723`) — `-m` has ssd create the pidfile, `-x "$0"` re-enters this same script on the worker word — and return 0 immediately (`:2561`).

Each `*_worker` installs `trap 'rm -f "$pid_file"' EXIT INT TERM` so the pidfile cannot outlive the process (`:2582`, `:2650`, `:2689`, `:2752`), and removes the pidfile and clears the traps explicitly on the normal path (`:2604-2605`, `:2759-2760`). Refinements per job: `initkeys` declines a second concurrent run by testing the live pidfile first (`-t`, `:2677-2679`) and holds its own lock-file trap while generating (`:2150-2151`); `keygen` uses a per-instance pidfile (`openvpn.keygen-<instance>.pid`, `:2720`, `:2749`) and propagates the engine's exit code (`:2756`, `:2762`). The identical pattern is reused out-of-band: the hotplug lifecycle script spawns `ddnsservice` the same way (`root/etc/hotplug.d/openvpn/35-luci-app-openvpn-plus-lifecycle:60`), and boot self-heal guards trigger races with a lock-file mutex (`root/etc/hotplug.d/iface/35-luci-app-openvpn-plus-bootup:22-31`).

## Consequences

+ rpcd/browser calls never block on init.d sleeps or openssl: the wrapper answers at once (`:2561`), so the patched apply flow can fire service and firewall workers in parallel (`openvpn.js:1880-1882`).
+ Single-instance semantics per job without a supervisor: pidfiles identify workers, ghost-kill prevents overlap, traps prevent stale pidfiles.
− Detached workers lose their stdout to the caller, so progress must detour through files: keygen appends to `/tmp/openvpn.keygen.log` (`:2301`) which the view polls (`root/www/luci-static/resources/view/vpn/openvpn-keygen.js:592-600`); service workers return no completion status and the UI learns the outcome later via `service.list` polling (`openvpn.js:438-443`). `inferred`: whether this file-based feedback is a chosen design or an accepted limitation is not stated in code.
− Two code paths per job (wrapper + worker) must keep argument validation in sync — both halves re-check inputs before acting (e.g. the worker re-validates and cleans up on unknown commands, `:2595-2600`).
− A new request of the same kind kills an in-flight worker (ghost-kill, `:2550-2551`) — a liveness/safety trade; `initkeys` is the exception that declines instead (`:2677-2679`).

## Status

Accepted 2026-12-08. Supersedes nothing. A real job queue or ubus async session object would supersede this ADR.
