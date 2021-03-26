Many interesting bits of hardware are included inside the device, this page is for documenting any interesting snippets of info about them, links to data-sheets etc.

| Device | CPU | GPU |
| ------ | --- | --- |
| Gemini | MT6797 (X25/27) | Mali T880 MP4 (Midgard) |
| Cosmo | MT6771 (P70) | Mali G72 MP3 (Bifrost) |
| Astro | MT6873 (Dimensity 800) | Mali G57 MC4 (Valhall) |

For an overview of the chip 96 boards has a spec for X20 which is similar: [MT6797_Functional_Specification_V1_0.pdf](https://www.96boards.org/documentation/consumer/mediatekx20/additional-docs/docs/MT6797_Functional_Specification_V1_0.pdf), [MT6797_Register_Table_Part_1.pdf](https://www.96boards.org/documentation/consumer/mediatekx20/additional-docs/docs/MT6797_Register_Table_Part_1.pdf), [MT6797_Register_Table_Part_2.pdf](https://www.96boards.org/documentation/consumer/mediatekx20/additional-docs/docs/MT6797_Register_Table_Part_2.pdf), [MediaTekX20_Schematics_v2.0.pdf](https://github.com/96boards/documentation/raw/master/consumer/mediatekx20/hardware-docs/MediaTekX20_Schematics_v2.0.pdf)

# i2c bus
Hardware attached to the i2c bus can be easily listed as follows: 
```
cat /sys/class/i2c-adapter/i2c-*/*/name
```

This gives:

| Gemini PDA  | Cosmo Communicator |
| ------------- | ------------- |
| fusb301a | fusb301a |
| speaker_amp |  |
| rt9466 |  |
| strobe_main |  |
| sw_charger |  |
| buck_boost |  |
| fusb301 | usb_type_c |
| msensor_mmc3530 | msensor |
| i2c_lcd_bias |  |
| alsps | alsps |
| humidity |  |
| gsensor_bmi160 |  |
| gyro_bmi160 |  |
| gsensor |  |
| gyro |  |
| barometer | barometer |
| camera_main | camera_main |
| camera_main_af | camera_main_af |
| camera_sub_af |  |
| aw9120_led |  |
| camera_sub | camera_sub |
| sii9022_hdmi | sii9022_hdmi |
| siiedid | siiedid |
| solomon_touch | solomon_touch |
| cap_touch | cap_touch |
| nfc | nfc |
| aw9523_key | aw9523_key |
| | aw9524_key |
| vproc_buck |  |
| rt5735-regulator | subpmic_pmu |
| vgpu_buck |  |
| camera_main_hw | camera_main_two |
| | camera_main_two_eep |
| | ccu_sensor_i2c_main |
| | ccu_sensor_i2c_sub_ |
| | camera_main_two_af |
| | camera_main_eeprom |
| | camera_sub_eeprom |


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
