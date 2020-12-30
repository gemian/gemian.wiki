# Android LXC
The structure of the gemian system is such that you have a kernel built with the MediaTek android device drivers, making use of the vendor libs and either patched upstream or generic system libs running in an lxc container. Then finally there is a within gemian wrapper outside of lxc to allow access to the more interesting parts of the hardware.

This image is installed/updated with the use of the [gemian-system](https://github.com/gemian/gemian-system) package.

## Gemini PDA

Built from private branch.

## Cosmo Communicator

Upstream sources have stabilised the vendor interface for each Android release so we can now use Halium 9. See 
UBPorts notes: https://github.com/ubports/porting-notes/wiki/Halium-9 + https://github.com/ubports/porting-notes/wiki/Generic-system-image-(GSI)

The work to create this image is mostly done by Nikita for UBPorts on the Cosmo. Initially we are just nabbing their built images: https://ci.ubports.com/job/Device%20Compatibility%20Images/job/halium-generic_arm64/ which we repackage and checksum for use by our gemian-system package.

Currently built from [Nikitas branch](https://gitlab.com/NotKit/halium-build-tools/-/raw/gsi/build.sh) of:
UBPorts [halium-build-tools](https://gitlab.com/ubports/community-ports/jenkins-ci/halium-build-tools)

The android lxc configuration is done by the [lxc-android](https://github.com/gemian/lxc-android) package.

Note: DEBIAN_KDE Cosmo releases 1-3 used custom builds of a subset of the needed system image files in the now/soon to be orphaned [droid-hal-cosmopda-bin](https://github.com/gemian/droid-hal-cosmopda-bin) these were not run in a container.

## Updates

Updates should be possible with the usual apt update/upgrade process.