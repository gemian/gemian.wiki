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

### Removing costly journaling to disk

The journalctl command will list contents of the systemd journal, if the path /var/log/journal exists the will be persistant across reboots, however if you remove it then only this boots logs will be stored in ram. Saving on disk writes.
```
sudo rm -rf /var/log/journal/
```
