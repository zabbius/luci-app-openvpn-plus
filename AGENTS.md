# AGENTS.md

**luci-app-openvpn-plus** — a LuCI web front-end for managing OpenVPN servers and clients on OpenWrt.

- Views generate the instance `.conf` files, PKI material and nft flood-guard fragments in the browser, then drive a single POSIX-sh CLI (`root/usr/libexec/luci-app-openvpn-plus`) through rpcd `file.exec` (ubus) with a plain-text `SUCCESS:`/`ERROR:` wire protocol.
- The package ships **no init script and no `/etc/config/openvpn`**: instance lifecycle always goes through the `openvpn-openssl` package's `/etc/init.d/openvpn`, and the UCI config is created at runtime by the views.
- Long-running work (initkeys bootstrap, staged keygen, service effects, DDNS updates) runs as detached `start-stop-daemon` workers behind `*_async` wrapper actions; boot self-healing is hotplug-triggered.
- Privilege is split deliberately: the frontend owns content generation and crosses into privilege only via the backend's sandboxed `writefile`/`readfile`; the backend owns PKI, init.d control and system probes ([specs/decisions/0002](specs/decisions/0002-frontend-backend-ownership-split.md)).
- Installed surface: 14 files. Layer map and file table: [specs/architecture/overview.md](specs/architecture/overview.md).

## Specifications

`specs/` is this repo's durable memory and the entry point for any change. Start at **[specs/INDEX.md](specs/INDEX.md)** — spec table with statuses, task routing for common change scenarios, and the open-questions register. Binding rules for the spec system (doc types, format, status lifecycle, update protocol) are in **[specs/META.md](specs/META.md)**; on conflict META wins.

**Update rule (from META.md):** every code change names exactly one primary spec type and updates it **in the same commit**. A change that breaks an invariant re-cites the new anchor in the same commit — or moves the spec to `STALE` in INDEX.md. New spec files are added to INDEX.md with a one-line summary in the same commit.
