# ADR 0004 — Flood-guard as interpolated per-instance nft include fragment

Status: Accepted

## Context

fw4 owns the live nftables ruleset; the app must not fight it with direct `nft` calls. Each OpenVPN server instance has its own port and protocol and needs an independent packet-validation chain and timeout-based ban sets, but a statically shipped rules file can know neither instance ids nor ports, and nft names must be unique per instance. Flood-guard is opt-in per server via `setenv floodguard on` (`root/etc/openvpn/luci/server.default.conf:34`), which the view parses before deciding to install anything (`root/www/luci-static/resources/view/vpn/openvpn.js:4569-4570`).

## Decision

Ship one template, `root/etc/openvpn/luci/default.nft`, written against a sample id `instance0` — ban sets `openvpn_block_ipv4_instance0`/`openvpn_block_ipv6_instance0` (`:30`, `:35`) and chain `openvpn_floodguard_instance0` (`:41`) — with the port abstracted as `$ovpn_port` in every rule (first rule `:45`).

The view clones it per instance instead of the backend: `generate_nft_file` (`openvpn.js:4760`) reads the template (`:4761-4763`), deletes whichever of the TCP/UDP blocks contradicts the instance protocol by regex over the `# === START/END OF TCP|UDP BLOCK ===` markers (`:4772`, `:4774`), globally rewrites `instance0` → `<id>` (`:4779`) and `$ovpn_port` → port (`:4782`), and writes `<id>.nft` only when the content actually differs (`:4789-4790`). A generated one-rule jump script `<id>.jmp.nft` (`:4802`, path `:4925`) holds `tcp|udp dport <port> jump openvpn_floodguard_<id>` (`:4807`, `:4809`) and is likewise diff-written (`:4821-4822`).

Both files are hooked into fw4 declaratively as UCI firewall `include` sections named `openvpn_inc_<id>` / `openvpn_jmp_inc_<id>` (`:259`, `:260`) of `type nftables` with `position table-pre` (`:4962-4966` for the chain file, `:4975` for the jump file); they are removed again when flood-guard is invalid (`:4990-4991`). Applying remains fw4's job: the backend only ever runs `/etc/init.d/firewall` (`root/usr/libexec/luci-app-openvpn-plus:660`).

## Consequences

+ fw4 stays the single owner of the live ruleset; the app produces files and UCI only, so reloads and boot behave like any other fw4 user (`:660`).
+ Per-instance names scale to N instances without collisions, and the ban sets carry their own timeouts (`:30-33`).
+ Diff-before-write keeps unchanged instances from hitting flash (`:4789-4790`, `:4821-4822`).
− Template and view are coupled by magic strings: the sample id `instance0` (`:4779`), the `$ovpn_port` placeholder (`:4782`) and the exact block-marker comments (`:4772`, `:4774`); editing `default.nft` without preserving them silently breaks regeneration.
− Include ordering relies on fw4 semantics (`position table-pre`, `:4965`) which the app writes but does not verify at runtime (`inferred` — no validation code seen).

## Status

Accepted 2026-12-08. Supersedes nothing. Backend-side rendering of per-instance rules would supersede this ADR.
