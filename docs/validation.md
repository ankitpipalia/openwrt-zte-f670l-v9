# Hardware and validation notes

## Boot and Ethernet

The tested model has a ZX279128S with two Cortex-A9 cores and 128 MiB RAM. Its bootloader uses buffers in the lowest 32 MiB of RAM. The image loads at `0x44008000`; the kernel decompresses at `0x42008000`, above the reserved region. The appended DTB fix moves the decompressor stack out of the device tree before looking up the usable memory range. An early build overwrote the DTB and failed before bringing up Ethernet. QEMU verified the decompression address and intact device tree. The physical V9 unit booted beyond the SoC hardware accesses absent in QEMU.

The Ethernet driver needs a 16 MiB coherent DMA allocation at probe. The build reserves a 32 MiB CMA pool. The hardware test verified the LAN uplink, IPv4 connectivity, SSH, and both MediaTek Wi-Fi radios. The Wi-Fi drivers read calibration data from the device's onboard storage.

## Flash and extroot

The tested SPI NAND has 128 KiB erase blocks and 2 KiB pages. On the tested layout, bank B starts at `0x03a00000`, with the OpenWrt UBI region at `0x04020000`. The bank header and immutable kernel payload have separate CRC checks. The upgrade validates bank geometry and CRC range before writing. The NAND write layout keeps mutable UBI outside the bootloader's kernel CRC range. A historical combined image that covered mutable UBI lost its bootable state after the overlay changed.

The in-place sysupgrade passed a no-write validation and then booted on hardware with its settings restored. The first boot used the internal overlay. A further boot with the USB stick connected selected USB extroot automatically. The read-only image includes `block-mount`, USB mass-storage and SCSI disk support, ext4, and the early module entries required for that mount. Recovery after an interrupted write and fallback after a cold boot with USB unplugged remain unverified.

A forced restart using `sync && reboot -f` worked over SSH on the tested build. SSH returned with a new boot ID, USB extroot, both radios, and the saved network configuration. The USB filesystem replayed its journal. Plain `reboot` had stalled on an earlier test. A remote restart requires a working connection or an independently controlled power supply.

## Access point and add-on packages

Bridge the intended LAN ports and Wi-Fi interfaces, assign a management address on the upstream subnet, and use the upstream router for DHCP and the Internet gateway. Confirm access from that subnet before changing how a live access point obtains its management address.

LuCI and Etherwake were installed and checked separately on USB extroot. Tailscale and Cloudflared were also USB add-ons. Tailscale enrolled and reconnected in userspace mode because the test kernel lacked TUN. Subnet and exit-node advertisements need approval in the tailnet. Cloudflared startup stalled management services and never produced a successful registration during the tests. Keep these resource-heavy services off the boot path until tested under load. The device often had only about 10–18 MiB available RAM and no swap. Large USB capacity alone did not prevent those stalls.
