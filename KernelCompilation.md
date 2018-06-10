Building Gemian kernel for Gemini PDA is currently done outside of Debian packaging system. Here are the instructions to compile it (loosely based on https://github.com/bq/aquaris-M10-FHD).

## Compiling the kernel
First, you should clone the kernel repository:

```bash
$ git clone https://github.com/gemian/gemini-linux-kernel-3.18 kernel-3.18
```

At the same level of the "kernel-3.18" directory:

Download a prebuilt gcc:

```bash
$ git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9 -b nougat-release --depth 1
```

Create KERNEL_OUT dir:

```bash
$ mkdir KERNEL_OUT   
```

Your directory tree should look like this:
* kernel-3.18
* aarch64-linux-android-4.9
* KERNEL_OUT

Create kernel config based on _aeon6797_6m_n_halium_defconfig_, then, finally, build the kernel. You can  specify "-jCORES" argument based on the number of your CPUs to speed-up compilation.

```bash
$ make O=../KERNEL_OUT -C kernel-3.18 ARCH=arm64 aeon6797_6m_n_halium_defconfig
$ make O=../KERNEL_OUT -C kernel-3.18 ARCH=arm64  CROSS_COMPILE=../aarch64-linux-android-4.9/bin/aarch64-linux-android- -j8
```

## Creating bootable image
Gemini PDA bootloader requires kernel to be in Android Boot Image format, which includes kernel itself, ramdisk and parameters/cmdline in single file which is then flashed onto boot/linux_boot partition.

mkbootimg comes from Android Open Source Project, but no Makefile is provided to build it on Linux, so use forked version:

```bash
$ git clone https://github.com/osm0sis/mkbootimg.git
$ make -C mkbootimg
```

Download pre-made ramdisk (includes Busybox and init script forked from hybris-boot, which is currently configured to boot system from /dev/mmcblk0p29 partition):

```bash
$ curl -O https://gemian.thinkglobally.org/ramdisk.cpio.gz
```

Finally, use mkbootimg to combine kernel and ramdisk into boot.img-format file:

```bash
./mkbootimg/mkbootimg \
    --kernel KERNEL_OUT/arch/arm64/boot/Image.gz-dtb \
    --ramdisk ramdisk.cpio.gz \
    --base 0x40080000 \
    --second_offset 0x00e80000 \
    --cmdline "bootopt=64S3,32N2,64N2 log_buf_len=4M" \
    --kernel_offset 0x00000000 \
    --ramdisk_offset 0x04f80000 \
    --tags_offset 0x03f80000 \
    --pagesize 2048 \
    -o linux_boot.img
```

Resulting linux_boot.img can be flashed onto device using FlashTool or any other method.


### Updating to an experimental kernel

If you want to just try a one off version of a new kernel and you don't know if its going to work or not its best to pop it over the recovery partition, then boot holding the escape key (or whatever your boot loader normally gives you a dead android for)

```
sudo dd if=my-custom-linux-boot.img of=/dev/disk/by-partlabel/recovery
```

Note: This is only useful for 'smoke' testing a new kernel, the lk bootloader doesn't init the modem for recovery. Ideally we'd have another boot partition available as per [Bootloader](Bootloader) for experimenting or another OS. If it fails then you want to boot back to (~ recovery ~|~ a known good kernel ~) and check /proc/last_kmsg for any useful info.
