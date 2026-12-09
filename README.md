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

Host requirements: Linux x86_64 (Debian/Ubuntu recommended), 4 cores, 16 GB RAM and at least 30 GB of free disk.

Building on Termux/Android is not supported.

Target release:

```text
5.4.302-moto-android12-5.4-g<hash>
```

`<hash>` is the short (12-character) hash of the commit being built.

### 1. Install the dependencies

```bash
sudo apt update
sudo apt install -y \
  bc bison build-essential flex libelf-dev libssl-dev libncurses-dev \
  python3 rsync cpio zip unzip kmod \
  gcc-aarch64-linux-gnu clang-14 lld-14 llvm-14

export PATH=/usr/lib/llvm-14/bin:$PATH
```

If clang 14 is not available in your distribution, use the AOSP prebuilt clang (`clang-r416183b`) and put its `bin` directory first in `PATH`.

### 2. Define the build variables

Run these commands from the kernel root:

```bash
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-
export LLVM=1
export LLVM_IAS=1
export KCFLAGS="-D__ANDROID_COMMON_KERNEL__"

export MAKEARGS="O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 CROSS_COMPILE=aarch64-linux-gnu- EXTRAVERSION=-moto-android12-5.4"
```

The `EXTRAVERSION` override replaces the Makefile value (`-android12-5.4`). The commit hash is appended by `CONFIG_LOCALVERSION_AUTO`, resulting in:

```text
5.4.302-moto-android12-5.4-g<hash>
```

### 3. Generate the configuration

Do not use `make defconfig`: it generates a generic configuration without the Holi/bangkk options.

Use the vendor QGKI defconfig:

```bash
make $MAKEARGS vendor/holi-qgki_defconfig
```

Merge the Motorola/bangkk fragments. The order matters: later files override earlier ones.

```bash
scripts/kconfig/merge_config.sh -m -O out out/.config \
  arch/arm64/configs/vendor/ext_config/moto-holi.config \
  arch/arm64/configs/vendor/ext_config/moto-holi-bangkk.config \
  arch/arm64/configs/vendor/ext_config/holi_consolidate.config \
  arch/arm64/configs/vendor/ext_config/holi_debug.config \
  arch/arm64/configs/vendor/ext_config/debug-holi.config \
  arch/arm64/configs/vendor/ext_config/debug-holi-bangkk.config \
  arch/arm64/configs/vendor/ext_config/lineage_moto-holi.config
```

For a `user` (release) build, omit the debug/consolidate fragments:

```text
holi_consolidate.config
holi_debug.config
debug-holi.config
debug-holi-bangkk.config
```

The fragments set `CONFIG_LOCALVERSION`, so clear it after merging and enable automatic git hash suffix. `scripts/config` already adds the `CONFIG_` prefix; do not pass `CONFIG_...` as the option name.

```bash
scripts/config --file out/.config --set-str LOCALVERSION ""
scripts/config --file out/.config -e LOCALVERSION_AUTO
```

Optional: enable F2FS compression to test the ACK12 port.

```bash
scripts/config --file out/.config -e F2FS_FS_COMPRESSION
```

Finalize the configuration:

```bash
make $MAKEARGS olddefconfig
```

Verify the release before building and save it:

```bash
KREL="$(make -s $MAKEARGS kernelrelease)"
echo "$KREL"
```

Expected output (example):

```text
5.4.302-moto-android12-5.4-g97e28a63d123
```

The suffix must match the current commit:

```bash
git rev-parse --short=12 HEAD
```

Also verify that `LOCALVERSION` is empty and the hash suffix is enabled:

```bash
grep -E '^CONFIG_LOCALVERSION(=|_AUTO)' out/.config
```

Expected:

```text
CONFIG_LOCALVERSION=""
CONFIG_LOCALVERSION_AUTO=y
```

For a clean release name, commit any tracked changes before building. A dirty tree adds `-dirty` to the release.

### 4. Build the kernel

```bash
make -j$(nproc) $MAKEARGS Image modules
```

The boot image is generated at:

```text
out/arch/arm64/boot/Image
```

### 5. Install the modules

```bash
rm -rf modules-staging

make -j$(nproc) $MAKEARGS \
  INSTALL_MOD_PATH="$PWD/modules-staging" \
  modules_install
```

Check the release directory:

```bash
ls modules-staging/lib/modules/
```

Expected: the exact `$KREL` value, for example:

```text
5.4.302-moto-android12-5.4-g97e28a63d123
```

### 6. Package with AnyKernel3

```bash
KERNEL_DIR="$PWD"

cd ..
git clone --depth=1 -b bangkk \
  https://github.com/rebangkkuser/AnyKernel3.git

cd "$KERNEL_DIR"

cp out/arch/arm64/boot/Image ../AnyKernel3/Image

mkdir -p ../AnyKernel3/vendor_ramdisk/lib/modules
cp -a modules-staging/lib/modules/. \
  ../AnyKernel3/vendor_ramdisk/lib/modules/

ls -la "../AnyKernel3/vendor_ramdisk/lib/modules/$KREL"
```

Create the flashable ZIP:

```bash
cd ../AnyKernel3

zip -r9 ../AnyKernel3-bangkk.zip . -x '*.git*'
```

Output:

```text
../AnyKernel3-bangkk.zip
```

### 7. Flash

Flash the ZIP from a recovery or kernel manager that supports AnyKernel3.

The `bangkk` branch installs:

- `Image` to the boot partition
- modules to `vendor_ramdisk/lib/modules/`
- support for Android 14.0-17.0
- device name `bangkk`

### Notes

- Use `O=out`, not `OUT=out`. The kernel Makefile only understands `O=`.
- Keep `CONFIG_LOCALVERSION_AUTO=y`; it appends the 12-character git hash to the release.
- The release string must match between `Image` and the installed modules. Use the captured `$KREL` when packaging.
- A dirty tree adds `-dirty` to the release; commit tracked changes before building.
- `CONFIG_F2FS_FS_COMPRESSION` is not enabled by default in `holi-qgki_defconfig`; the optional step above enables it for testing.
- `CONFIG_QCA_CLD_WLAN=m` is set in `moto-holi-bangkk.config` and also in `lineage_moto-holi.config`. Without one of those fragments, Wi-Fi is not built.
- If the build fails, keep the last part of the log and fix it before creating the ZIP.
