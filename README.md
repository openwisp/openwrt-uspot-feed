# OpenWrt uspot feed

This feed provides `uspot`, `uspot-www` and `uspotfilter` for OpenWrt 25.12. It uses a pinned snapshot of the upstream [uspot next branch](https://github.com/f00b4r0/uspot/tree/next), rather than the version in the OpenWrt packages feed.

## Usage

Add this line to `feeds.conf` before the `packages` feed:

```text
src-git uspot https://github.com/openwisp/openwrt-uspot-feed.git
```

Update and install the feeds using OpenWrt's `scripts/feeds` tool, then select `uspot-www` in the build configuration. It selects `uspot`, which in turn selects `uspotfilter`.

If the packages feed's `uspot` is already installed, uninstall it with `./scripts/feeds uninstall uspot` before installing the custom feed's package with `./scripts/feeds install -p uspot uspot`.

## Updating uspot

Update `PKG_SOURCE_DATE`, `PKG_SOURCE_VERSION` and `PKG_MIRROR_HASH` in `uspot/Makefile` together. Generate the hash from the archive produced by the OpenWrt build system, and test the new snapshot against OpenWrt 25.12 before publishing it. The fixed revision keeps builds reproducible; updating the feed alone does not automatically move to the latest upstream commit.
