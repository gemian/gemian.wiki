# Updating the Cosmo Cover Display (codi)

You can just run the command to see what you have installed:
```
$ codi-update
```
Which will output something along the lines of:
```
Current CODI versions: V1.1.1.16 R1.1.1.14 0 1
Newest Server Version: 1.1.1.16
Matching Resource Server Version: 1.1.1.14
Your all up to date - no new firmware
```
If your all up-to date.

Or something like this if your not:
```
Current CODI versions: V1.1.1.15 R1.1.1.14 0 1
Newest Server Version: 1.1.1.16
Newer version available, please download and flash as desired, suggest resources first
R: http://p2w.pripla.com/stm32flash/V1.1.1.14/Cosmo_resource-stem_resource_1_1_1_14.bin
F: http://p2w.pripla.com/stm32flash/V1.1.1.16/Cosmo_firmware-stem_ospi2_1_1_1_16.bin
```
For this example the latest server versions are V1.1.1.16 for the main firmware and V1.1.1.14 for the Resources. The installed versions were V1.1.1.15 for the main firmware and R1.1.1.14 for the resources. So only the main firmware needs updating.

You can then 'wget' or similarly download the v16 firmware, disconnect your wifi and flash it:
```
$ codi-update Cosmo_firmware-stem_ospi2_1_1_1_16.bin
```

If you find it fails, eg:
```
Sending: Cosmo_firmware-stem_ospi2_1_1_1_16.bin
Expect a few errors at 0% as the CoDi is erasing the flash, ~3 fw, ~15 res
 |█████████████████████---------------------------------------------| 33.0% E:0
Send completed: False
Finished
```

You can then try the slow mode which is more reliable but much slower (main firmware 1.2M = 12mins):

```
$ codi-update -s Cosmo_firmware-stem_ospi2_1_1_1_16.bin
```
Which should complete with completed: True
```
Sending: Cosmo_firmware-stem_ospi2_1_1_1_16.bin
Expect a few errors at 0% as the CoDi is erasing the flash, ~3 fw, ~15 res
 |█████████████████████████████████████████████████████████████████-| 100.0% E:0
Send completed: True
Finished
```

You need to logout and in again for it to restart the codi-server correctly. Though sometimes codi gets wedged and it takes a reboot.