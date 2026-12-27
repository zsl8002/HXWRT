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

## Build and release
The GitHub Actions workflow updates the ImmortalWrt 25.12 source and its matching package feeds before configuring and compiling. The exact firmware version is derived from the checked-out source revision and commit. Release assets share that version identifier and include:
- compressed ext4 combined EFI IMG
- QCOW2 converted from the same IMG for Proxmox VE
- SHA256 checksums, build metadata, selected package versions and build log

The branch is a rolling development branch; until upstream publishes a numbered stable point release, the embedded version is labelled `25.12-SNAPSHOT`. The source revision and commit hash distinguish each actual build. No fixed future point-release number is fabricated.

## Reproducibility
The build log records the ImmortalWrt commit and each feed commit. Package feeds are refreshed at build time, so builds intentionally track current compatible feed revisions. A failed build does not publish a release.
