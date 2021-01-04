# Gemini

The Gemini kernel is buildable from either 'packaging' and 'native' branches for two versions of the kernel source that let you compile the kernel on an amd64 (packaging branch) or arm64 (native branch). So you can do simple builds with a regular 'debuild -b -uc -us' after pulling down the relevant branch and dependencies.

# Cosmo

The simplest way to for example add a module to your kernel build is to first update to the latest kernel on the server. If the upgrade reports a new kernel then also reboot.

```
sudo apt update
sudo apt upgrade
sudo reboot
```

Pull down the sources and switch to the packaging branch (the cosmo sources auto switch to cross compiling when needed, this process has also been tested in a debian 10 lxc container on a amd/x86 desktop):

```
git clone https://github.com/gemian/cosmo-linux-kernel-4.4.git
git checkout packaging
```

Edit the config to enable desired modules: cosmo-linux-kernel-4.4/arch/arm64/configs/k71v1_64_bsp_defconfig

Install the build dependencies:
```
sudo apt install devscripts build-essential bc qemu-user-binfmt
```

Compile the new kernel package:
```
cd cosmo-linux-kernel-4.4
debuild -b -uc -us
```

Install the built packages:
```
sudo dpkg -i ../cosmo-linux-kernel*deb
```

With the cosmo config this will flash the new kernel to the currently selected boot partition. If your doing something experimental that might cause your device to not boot you may wish to have previously flashed the old kernel to a different boot partition for recovery purposes. See [Debugging](https://github.com/gemian/gemian/wiki/Debugging#working-on-experimental-kernels).

### Gotchas
* If you didn't switch to the packaging branch debuild will complain 'cannot find readable debian/changelog anywhere!' so remember the 'git checkout packaging'.
* If debuild isn't found check build dependencies (devscripts).
* If the build fails 'scripts/dtc/dtc_overlay: Exec format error' due to wrong cpu arch check your running a kernel dated Dec 2020 or newer (uname -a) and installed the qemu build dependencies (qemu-user-binfmt).

***

# Historical interest

Building Gemian kernel for Gemini PDA used to be done outside of Debian packaging system. Here are the instructions to compile it (loosely based on https://github.com/bq/aquaris-M10-FHD) on that basis.

## Kernel addresses

These can be extracted from a boot.img file using the [bootimgtool](https://github.com/vianney/bootimgtool) on an known good boot image with '-i'.

### Gemini PDA

| | Address | Offset |
| ------------- | ------------- | ------------- |
| Page size | 2048 | |
| Kernel load address       | 0x40080000 |  |
| Ramdisk load address      | 0x45000000 | 0x04f80000 |
| Second stage load address | 0x40f00000 | 0x00e80000 |
| Device tree load address  | 0x00000000 |  |
| Tags load address         | 0x44000000 | 0x03f80000 |

Giving an example mkbootimg line:
```
  mkbootimg --kernel Image.gz-dtb --ramdisk initrd.img-gemini.cpio.gz --base 0x40080000 --second_offset 0x00e80000 --cmdline "bootopt=64S3,32N2,64N2 log_buf_len=4M" --kernel_offset 0x00000000 --ramdisk_offset 0x04f80000 --tags_offset 0x03f80000 --pagesize 2048 -o linux-boot.img
```

### Cosmo Communicator

| | Address | Offset |
| ------------- | ------------- | ------------- |
| Page size | 2048 | |
| Kernel load address       | 0x40080000 |  |
| Ramdisk load address      | 0x55000000 | 0x14f80000 |
| Second stage load address | 0x40f00000 | 0x00e80000 |
| Device tree load address  | 0x00000000 |  |
| Tags load address         | 0x54000000 | 0x13f80000 |

Giving an example mkbootimg line:
```
  mkbootimg --kernel Image.gz-dtb --ramdisk initrd.img-gemini.cpio.gz --base 0x40080000 --second_offset 0x00e80000 --cmdline "bootopt=64S3,32N2,64N2 log_buf_len=4M" --kernel_offset 0x00000000 --ramdisk_offset 0x14f80000 --tags_offset 0x13f80000 --pagesize 2048 -o linux-boot.img
```

## Compiling the kernel common steps
First, you should clone the kernel repository:

```bash
$ git clone https://github.com/gemian/gemini-linux-kernel-3.18 kernel-3.18
```
Create KERNEL_OUT dir:

```bash
$ mkdir KERNEL_OUT   
```

## Cross-compiling the kernel (on an x86 machine)
At the same level of the "kernel-3.18" directory:

Download a prebuilt gcc:

```bash
$ git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9 -b nougat-release --depth 1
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

## Cross compiling with debian provided compiler

You can simplify the above and use the debian provided compiler on stretch:

```
$ sudo apt-get install gcc-aarch64-linux-gnu
$ cd kernel-3.18
$ make O=../KERNEL_OUT ARCH=arm64 aeon6797_6m_n_halium_defconfig
$ make O=../KERNEL_OUT ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-
```

## Compiling the kernel directly on your Gemini PDA (arm64)

If you want to build the kernel on your Gemini, you will need to install the build dependencies. I will update this wiki entry when I do a fresh re-build. It definitely required the following:

```bash
$sudo apt-get install gcc libncurses5-dev bc make
```

You will need to disable a bunch of compiler warnings about indentations etc. the simple way is just to disable all warnings by editing the kernel Makefile 

```bash
$ vi ./kernel-3.18/Makefile 
```

and adding '-Wall' to the KBUILD_CFLAGS so it looks like

```
KBUILD_CFLAGS   := -w -Wall -Wundef -Wstrict-prototypes -Wno-trigraphs 
                   -fno-strict-aliasing -fno-common 
                   -Werror-implicit-function-declaration 
                   -Wno-format-security 
                   -std=gnu89
``` 
You can get the current kernel configuration from your running kernel using the following commands

```bash
$ cat /proc/config.gz | gunzip > running.config 
```

You should copy that to your KERNEL_OUT folder to make that the current config for the build

```bash
$ cp running.config KERNEL_OUT/.config 
```

And then customize from there with Make option 'menuconfig' before making the kernel

```bash
$ make O=../KERNEL_OUT -C kernel-3.18 menuconfig -j8
$ make O=../KERNEL_OUT -C kernel-3.18 -j8
```

If you are doing this from a kernel that was originally cross-compiled you will need to go into 'General Setup->Cross-compiler tool prefix' and delete the string 'aarch64-linux-android-4.9/bin/aarch64-linux-android-'. Suggest that is the only change you make initially as this should build and help you confirm you have all the build dependencies. Errors thrown will help you identify which libs/dependencies you need to install.


## Creating bootable image
Gemini PDA bootloader requires kernel to be in Android Boot Image format, which includes kernel itself, ramdisk and parameters/cmdline in single file which is then flashed onto boot/boot2/boot3 partition.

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
