# Android LXC
The structure of the gemian system is such that you have a kernel built with the MediaTek android device drivers, making use of the vendor libs and either patched upstream or generic system libs running in an lxc container. Then finally there is a within gemian wrapper outside of lxc to allow access to the more interesting parts of the hardware.

This image is installed/updated with the use of the [gemian-system](https://github.com/gemian/gemian-system) package.

## Gemini PDA

Built from private branch.

## Cosmo Communicator

Upstream sources have stabilised the vendor interface for each Android release so we can now use Halium 9. See 
UBPorts notes: https://github.com/ubports/porting-notes/wiki/Halium-9 + https://github.com/ubports/porting-notes/wiki/Generic-system-image-(GSI)

The work to create this image is mostly done by Nikita for UBPorts on the Cosmo. Initially we are just nabbing their built images: https://ci.ubports.com/job/UBportsCommunityPortsJenkinsCI/job/ubports%252Fcommunity-ports%252Fjenkins-ci%252Fgeneric_arm64/job/main/ which we repackage and checksum for use by our gemian-system package.

Currently built from [UBPorts build script](https://gitlab.com/ubports/community-ports/jenkins-ci/halium-build-tools/-/blob/main/build.sh) part of UBPorts [halium-build-tools](https://gitlab.com/ubports/community-ports/jenkins-ci/halium-build-tools#halium-build-tools-for-jenkins)

The android lxc configuration is done by the [lxc-android](https://github.com/gemian/lxc-android) package.

Note: DEBIAN_KDE Cosmo releases 1-3 used custom builds of a subset of the needed system image files in the now/soon to be orphaned [droid-hal-cosmopda-bin](https://github.com/gemian/droid-hal-cosmopda-bin) these were not run in a container.

## Updates

Updates should be possible with the usual apt update/upgrade process. Unfortunately the planned upgrade from droid-hal-cosmopda-bin to lxc-android this did not work out. The removal of the bin also removes WiFi & Display support. We also ended up with a re-built droid-hal-cosmopda-bin on the build server that would break anyone not upgrading so we decided upon a one time rename of the apt repo to avoid people upgrading by accident. So everyone can do clean install where we have the whole stack working on the new base. There have also been various changes to the standard group memberships and permissions etc so if you were to try to upgrade from your current install you'd have needed to apply those changes too.

## Android components required

Various things only work via the Halium bridging (through a mini lxc contained android to things on the vendor partition). We generally follow the [Sailfish Architecture](https://sailfishos.org/wiki/Architecture) as do UBPorts etc.

### Battery charging

This was unexpected, battery charging only operates when '/vendor/bin/fuelgauged' is running.

### Bluetooth

We run bluebinder to link:
 * Bluez5 <> kernel VHCI <> [bluebinder](https://github.com/gemian/bluebinder) <> [libgbinder](https://github.com/gemian/libgbinder) <> Vendor HAL: android.hardware.bluetooth

### Camera

We branch gst-droid+nemo-gst-interfaces+gst-plugins-bad1.0 as the following chain of parts:
 * [gst-droid](https://github.com/gemian/gst-droid)+[nemo-gst-interfaces](https://github.com/gemian/nemo-gst-interfaces)+[gst-plugins-bad1.0](https://github.com/gemian/gst-plugins-bad1.0) <> [libhybris](https://github.com/gemian/libhybris) <> [droidmedia](https://github.com/gemian/droidmedia) <> Android BSP libbinder <> minimedia/minisf <> Vendor HAL 