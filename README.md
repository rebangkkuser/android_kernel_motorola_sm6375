# LineageOS Kernel for Motorola SM6375 Devices

All credits go to the [LineageOS project](https://lineageos.org/).

This kernel is based on the Motorola SM6375 LineageOS kernel, following the `lineage-24.0` branch.

This branch targets Android 17.

## Key Differences

The main difference between this kernel and the upstream version is the Android Common Kernel base.

The upstream kernel uses the `android11-5.4` LTS branch, while this fork uses `android12-5.4`.

This means the kernel may include additional patches and improvements, but it may also introduce compatibility issues and conflicts with vendor components.

## Disclaimer

**THIS KERNEL IS EXPERIMENTAL.**

- It may fail to boot.
- Bugs and unexpected behavior are possible.
- Compatibility with vendor components is not guaranteed.

Please report bugs and issues at:

https://github.com/rebangkkuser/android_kernel_motorola_sm6375/issues

## License

Licensed under the GPL-2.0 license (Linux kernel license).
See the [LICENSE](LICENSE) file for more information.

## Building

Target release:

```text
5.4.302-moto-android12-5.4
```

Do not build on Termux. Run the steps below inside a GitHub Codespace created from this repository and the `android12-5.4` branch.

Recommended machine: 4 cores / 16 GB RAM / 32 GB disk.

### 1. Install dependencies

```bash
sudo apt update
sudo apt install -y \
  bc bison build-essential flex libelf-dev libssl-dev libncurses-dev \
  python3 rsync cpio zip unzip kmod \
  gcc-aarch64-linux-gnu clang-14 lld-14 llvm-14

export PATH=/usr/lib/llvm-14/bin:$PATH
```

### 2. Define the build variables

```bash
cd /workspaces/android_kernel_motorola_sm6375

export KREL="5.4.302-moto-android12-5.4"
export MAKEARGS="O=out ARCH=arm64 LLVM=1 CROSS_COMPILE=aarch64-linux-gnu- EXTRAVERSION=-moto-android12-5.4"
```

The `EXTRAVERSION` override produces exactly `5.4.302-moto-android12-5.4`.

### 3. Generate the configuration

```bash
make $MAKEARGS vendor/holi-qgki_defconfig
```

Merge the Motorola/bangkk and Lineage fragments:

```bash
scripts/kconfig/merge_config.sh -m -O out out/.config \
  arch/arm64/configs/vendor/ext_config/moto-holi-bangkk.config \
  arch/arm64/configs/vendor/ext_config/debug-holi-bangkk.config \
  arch/arm64/configs/vendor/ext_config/lineage_moto-holi.config
```

The base config sets `CONFIG_LOCALVERSION="-moto"`. Clear it so `-moto` is not duplicated:

```bash
scripts/config --file out/.config --set-str LOCALVERSION ""
```

Optional: enable F2FS compression to test the ACK12 port:

```bash
scripts/config --file out/.config -e F2FS_FS_COMPRESSION
```

Finalize the config:

```bash
make $MAKEARGS olddefconfig
```

Verify the release before building:

```bash
make $MAKEARGS kernelrelease
```

Expected output:

```text
5.4.302-moto-android12-5.4
```

Also check:

```bash
grep '^CONFIG_LOCALVERSION=' out/.config
```

It must be empty:

```text
CONFIG_LOCALVERSION=""
```

### 4. Build

```bash
make -j$(nproc) $MAKEARGS Image modules
```

The boot image is generated at:

```text
out/arch/arm64/boot/Image
```

### 5. Install the modules

```bash
rm -rf /workspaces/modules-staging

make -j$(nproc) $MAKEARGS \
  INSTALL_MOD_PATH=/workspaces/modules-staging \
  modules_install
```

Check the release directory:

```bash
ls /workspaces/modules-staging/lib/modules/
```

Expected:

```text
5.4.302-moto-android12-5.4
```

### 6. Package with AnyKernel3

```bash
cd /workspaces
git clone --depth=1 -b bangkk \
  https://github.com/rebangkkuser/AnyKernel3.git

cd /workspaces/android_kernel_motorola_sm6375

cp out/arch/arm64/boot/Image /workspaces/AnyKernel3/Image

mkdir -p /workspaces/AnyKernel3/vendor_ramdisk/lib/modules
cp -a /workspaces/modules-staging/lib/modules/. \
  /workspaces/AnyKernel3/vendor_ramdisk/lib/modules/

ls -la /workspaces/AnyKernel3/vendor_ramdisk/lib/modules/5.4.302-moto-android12-5.4
```

Create the flashable ZIP:

```bash
cd /workspaces/AnyKernel3

zip -r9 /workspaces/AnyKernel3-bangkk.zip . -x '*.git*'
```

Output:

```text
/workspaces/AnyKernel3-bangkk.zip
```

### 7. Flash

Flash the ZIP from a recovery or kernel manager that supports AnyKernel3.

The `bangkk` branch installs:

- `Image` to the boot partition
- modules to `vendor_ramdisk/lib/modules/`
- support for Android 14.0-17.0
- device name `bangkk`

### Notes

- `CONFIG_F2FS_FS_COMPRESSION` is not enabled by default in `holi-qgki_defconfig`; the optional step above enables it for testing.
- `CONFIG_QCA_CLD_WLAN=m` comes from `lineage_moto-holi.config`. Without that fragment, Wi-Fi is not built.
- The release string must match between `Image` and the installed modules. Every `make` command above uses the same `EXTRAVERSION`.
- If the build fails, keep the last part of the log and fix it before creating the ZIP.
