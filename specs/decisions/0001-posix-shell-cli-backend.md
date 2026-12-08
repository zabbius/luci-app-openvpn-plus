# ADR 0001 — Single POSIX-shell CLI backend with a plain-text protocol

Status: Accepted

## Context

A browser on an OpenWrt box can reach the system only through rpcd/ubus. The conventional shapes are a resident daemon exposing a custom ubus object, or rpcd `file` exec of a helper binary. This package has callers beyond the browser: the OpenVPN daemon itself executes the helper as its site-to-site hook — the view generates `client-connect "/usr/libexec/luci-app-openvpn-plus iroute"` into the server conf (`root/www/luci-static/resources/view/vpn/openvpn.js:1384`) — and hotplug scripts exec it directly (`root/etc/hotplug.d/openvpn/35-luci-app-openvpn-plus-lifecycle:60`). The package ships no init script and no `/etc/config/openvpn`; its install list is only hotplug hooks, conf/nft templates, ACLs, menu, view JS and the helper (`Makefile:45-72`).

## Decision

All backend logic lives in one POSIX shell script, `#!/bin/sh` (`root/usr/libexec/luci-app-openvpn-plus:1`), dispatched by a single `case "$1"` (`:2778`): 31 synchronous words (`:2779-2809`) plus 4 async wrapper/worker pairs (`:2812-2819`, see ADR 0005), with a `usage()` mirror for unknown words (`:2765-2775`) and a final `exit "$?"` (`:2825`).

The wire protocol is plain text plus the process exit code:

- Errors go to stderr with a nonzero exit (`printf "ERROR: …" >&2; return 1`, e.g. `:2533-2534`); success payloads are `SUCCESS: …` lines or bare data on stdout (`:867`).
- The JS transport declares rpcd `file` exec once (`root/www/luci-static/resources/view/vpn/openvpn.js:407-411`), passes a pure argv array (`:417-418`), maps any nonzero exit to the string `ERROR: CODE_<n>` (`:421-423`) and otherwise returns trimmed stdout (`:424-433`).

It is deliberately not a ubus service: rpcd reaches the script only by exec-ing its path — the config-role ACL grants `exec` on the whole binary (`root/usr/share/rpcd/acl.d/luci-app-openvpn-plus.json:19`), the read-only role on five argv prefixes (`root/usr/share/rpcd/acl.d/luci-app-openvpn-plus-status.json:13-17`) — and the same path is exec'd directly by non-ubus callers (`openvpn.js:1384`, `lifecycle:60`). The only ubus objects involved are rpcd's own `file`/`service`/`system`/`network`/`uci` (`luci-app-openvpn-plus.json:7-13`).

## Consequences

+ Any caller that can exec a file can use the backend — browser (via rpcd), shell hooks, OpenVPN daemon, hotplug — over one code path.
+ No daemon lifecycle: nothing to start at boot, no IPC state, no `.service` file (`Makefile:45-72`).
+ Trivially debuggable: every call is argv in, text out.
− One process spawn per call; state must live in files (pidfiles, logs), not memory (ADR 0005).
− No typed interface: both sides parse strings; input hardening must be re-done per call inside the backend (`internal_checkpath` `:179-215`, `internal_checkname` `:111`).
− ACL granularity stops at argv prefixes — the read-only role is cut by whole command words, not by parameters (`luci-app-openvpn-plus-status.json:13-17`).

`inferred`: the code nowhere states "ubus was rejected"; the no-daemon, direct-exec shape is evidenced by the shipped file set and the caller diversity above, not by an explicit comment.

## Status

Accepted 2026-12-08. Supersedes nothing. A documented ubus service split (custom rpcd plugin) would supersede this ADR if per-call exec cost or ACL granularity ever demands it.
