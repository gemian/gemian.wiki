# Cosmo - UBPorts

It can be useful to have other OS's installed at the same time, especially if you break something whilst experimenting with other things. From within UBPorts the Gemian install is mounted as /userdata for easy access.

UBPorts are currently making 'flashable' builds of an image that can share the same partition as the Gemian install.

## Download
Download the most recent build named 'flashable' from the community ports:
[UBPorts Builds](https://gitlab.com/ubports/community-ports/android9/planet-cosmocom/planet-cosmocom/-/jobs)

Unpack the downloaded file, you'll get boot and rootfs images.

## RootFS
Move the rootfs to /ubuntu.img within your gemian install.
```
sudo mv out/rootfs.img /ubuntu.img
```
## Kernel
Rename a spare boot partition so it'll be easy to see in your boot list (assuming you'd picked EMPTY_NORMAL_BOOT_3 (41) when installing DEBIAN_KDE(Gemian), then rename EMPTY_NORMAL_BOOT_4 (42):
```
sudo parted /dev/block/mmcblk0 name 42 UBPORTS
```

Install the ubuntu kernel image to that newly named partition:
```
sudo dd if=out/boot.img of=/dev/disk/by-partlabel/UBPORTS
```