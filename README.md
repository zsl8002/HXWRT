# HXWRT

HXWRT is an x86_64 PVE-oriented firmware built from the **ImmortalWrt `openwrt-25.12` branch**.

## Included
- Generic x86_64 target, ext4 combined EFI image
- LuCI with Argon theme and Simplified Chinese base translation
- PassWall (**not PassWall2**) and its Simplified Chinese translation
- ttyd and LuCI ttyd application
- Explicit netfilter kernel module selections used by the firewall/PassWall stack

## Rolling updates for PassWall

**Every rolling build must also refresh PassWall itself and its related dependencies.** The build workflow updates the PassWall package and LuCI feeds from their configured upstream branches before installing feeds and compiling; it must not intentionally reuse an old, pinned PassWall feed revision or stale PassWall package/dependency sources.

Each build therefore picks up the latest feed revisions available at build time, subject to compatibility with the selected ImmortalWrt 25.12 source. The firmware must compile PassWall and its dependency chain together from those refreshed feeds. Record the exact PassWall feed commit IDs in the build metadata so each release can be traced. This is a build-time source update, not a promise that every upstream commit is compatible; if an update breaks dependency resolution or compilation, fix the incompatibility and verify a successful build before publishing.

## APK repositories and root filesystem size

- Set the ext4 root filesystem partition to **2048 MiB (2 GiB)**. The build validates the generated ext4 image size before packaging IMG and QCOW2 outputs.
- Keep the six official ImmortalWrt runtime APK repositories (target, base, luci, packages, routing and telephony). PassWall packages are compiled into HXWRT from the rolling PassWall feeds, but those feed names are marked build-only so the router does not try to fetch nonexistent per-feed `packages.adb` indexes.
- Ship an intentionally empty `/etc/apk/repositories.d/customfeeds.list`; do not add unsigned SourceForge repositories or bypass APK signature verification. The build checks the final `distfeeds.list` and custom feed overlay.

## Build and release
The GitHub Actions workflow updates the ImmortalWrt 25.12 source and its matching package feeds before configuring and compiling. The exact firmware version is derived from the checked-out source revision and commit. Release assets share that version identifier and include:
- compressed ext4 combined EFI IMG
- QCOW2 converted from the same IMG for Proxmox VE
- SHA256 checksums, build metadata, selected package versions and build log

HXWRT publishes numbered stable releases only. The current stable base is ImmortalWrt **25.12.3**; the build sets `CONFIG_VERSION_NUMBER="25.12.3"` and appends the exact checked-out source revision as `CONFIG_VERSION_CODE` (for example, `r12345-<12-character-commit>`). The workflow rejects any `SNAPSHOT` value, non-semantic version number, or missing/malformed source revision before packaging. If the stable base version is updated, change the configured stable number and its workflow assertion together.

## Reproducibility
The build log records the ImmortalWrt commit and each feed commit. Package feeds are refreshed at build time, so builds intentionally track current compatible feed revisions. A failed build does not publish a release.


## GeoData integrity and first-boot recovery

- Build and ship the rolling PassWall-feed packages `v2ray-geosite`, `v2ray-geoip`, and `geoview`, alongside Xray and sing-box. The feed's pinned SHA-256 values validate the downloaded GeoIP/GeoSite database payloads during package preparation.
- Keep PassWall's own GeoIP/GeoSite update URLs and scheduled/manual rule-update workflow enabled; the HXWRT recovery helper does not replace or pin PassWall's updater.
- At first boot and before PassWall on subsequent boots, validate that `/usr/share/v2ray/geosite.dat` and `geoip.dat` exist, are non-empty, and can be read by geoview. If missing/invalid, invoke PassWall's own `rule_update.lua` for `geoip,geosite`.
- Mirror the validated databases into PassWall's temporary Xray GeoData directory and convert each configured `geosite:` tag to a local sing-box `.srs` file under `/tmp/etc/passwall_tmp/singbox_srss/`. Check generated SRS files with sing-box's config validator before allowing the repair hook to report success.
- The build fails if GeoData packages, geoview, Xray, or sing-box are absent/empty, or if the shipped GeoSite database lacks representative rules used by the default profile.
