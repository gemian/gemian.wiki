# Reporting bugs in Gemian

Given the myriad of things that can be done to a Debian install we are primarily interested in bugs related to a single line through to a usable system. We may offer suggestions or advice but given the amount of work to get a single desktop environment talking to all the non-standard hardware and Android style kernel removing or adding non-compatible component parts is to be discouraged, though you may only find out after trying and have to reinstall back to a known good working base.

## Android Release
You can check your upstream Android release from the vendor partition:
```
$ grep AEON_BUILD_DISPLAY_ID /vendor/data/misc/ProjectConfig.mk
```
The Linux Debian firmware v4 (April 2021) expects:
```
AEON_BUILD_DISPLAY_ID = Cosmo-9.0-Planet-02032021-V25
```
## Cover Display Version
The cover display (codi) can be checked by running:
```
$ codi-update
```
The Linux Debian firmware v4 (April 2021) expects:
```
Current CODI versions: V1.1.1.15 R1.1.1.14 0 1
```
## Raising Bugs
Once you've decided the bug is worth reporting, please add the issue here: https://github.com/gemian/gemian/issues

Please let us know what you've installed particularly if swapping desktop environments, screen savers or random changes to the settings contained in your home folder, which could include values from previous installs if you restore a backup wholescale rather than with intelligent picking of relevant settings. If we cannot reproduce your the experience of your bug we less likely to be able to help fix it.