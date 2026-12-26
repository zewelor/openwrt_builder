When adding new host:

- add in docker compose
- add in justfile
- add files in files with correct naming
    - remember to auto add ssh keys

OpenWrt version is configured in `.env` as `OPENWRT_VERSION` and updated by Renovate.
Renovate watches `ghcr.io/openwrt/imagebuilder:x86-64-*` as a proxy for Docker imagebuilder availability, then writes only the version number to `.env`.
The x86-64 imagebuilder is not used for router builds; `docker-compose.yml` still defines the real imagebuilder targets.
When bumping OpenWrt manually, update `.env` only.
`Build images` ignores README-only changes and workflow changes outside `.github/workflows/image.yml`; on relevant pushes it refreshes the current `OPENWRT_VERSION` release tag.

## Package audit for OpenWrt 25.12.7

On 2026-12-26, all six profiles built with ImageBuilder r33553-be3d18fc70.
**The cleanup saves zero bytes in the sysupgrade files.** Each resolved APK
manifest loses only the `luci` metapackage. Every other package and version
and the lists of enabled and disabled services stay identical.

### Measurements

Stock means the same target and device profile without custom packages, files
or service overrides. Before means commit `ce5641b` with its overlays. After
uses the same settings with the cleanup. Counts include transitive dependencies.
The +/− column compares package names before cleanup against stock.

| Service | Target and device | APK stock → before → after | +/− | Stock bytes | Before bytes | After bytes |
|---|---|---:|---:|---:|---:|---:|
| ap_michal | mediatek/mt7622 · Redmi AX6S | 118 → 204 → 203 | +95/−9 | 10,666,603 | 16,867,947 | 16,867,947 |
| ap_basement | ramips/mt7621 · Mi Router 4A Gigabit | 116 → 201 → 200 | +94/−9 | 7,209,550 | 12,845,646 | 12,845,646 |
| parents_router | ramips/mt7621 · Mi Router 4A Gigabit | 116 → 214 → 213 | +105/−7 | 7,209,550 | 12,845,646 | 12,845,646 |
| summerhouse_router | ramips/mt7621 · Mi Router 3G | 124 → 233 → 232 | +119/−10 | 7,363,174 | 13,998,694 | 13,998,694 |
| x0 | ramips/mt7621 · EdgeRouter X | 89 → 189 → 188 | +107/−7 | 5,950,346 | 11,735,946 | 11,735,946 |
| portosanto_router | mediatek/filogic · GL-MT6000 | 141 → 313 → 312 | +180/−8 | 10,148,160 | 86,784,320 | 86,784,320 |

The tightest kernel is on the Mi Router 3G. The two 4A devices have the
least room for a larger combined image. For split layouts, compare the
`kernel` and `root` members of the sysupgrade tar separately.

| Service | Region | Capacity (KiB) | Headroom after cleanup (whole KiB) |
|---|---|---:|---:|
| ap_michal | UBI minus sysupgrade ITB | 117,248 | 100,775 |
| ap_basement, parents_router | firmware minus sysupgrade BIN | 14,848 | 2,303 |
| summerhouse_router | kernel / UBI | 4,096 / 120,320 | 826 / 109,927 |
| x0 | kernel / UBI | 6,144 / 253,696 | 2,874 / 245,512 |
| portosanto_router | kernel / rootfs | 32,768 / 7,589,376 | 28,506 / 7,508,901 |

These are nominal margins from ImageBuilder device trees and image recipes.
UBI metadata, bad blocks and writable data reduce usable space. GL-MT6000
uses the [reference eMMC partition table](https://forum.gl-inet.com/t/gl-mt6000-possible-to-permanently-resize-rootfs-partition-on-emmc/40117)
with 512-byte sectors. Its builder also pads the factory kernel to 32 MiB.
No live partition table, free overlay space or runtime behavior was tested.

### Package decisions

- **Remove globally** the redundant `luci` request and second `ip6tables`
  token. APK metadata shows that `luci` ships only an empty package list.
  `luci-ssl` pulls in both `luci-light` and `luci-app-package-manager`,
  plus TLS support. Dropbear, SFTP, uHTTPd, ubus and all LuCI modules remain.
- **Remove only on summerhouse_router** the repeated `ca-bundle` request.
  Keep the shared TLS trust bundle even though all current targets include it.
  The USB LED trigger exclusion affects only this profile. Keep USB 3 support
  here and on Porto Santo, along with the target storage and radio drivers.
- **Keep PPP exclusions** on all six. Stock includes `ppp`, `ppp-mod-pppoe`,
  `kmod-ppp`, `kmod-pppoe`, `kmod-pppox`, `kmod-slhc` and `kmod-lib-crc-ccitt`.
  All seven disappear. Only the LuCI protocol UI `luci-proto-ppp` remains.
  The router WAN templates use DHCP and optional DHCPv6. APs bridge VLANs
  without a WAN interface.
- **Keep per role.** Both APs use full `wpad-mbedtls` and omit dnsmasq.
  All four routers retain WireGuard including its tools and LuCI integration.
  Parents uses dnsmasq. Summerhouse replaces dnsmasq and `odhcpd-ipv6only`
  with full odhcpd and Unbound, and keeps adblock, Mosquitto and the Home
  Assistant ubus ACL and `rpcd-mod-file`. Its [connectivity check](files/summerhouse_router/root/dns-test.sh)
  calls `nc`. Both older Xiaomi routers use basic wpad.
- **Keep x0 and Porto Santo specifics.** Both use dnsmasq and Avahi for mDNS.
  x0 needs `ethtool` at boot for the GRO workaround. It has no radio drivers,
  wpad or Wi-Fi collectors. LuCI network/status modules pull in iwinfo.
  Porto Santo uses full wpad and needs Docker, Python and requests for
  container automation, including an `nc` probe. Keep its networking modules.
- **Keep monitoring.** All profiles have the Lua exporter plus NAT traffic,
  netstat and OpenWrt collectors. Five add Wi-Fi and station collectors.
  Ansible configures all six. An inactive scrape job alone is insufficient
  evidence to remove an exporter.
- **Require operator evidence before further cuts.** Keep `tcpdump`, `iperf3`,
  `btop`, `netcat`, `bind-tools` (including dig), `ss`, `ip-bridge`, `curl`,
  `vim`, `iputils-ping` and coreutils base64 and checksums. Overlap with
  BusyBox does not establish equivalent flags. Ansible's community.openwrt
  1.13.0 init role requests `coreutils-sha1sum` when the openssl CLI is absent.

### Isolated experiments excluded from the change

Savings below are measured against the original sysupgrade files, in KiB.

| Experiment | ap_michal | ap_basement | x0 | Reason to retain |
|---|---:|---:|---:|---|
| Omit `odhcpd-ipv6only` | 48 | 64 | — | AP provisioning requires the init script |
| Omit both `ip6tables` tokens | 148 | 128 | 120 | Removes 11 packages and the IPv6 compatibility CLI |
| Add `-luci-app-firewall -firewall4` | 40 | 64 | — | APK selects legacy firewall |
| Also omit `luci` and `luci-ssl` | 492 | 448 | — | Loses LuCI and firewall management |

On APs `-odhcpd` misses the installed `odhcpd-ipv6only` variant. Keep it
disabled. Ansible unconditionally stops `odhcpd` on APs. The service module
in community.openwrt 1.13.0 fails if the init script is absent. Update
provisioning before removing this package.

The default firewall is `firewall4` with `nftables-json`. The two APs disable
the service. Unlike the earlier 25.12.5 experiment, the 25.12.7 build
succeeded with both exclusions. `luci-light` still requires `luci-app-firewall`,
which needs `uci-firewall`. APK installed `firewall` and `nftables-nojson`.
Keep firewall4. The separate `ip6tables` request resolves to `ip6tables-nft`
with `xtables-nft` and kernel compatibility modules. No direct invocation was
found in Ansible. Confirm manual usage before dropping the CLI.

### Rechecking

Use `docker compose config --format json` for the six image tags, commands
and overlay paths. Run each command in its matching ImageBuilder with
read-only overlays and separate temporary output directories, sharing APK
caches only within a target. For stock omit `PACKAGES`, `FILES` and
`DISABLED_SERVICES`. Check the generated SHA-256 sums, compare versioned
`.manifest` files and service lists, and measure each sysupgrade file and
its payloads. Package feeds can change even for the same release.

Check the package list against provisioning tasks, UCI templates, monitoring
and Home Assistant configuration before removing services. This audit used
isolated builds only.
