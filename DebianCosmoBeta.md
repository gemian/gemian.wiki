Bugs that would be good to fix:

* Change the default user from gemini to either gemian (we are keeping the project name), or cosmo (keep with device name) - [Fixed](https://github.com/gemian/gemian-debos-recipes/commit/4ec3b61eb076dfc07f1bda89f70a84ecb7464140)
* Have to tap tiny 'ok' button between login and getting to the session - Pick plasma as session to avoid
* Repository certification - On gemini we had a signed repo and included the keys in the default install, the new repo is lacking this
* The _apt user has to be removed
* The automatically set time came up as 14th Feb 2019 when it was in fact 22nd Feb 2020 - It has to manually set correctly before apt will work - even installing ntp and selecting the right timezone fails to get it to work automatically
* The adding of the selected boot partition to the cmdline appears to be duplicated along with the verified boot state: (androidboot.verifiedbootstate=green androidboot.bootpartition=DEBIAN_KDE androidboot.verifiedbootstate=green androidboot.bootpartition=DEBIAN_KDE)
* Self building of kernels on the device fails due to binfmt support not being in the kernel and one of the kernel build steps being a x86 binary.
* Kernel modules are not working yet
* Released kernel sources are lacking wifi drivers, need to figure out how to re-include them

## General Config

### Locales

Locales are not installed so needs installing:
```
sudo apt-get install locales
sudo dpkg-reconfigure locales
```
You'll want to pick your language choice.UTF8 rather than the other options, eg en_GB.UTF-8.
