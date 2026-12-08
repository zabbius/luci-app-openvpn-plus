# ADR 0003 — Bundled zero-config default CA (key + certificate concatenated)

Status: Accepted

## Context

A freshly installed package has no PKI, yet every server instance references `ca`/`cert`/`key`/`dh`/`tls-crypt-v2` paths from its config (`root/etc/openvpn/luci/server.default.conf:22-25`, `:28`). Making the user generate a CA by hand would break the first-run flow; making the backend a resident PKI service would contradict ADR 0001. The code's own comment frames the scope as a fallback set: `# Create default fallback certificates and keys using the router name` (`root/usr/libexec/luci-app-openvpn-plus:2108`).

## Decision

The libexec `initkeys` action (`:2109`) self-heals a complete `*_default.*` set in `/etc/openvpn/keys` whenever any of the eight files is missing (`:2128-2135`). It is triggered on view load (`root/www/luci-static/resources/view/vpn/openvpn.js:5951` → `initkeys_async` spawn `:2681`), under a lock file with an EXIT/INT/TERM trap (`:2150-2151`) and an already-running check via `start-stop-daemon -K -t` (`:2677-2679`). The CN derives from the router hostname with UCI/static fallbacks (`:2157-2159`).

The CA is a single PEM file: the private key is written into `ca_default.crt` by `openssl req -keyout "$ca_default_crt"` (`:2181`) and the self-signed certificate is appended to the same file (`>> "$ca_default_crt"`, `:2184`), so later signing passes that one path as both `-CA` and `-CAkey` for the server (`:2195-2196`) and client (`:2210-2211`) certificates. All material is issued with `-days 36500` (`:2180`, `:2183`, `:2193`, `:2208`); the waterfall also covers EC server/client keys, DH parameters and tls-crypt-v2 keys (`# 4a)`–`# 4g)`, `:2179-2222`). On openssl/openvpn absence or chain failure, dummy stand-in files are written so OpenVPN still parses its config (`:2242-2249`); on success all files get `chmod 600` (`:2236`) inside a `700` directory (`:2144-2146`). The shipped templates reference the set (`server.default.conf:22-25`, `:28`), and instance creation queues the defaults as fallback sources (`openvpn.js:1673-1685`).

## Consequences

+ Zero-touch first run: the UI fires `initkeys` automatically and gates instance readiness on the key set; nothing to configure before a default server can start (`openvpn.js:5951`, `initkeys_async` `:2681`).
+ One-file CA is simple to secure and move: a single `chmod 600` covers key and certificate together (`:2236`).
− Unusual layout: every openssl signing must pass the same file twice (`-CA`/`-CAkey`, `:2196`, `:2211`); tooling that expects separate CA cert/key files will not recognize it.
− A static, per-router, 100-year CA (`:2180`) is convenience-grade; nothing in the code rotates or revokes it (`inferred` — no such code exists).

`inferred`: "zero-config" as a design goal is not stated verbatim; the code shows the mechanism (auto-run, fallback set, dummy stand-ins) and the `fallback` wording at `:2108`.

## Status

Accepted 2026-12-08. Supersedes nothing. A real PKI story (rotating CA, separate cert/key files) would supersede this ADR.
