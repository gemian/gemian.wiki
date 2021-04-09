# Install a second Gemian to an LVM partition on an SD card

**Note: SD Cards don't seem to like running an OS** I've found that my test SD card that's not been used that much is now toasted in terms of running out of wear and so is read-only. We really need some wear levelling before this is realistic.

**Note: This dosn't work** as MMC1 is only noticed at 6.5 into the boot whereas the initramfs does its scan at 2.3 so we need to find out whats different on the Cosmo to the Gemini where mmc0(1.7), mmc1(2.1), local-premount (2.7)

These instructions are to enable installing a second Gemian installation on an SD card, and have been tested from a first Gemian install, though should also be applicable from an UBPorts or Sailfish primary install except you'll need to get a friend to create the kernel (boot partition) image for you.

Clean out the SD-Card and repartition with one Linux LVM partition:
```
sudo fdisk /dev/mmcblk1
```

Delete and create/modify type to Linux LVM partition (8e MBR or 31 GPT)

# LVM Config
For more complicated requirements see also [Debian LVM](https://wiki.debian.org/LVM)

## Physical Volumes (PV)

### Create a PV

Declare the SD-Card as a physical volume available for the LVM: 
```
sudo pvcreate /dev/mmcblk1p1
```

## Volume Groups (VG)

Create a volume group of physical volume:
```
sudo vgcreate planetlinux /dev/mmcblk1p1
```

Check list of volume groups:
```
sudo vgdisplay
```

# Logical Volumes (LV)

Create an LV
```
sudo lvcreate -n gemian -L 6g planetlinux
```

Check list of logical volumes:
```
sudo lvdisplay
```

Format the logical volume with a filesystem (ext4) - probably don't need this when dd'ing a gemian rootfs that will include all the filesystem bits and bobs.
```
sudo mkfs.ext4 /dev/planetlinux/gemian
```

# Gemian Install

## Root fs
Copy the root filesystem image over the logical volume:
```
sudo dd if=gemian-cosmocom-kde-plasma.img of=/dev/planetlinux/gemian
```

## Kernel
Create a new kernel image that will select the gemian LV on the planetlinux VG:
### Cosmo
The initramfs supplied ramdisk will already check for planetlinux VG's so we only need to specify the root LV:
```
mkbootimg --kernel "/usr/share/kernel/Image.gz-dtb" --ramdisk "/usr/share/kernel/initrd.img-gemini.cpio.gz" --base 0x40080000 --second_offset 0x00e80000 --cmdline "bootopt=64S3,32N2,64N2 log_buf_len=4M root_lv=gemian" --kernel_offset 0x00000000 --ramdisk_offset 0x14f80000 --tags_offset 0x13f80000 --pagesize 2048 -o "linux-boot-lvm-gemian.img"
```
Follow the [experimental kernel instructions](https://github.com/gemian/gemian/wiki/Debugging#working-on-experimental-kernels) to renamve and flash your just created image, this assumes current standard Cosmo partitioning and that EMPTY_NORMAL_BOOT_4 is still available:
```
sudo parted /dev/block/mmcblk0 name 42 GEMIAN-SD
sudo dd if=linux-boot-lvm-gemian.img of=/dev/disk/by-partlabel/GEMIAN-SD
```

**Note: This dosn't work** as MMC1 is only noticed at 6.5 into the boot whereas the initramfs does its scan at 2.3 so we need to find out whats different on the Cosmo to the Gemini where mmc0(1.7), mmc1(2.1), local-premount (2.7)
