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

## Compilling
First, make defconfig on this repository.
```bash
make defconfig
```
Now, rename localversion and active auto git hash (Optional)
```bash
scripts/config --set-str LOCALVERSION "-moto-android12-5.4"
scripts/config --enable CONFIG_LOCALVERSION_AUTO
# Garants that the kernel uses your .config
make olddefconfig
```
now, JUST BUILD!
```bash
mkdir -p out
make OUT=out
```
Modules (obrigatory if flashed on a ROM. fastboot boot didn't care. Optional if you just use fastboot boot)
```bash
make OUT=out modules
```

The output will be
- `out/vmlinux`
- maybe `out/vmlinuz`
- `out/Image`
- maybe `out/Image.gz`

You can use AnyKernel3 to make this a flashable kernel.
Or if you want a boot.img, use magiskboot (will have no recovery, because the Motorola SM6375 series uses Recovery-on-boot)
