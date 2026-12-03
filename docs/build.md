# Build the F670L V9 port

Use a Linux OpenWrt build environment with the standard [OpenWrt build prerequisites](https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem). The tested build used Ubuntu 24.04 and Linux 6.18.60 for the target.

Run the following from the root of this repository. Set up a fresh upstream checkout and apply the port patch before expanding the configuration.

```sh
port_dir=$(pwd)
git clone https://github.com/imperfect-fourth/openwrt-zte-zxhn-f670l.git openwrt-build
cd openwrt-build
git checkout --detach fdf462748c9621449994ae1de07991490e720ca8
git apply --check "$port_dir/f670l-v9.patch"
git apply "$port_dir/f670l-v9.patch"
cp "$port_dir/feeds.buildinfo" feeds.conf
./scripts/feeds update -a
./scripts/feeds install -a
cp "$port_dir/config.buildinfo" .config
make defconfig
make -j"$(nproc)"
```

Outputs are written to `bin/targets/sanechips/generic/`. The patch includes changes to NAND upgrade validation, the F670L partition checks, the board device tree, the Ethernet driver, early ARM decompression, the image recipe, and APK base-files version metadata. The release includes the build configuration and feed pins used for the published images. A fresh build can differ in timestamps and signing identity.
