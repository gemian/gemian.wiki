# Cosmo

Official [Linux For Cosmo Guide](https://support.planetcom.co.uk/index.php/Linux_for_Cosmo)

# Gemini

Official [Android Flashing Guide](http://support.planetcom.co.uk/index.php/Android_Flashing_Guide) , [Linux Flashing Guide](http://support.planetcom.co.uk/index.php/Linux_Flashing_Guide) 

The Official [PartitionTool](http://support.planetcom.co.uk/download/partitionTool.html) lets you choose any ratio you like, and select whether Linux or Android are the default boot options.

Note: If you pick to swap the default boot to Linux then its boot partition will be write protected and so you won't be able to easily update your kernels. That is unless we change the boot loader to permit updates to the kernel. Also the linux flash tool does let you 'Download' to single partitions to apply kernel updates without disturbing the rest of the system.

## Historic info

The original scatter file gives you a roughly 31:24:3 Debian:AndroidUserData:AndroidSys split.

Here are some alternative ratios targetting the 6th March to 11th May dual boot DebianTP, these won't work with the the later release, you should use the above Partition Tool (or rename the debian.img to linux.img file name in the scatter file)  
File names are roughly Debian_AndroidUserData sizes:
* [Gemini_Debian_TP_15_40_Scatter](http://gemian.thinkglobally.org/Gemini_Debian_TP_15_40_Scatter.txt) - Small Linux
* [Gemini_Debian_TP_20_35_Scatter](http://gemian.thinkglobally.org/Gemini_Debian_TP_20_35_Scatter.txt)
* [Gemini_Debian_TP_30_25_Scatter](http://gemian.thinkglobally.org/Gemini_Debian_TP_30_25_Scatter.txt) - Roughly Evens (similar to original)
* [Gemini_Debian_TP_40_15_Scatter](http://gemian.thinkglobally.org/Gemini_Debian_TP_40_15_Scatter.txt)
* [Gemini_Debian_TP_45_10_Scatter](http://gemian.thinkglobally.org/Gemini_Debian_TP_45_10_Scatter.txt) - Small Android
* [Gemini_Debian_TP_50_05_Scatter](http://gemian.thinkglobally.org/Gemini_Debian_TP_50_05_Scatter.txt) - Tiny Android

## Firmware backup

To take a full backup that can then be flashed with the FlashTool:

* Before doing anything else, backup your NVRAM using the official method just in case this goes horribly wrong
* Get latest SP Flash Tool: https://forum.hovatek.com/thread-13970.html
* Select the scatter file from any Gemini firmware release
* Go to Readback, and read back 0 to 0x40000 of EMMC_BOOT_1 to ROM_0 and 0 to 0xE8F800000 of EMMC_USER to ROM_1. This process takes approx an hour. Note these values are from a Wifi-only Gemini and may differ - for ROM_0 see your scatter file and for ROM_1 follow https://forum.hovatek.com/thread-22701.html
* Get WwR_MTK: https://forum.hovatek.com/thread-21969.html
* Continue from step 19 of https://forum.hovatek.com/thread-21970.html

## Other useful tools

Wwr_MTK - useful for backing up and analyzing your ROM. You can use this tool and tutorial to dump your ROM and back up your Linux image once you get it the way you want it.

```
Wwr_MTK is a tool used for splitting ROM dumps made using SP flash tool and also to generate scatter file. It is an easily be referred to as an alternative tool to MTK droid tool for newer MTK chipsets.
```

* [Downloads](https://forum.hovatek.com/thread-21969.html) Wwr_MTK Tools versions
* [Tutorial](https://forum.hovatek.com/thread-21970.html) How to backup a Mediatek Android Phone's Firmware using Wwr_MTK and SP flash tool
