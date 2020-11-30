Bugs that would be good to fix:

* The adding of the selected boot partition to the cmdline appears to be duplicated along with the verified boot state: (androidboot.verifiedbootstate=green androidboot.bootpartition=DEBIAN_KDE androidboot.verifiedbootstate=green androidboot.bootpartition=DEBIAN_KDE)
* Self building of kernels on the device fails due to binfmt support not being in the kernel and one of the kernel build steps being a x86 binary.
* Kernel modules are not working yet

## General Config

### Locales

Locales are not installed so needs installing:
```
sudo apt-get install locales
sudo dpkg-reconfigure locales
```
You'll want to pick your language choice.UTF8 rather than the other options, eg en_GB.UTF-8.
