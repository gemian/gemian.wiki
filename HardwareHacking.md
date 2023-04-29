Many interesting bits of hardware are included inside the device, this page is for documenting any interesting snippets of info about them, links to data-sheets etc.

| Device | CPU | GPU | Screen |
| ------ | --- | --- | --- |
| Gemini | MT6797 (X25/27) | Mali T880 MP4 (Midgard) | 2160 x 1080 (rectangular corners) |
| Cosmo | MT6771 (P70) | Mali G72 MP3 (Bifrost) | 2160 x 1080 (small rounded corners) |
| Astro | MT6873 (Dimensity 800) | Mali G57 MC4 (Valhall) | 2340 x 1080 (rounded corners) |

For an overview of the chip 96 boards has a spec for X20 which is similar: [MT6797_Functional_Specification_V1_0.pdf](https://www.96boards.org/documentation/consumer/mediatekx20/additional-docs/docs/MT6797_Functional_Specification_V1_0.pdf), [MT6797_Register_Table_Part_1.pdf](https://www.96boards.org/documentation/consumer/mediatekx20/additional-docs/docs/MT6797_Register_Table_Part_1.pdf), [MT6797_Register_Table_Part_2.pdf](https://www.96boards.org/documentation/consumer/mediatekx20/additional-docs/docs/MT6797_Register_Table_Part_2.pdf), [MediaTekX20_Schematics_v2.0.pdf](https://github.com/96boards/documentation/raw/master/consumer/mediatekx20/hardware-docs/MediaTekX20_Schematics_v2.0.pdf)

# i2c bus
Hardware attached to the i2c bus can be easily listed as follows: 
```
cat /sys/class/i2c-adapter/i2c-*/*/name
```

This gives:

| Gemini PDA  | Cosmo Communicator | Astro Slide |
| ------------- | ------------- | ------------- |
| fusb301a | fusb301a | fusb301a |
| speaker_amp |  | speaker_amp |
| rt9466 |  |  |
| strobe_main |  |  |
| sw_charger |  |  |
| buck_boost |  |  |
| fusb301 | usb_type_c | usb_type_c |
| msensor_mmc3530 | msensor |  |
| i2c_lcd_bias |  | i2c_lcd_bias |
| alsps | alsps |  |
| humidity |  |  |
| gsensor_bmi160 |  |  |
| gyro_bmi160 |  |  |
| gsensor |  |  |
| gyro |  |  |
| barometer | barometer |  |
| camera_main | camera_main | camera_main |
| camera_main_af | camera_main_af | camera_main_af |
| camera_sub_af |  |  |
| aw9120_led |  |  |
| camera_sub | camera_sub | camera_sub |
| sii9022_hdmi | sii9022_hdmi | sii9022_hdmi |
| siiedid | siiedid | siiedid |
| solomon_touch | solomon_touch |  |
| cap_touch | cap_touch | cap_touch |
| nfc | nfc |  |
| aw9523_key | aw9523_key | aw9523_key |
| | aw9524_key |  |
| vproc_buck |  |  |
| rt5735-regulator | subpmic_pmu | subpmic_pmu |
| vgpu_buck |  |  |
| camera_main_hw | camera_main_two | camera_main_two |
| | camera_main_two_eep | |
| | ccu_sensor_i2c_main | |
| | ccu_sensor_i2c_sub_ | |
| | camera_main_two_af | |
| | camera_main_eeprom | camera_eeprom|
| | camera_sub_eeprom | |
| | | gt9897 |
| | | subpmic |
| | | subpmic_ldo |
| | | pn544 |
| | | lt8912 |

## aw9120_led
This is the led controller, we now have good access to this hardware see [LEDs](LEDs)

## aw9523_key
This uses a gpio controller from AWINIC to drive the keyboard circuits, see the [datasheet](https://www.alldatasheet.com/datasheet-pdf/pdf/1148542/AWINIC/AW9523B.html)

## sii9022_hdmi
This is a HDMI transmitter chip, see the [datasheet](https://www.semiconductorstore.com/pdf/newsite/siliconimage/SiI9022a_pb.pdf).

## *_bmi160 (possibly also LSM6DS3)
This is the accelerometer and gyroscope, see the [datasheet BMI160](https://www.mouser.com/ds/2/783/BST-BMI160-DS000-07-786474.pdf) and [datasheet LSM6DS3](https://www.st.com/resource/en/datasheet/lsm6ds3.pdf)

At least the initial Gemini PDA's x25's had the BMI160's rather than the LSM6DS3's, but our kernel is built with drivers for both, indicating that the factory may consider them interchangeable chips swapping as and when at build time.

## rt5735-regulator
This is a 5A Step-Down converter, see [datasheet](https://www.richtek.com/assets/product_file/RT5735/DS5735-00.pdf). TODO: find out what this is used for in the device?

## rt9466
This is a 5A Li-Ion battery charger, see [datasheet](https://www.richtek.com/assets/product_file/RT9466/DS9466-01.pdf)

# I2S/SPI Bus

## PMIC
### Gemini
#### MT6351

This is a multifunction chip with PMIC, RTC, Audio and Vibrator

### Cosmo
#### MT6370

This is a multifunction chip with PMIC, Charging and Camera Flash light

#### MT6358

Battery monitoring, RTC

### Haptic feedback (vibrator)

Access the kernel module directly with a number of milliseconds to vibrate for (0 will clear any remaining time, value will be capped to 15000 as the max):
```
echo 100 | sudo tee --append /sys/class/timed_output/vibrator/enable
```

# Proprietary/GPIO connections

## MT6631
This is a local connectivity RF chip
### Wifi Low power mode
Currently with WiFi enabled the battery life is unacceptably low, mainly due to continual reconnection of WiFi whilst the device is supposed to be sleeping. This is something we need to work on, some MediaTek info to follow:

https://en.forum.labs.mediatek.com/t/lowest-power-wifi-configuration-mt7697/2436

https://docs.labs.mediatek.com/resource/mt7687-mt7697/en/tutorials/low-power-mode-and-power-measurement#LowPowerModeandPowermeasurement-Concept

## MT6176
This is the cellular RF chip

# Misc
## Screen backlight
Usually you control this with fn+b or fn+n, but for debugging it can be useful to directly check or set the value:
```
cat /sys/class/leds/lcd-backlight/brightness
echo 150 > /sys/class/leds/lcd-backlight/brightness
```

# Cosmo - MT6771 (P70)

Some hardware feature flags from the cpu:

## ID_AA64MMFR0_EL1: 0x1122

| Name | bits | value | meaning |
| ------ | --- | --- | --- |
| ECV | [63:60] | 0b0000 | Enhanced Counter Virtualization is not implemented |
| FGT | [59:56] | 0b0000 | The fine-grained trap controls are not implemented |
| ExS | [47:44] | 0b0000 | All exception entries and exits are context synchronization events |
| TGran4_2 | [43:40] | 0b0000 | Support for 4KB granule at stage 2 is identified in the ID_AA64MMFR0_EL1.TGran4 field |
| TGran64_2 | [39:36] | 0b0000 | Support for 64KB granule at stage 2 is identified in the ID_AA64MMFR0_EL1.TGran64 field |
| TGran16_2 | [35:32] | 0b0000 | Support for 16KB granule at stage 2 is identified in the ID_AA64MMFR0_EL1.TGran16 field |
| TGran4 | [31:28] | 0b0000 | 4KB granule supported |
| TGran64 | [27:24] | 0b0000 | 64KB granule supported |
| TGran16 | [23:20] | 0b0000 | 16KB granule not supported |
| BigEndEL0 | [19:16] | 0b0000 | No mixed-endian support at EL0. The SCTLR_EL1.E0E bit has a fixed value |
| SNSMem | [15:12] | 0b0001 | Does support a distinction between Secure and Non-secure Memory |
| BigEnd | [11:8] | 0b0001 | Mixed-endian support. The 'SCTLR_ELx'.EE and SCTLR_EL1.E0E bits can be configured |
| ASIDBits | [7:4] | 0b0010 | 16 bits |
| PARange | [3:0] | 0b0010 | 40 bits, 1TB |


## ID_AA64MMFR1_EL1: 0x0

| Name | bits | value | meaning |
| ------ | --- | --- | --- |
| nTLBPA | [51:48] | 0b0000 | The intermediate caching of translation table walks might include non-coherent caches of previous... |
| AFP | [47:44] | 0b0000 | The FPCR.{AH, FIZ, NEP} fields are not supported |
| HCX | [43:40] | 0b0000 | HCRX_EL2 and its associated EL3 trap are not supported |
| ETS | [39:36] | 0b0000 | Enhanced Translation Synchronization is not supported |
| TWED | [35:32] | 0b0000 | Configurable delayed trapping of WFE is not supported.
| XNX | [31:28] | 0b0000 | Distinction between EL0 and EL1 execute-never control at stage 2 not supported |
| SpecSEI | [27:24] | 0b0000 | The PE never generates an SError interrupt due to an External abort on a speculative read |
| PAN | [23:20] | 0b0000 | PAN not supported |
| LO | [19:16] | 0b0000 | LORegions not supported |
| HPDS | [15:12] | 0b0000 | Disabling of hierarchical controls not supported |
| VH | [11:8] | 0b0000 | Virtualization Host Extensions not supported |
| VMIDBits | [7:4] | 0b0000 |  8 bits |
| HAFDBS | [3:0] | 0b0000 | Hardware update of the Access flag and dirty state are not supported |

# Astro - MT6873 (Dimensity 800)

Some hardware feature flags from the cpu:

## ID_AA64MMFR0_EL1: 0x101122

| Name | bits | value | meaning |
| ------ | --- | --- | --- |
| ECV | [63:60] | 0b0000 | Enhanced Counter Virtualization is not implemented |
| FGT | [59:56] | 0b0000 | The fine-grained trap controls are not implemented |
| ExS | [47:44] | 0b0000 | All exception entries and exits are context synchronization events |
| TGran4_2 | [43:40] | 0b0000 | Support for 4KB granule at stage 2 is identified in the ID_AA64MMFR0_EL1.TGran4 field |
| TGran64_2 | [39:36] | 0b0000 | Support for 64KB granule at stage 2 is identified in the ID_AA64MMFR0_EL1.TGran64 field |
| TGran16_2 | [35:32] | 0b0000 | Support for 16KB granule at stage 2 is identified in the ID_AA64MMFR0_EL1.TGran16 field |
| TGran4 | [31:28] | 0b0000 | 4KB granule supported |
| TGran64 | [27:24] | 0b0000 | 64KB granule supported |
| TGran16 | [23:20] | 0b0001 | 16KB granule supported |
| BigEndEL0 | [19:16] | 0b0000 | No mixed-endian support at EL0. The SCTLR_EL1.E0E bit has a fixed value |
| SNSMem | [15:12] | 0b0001 | Does support a distinction between Secure and Non-secure Memory |
| BigEnd | [11:8] | 0b0001 | Mixed-endian support. The 'SCTLR_ELx'.EE and SCTLR_EL1.E0E bits can be configured |
| ASIDBits | [7:4] | 0b0010 | 16 bits |
| PARange | [3:0] | 0b0010 | 40 bits, 1TB |


## ID_AA64MMFR1_EL1: 0x10212122

| Name | bits | value | meaning |
| ------ | --- | --- | --- |
| nTLBPA | [51:48] | 0b0000 | The intermediate caching of translation table walks might include non-coherent caches of previous... |
| AFP | [47:44] | 0b0000 | The FPCR.{AH, FIZ, NEP} fields are not supported |
| HCX | [43:40] | 0b0000 | HCRX_EL2 and its associated EL3 trap are not supported |
| ETS | [39:36] | 0b0000 | Enhanced Translation Synchronization is not supported |
| TWED | [35:32] | 0b0000 | Configurable delayed trapping of WFE is not supported.
| XNX | [31:28] | 0b0001 | Distinction between EL0 and EL1 execute-never control at stage 2 supported |
| SpecSEI | [27:24] | 0b0000 | The PE never generates an SError interrupt due to an External abort on a speculative read |
| PAN | [23:20] | 0b0010 | PAN supported and AT S1E1RP and AT S1E1WP instructions supported |
| LO | [19:16] | 0b0001 | LORegions supported |
| HPDS | [15:12] | 0b0010 | Disabling of hierarchical controls supported with the TCR_EL1.{HPD1, HPD0}, TCR_EL2.HPD or TCR_EL2.{HPD1, HPD0}, and TCR_EL3.HPD bits, and adds possible hardware allocation of bits[62:59] of the translation table descriptors from the final lookup level for IMPLEMENTATION DEFINED use |
| VH | [11:8] | 0b0001 | Virtualization Host Extensions supported |
| VMIDBits | [7:4] | 0b0010 |  16 bits |
| HAFDBS | [3:0] | 0b0010 | Hardware update of both the Access flag and dirty state is supported |
