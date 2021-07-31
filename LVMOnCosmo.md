# Installing to LVM partitions

A modified recovery/lk may at some point be available. Before this is released you can have regular rootfs's on [LVMCosmoOnSDCard](LVMCosmoOnSDCard) however it doesn't solve the limit in the number of boot partitions.

## Recovery - custom os installers

The Recovery console scans the sdcard folder 'cosmo-customos-installer' for shell files and extracts some variables to offer the user relevant options and configure things in advance of passing to the installer scripts to do the install.

Scanned variables:
* INSTALLER_TITLE - this is listed in recovery menu as a selectable option
* INSTALL_NAME - this is used as the name of the root LVM partition name and the end of the lvm boot partition name if the user picks to boot from lvm.
* LINUX_ROOTFS_SIZE_GB - this the integer number of GB's to allocate to the new root logical volume for LVM based installs.

## Custom installers with LVM support

Straight partition based installers should still be named *_auto.sh, new lvm based installers should be named *_auto_lvm.sh. There have been no intentional backwards compatibility issues added so an installer can happily contain LVM and non-LVM installers without causing problems for users who've yet to update to the new recovery, or users who have but want to stick to a single regular partition based installs. However if you want to run multiple 3rd party OS that expect a regular partition (ie not yet LVM aware) then you'll be stuck keeping with .stowaways or each over writing previous installs.

Updated custom installers will need boot images for both regular partitions and lvm partitions with the name of the root lv embedded within the image in the usual way to ensure the mounting of the relevant logical volume. This should match the INSTALL_NAME variable as defined in your installer script.

Partition installer will contain lines such as:
```
execute "$DD if=$MBF/linux-cosmo-boot.img of=$BOOT_PARTITION$1 bs=1m"
execute "$PARTED /dev/block/mmcblk0 name $1 $INSTALL_NAME"
execute "$DD if=$MBF/cosmo-$INSTALL_NAME.img of=$LINUX_ROOTFS bs=1m"
```

LVM installer will contain equivalent lines such as:
```
if [ "$1" -eq "LVM" ]
then
execute "$DD if=$MBF/linux-boot-lvm-$INSTALL_NAME.img of=$BOOT_PARTITION_LVM bs=1m"
else
execute "$DD if=$MBF/linux-boot-lvm-$INSTALL_NAME.img of=$BOOT_PARTITION$1 bs=1m"
# Rename boot partition to specific OS
execute "$PARTED /dev/block/mmcblk0 name $1 $INSTALL_NAME"
fi
execute "$DD if=$MBF/cosmo-$INSTALL_NAME.img of=$LINUX_ROOTFS bs=1m"
```
Note: passing of either a partition number or LVM to indicate user selected boot option.


***


# Useful info discovered whilst creating the above changes

Compile a static copy of lvm into the recovery image.

Modify the sepolicy to a permit all the things lvm needs to do. See also [Android SELinux](https://source.android.com/security/selinux/validate).

Collect the denied alerts after attempting the lvm action from the recovery menu:
```
adb root
adb pull /sys/fs/selinux/policy
adb shell
# dmesg | grep avc
```

Copy the output to a file and then pipe it to the tool within the android source
cat /tmp/dmesg.txt | ./external/selinux/prebuilts/bin/audit2allow -p policy

This gives a list of policy changes that need to be added to system/sepolicy/public/recovery.te and its mirror file needs to be identical system/sepolicy/prebuilds/api/28/public/recovery.te

Some required policies needed some opening up of the neverallows in bootstat.te, domain.te and netd.te:
```
-neverallow { bootanim recovery } last_boot_reason_prop:file r_file_perms;
+neverallow { bootanim } last_boot_reason_prop:file r_file_perms;

neverallow {
   domain
   -kernel
   -init
+  -recovery
   -ueventd
   -vold
 } self:global_capability_class_set mknod;

-neverallow * *:{ blk_file chr_file } rename;
+neverallow { domain -recovery } *:{ blk_file chr_file } rename;

-neverallow domain device:chr_file { open read write };
+neverallow {
+    domain
+    -recovery
+} device:chr_file { open read write };
+

-neverallow { domain -init -system_server -dumpstate } firstboot_prop:file r_file_perms;
+neverallow { domain -init -system_server -dumpstate -recovery } firstboot_prop:file { r_file_perms };

-neverallow { domain -netd -init -dumpstate } netd_stable_secret_prop:file r_file_perms;
+neverallow { domain -netd -init -dumpstate -recovery } netd_stable_secret_prop:file r_file_perms;

```


