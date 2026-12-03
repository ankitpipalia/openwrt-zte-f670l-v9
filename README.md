# OpenWrt for the ZTE ZXHN F670L V9 (128 MiB)

Experimental OpenWrt port for the **ZXHN F670L V9 with 128 MiB RAM, 128 MiB SPI NAND, and the P10N6 bootloader**. The port is based on [imperfect-fourth's F670L tree](https://github.com/imperfect-fourth/openwrt-zte-zxhn-f670l) at commit [fdf4627](https://github.com/imperfect-fourth/openwrt-zte-zxhn-f670l/commit/fdf462748c9621449994ae1de07991490e720ca8). Confirm the hardware and flash layout before writing an image. Other F670L revisions and bootloaders require separate verification.

- [Releases](https://github.com/ankitpipalia/openwrt-zte-f670l-v9/releases) contains the sysupgrade and RAM-boot images, checksums, and package manifest.
- [Build instructions](docs/build.md) describe the pinned base, complete port patch, configuration, and feed revisions.
- [Hardware and validation notes](docs/validation.md) describe the boot, Ethernet, storage, and upgrade changes and the tests performed on one V9 unit.

## Image selection

| Image suffix | Intended use |
| --- | --- |
| `-initramfs.uImage` | Temporary boot from RAM through the bootloader. |
| `-squashfs-sysupgrade.bin` | Upgrade from a compatible OpenWrt installation on this board. Run `sysupgrade -T` first. |

Verify the release downloads with `sha256sum -c SHA256SUMS` or `shasum -a 256 -c SHA256SUMS`. Run the first boot on an isolated LAN, set a root password, and configure your own Wi-Fi and SSH credentials. The upgrade writes the existing OpenWrt bank. Keep a verified private backup and a tested recovery path before upgrading. The sysupgrade image is for OpenWrt's upgrade path. First installation from stock requires a board-specific procedure and is outside this release.

## Support status

Ethernet, both Wi-Fi radios, USB storage, and USB extroot were verified on one V9 unit. GPON and the phone port are unsupported. Front-panel LAN indicators, sustained throughput, and recovery from an interrupted flash remain unverified or incomplete. The firmware uses an OpenWrt snapshot and has no claim of official OpenWrt device support.

The OpenWrt changes are distributed under GPL-2.0-only. See [COPYING](COPYING). The upstream tree and included packages retain their own licensing and attribution.
