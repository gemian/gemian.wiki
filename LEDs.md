# Gemini LED's

The gemini has a [AW9120](http://www.awinic.com.cn/product_nei.php?id=77) to control the information LED's, it has 20 led controller outputs that are programmable to have looping patterns with fades etc. The twenty outputs are grouped into 3's for the R+G+B's for the block of 5 in the middle of the cover, and the one off to the right, with the final two outputs used for the inside indicator. The power indicator is to the left and not powered by this chip.

Short term - use current driver to turn on/off LED's to indicate Caps Lock and Wifi/BT/GPRS.

Longer term task - improve driver to expose full power of the controller, with close to zero core CPU required for transitions and updates.

## Manual LED control

You can manually set the LEDs from the command line.

Main Set of LED's on the 20 output aw9120, grouped as RGB, 1-5 (block), 6 - opposite end to power LED, 7 - inside only red and blue:
```
echo 1 0 1 0 > /proc/aw9120_operation
echo 4 0 0 2 > /proc/aw9120_operation
echo 7 0 2 > /proc/aw9120_operation
```
Format LED# R G B, where R/G/B are 1-3 (android kernel), 1-9 ([gemian patched kernel](https://github.com/gemian/gemini-keyboard-apps/wiki/DebianTP2#update-your-kernel))

LED next to power LED:
```
echo 1 | sudo tee --append /sys/class/leds/green/brightness
echo 1 | sudo tee --append /sys/class/leds/red/brightness
```
Format 0 or 1 to turn it on/off appears to accept no level of brightness.

## Debian LED service

We have started a DBUS service that lets multiple apps/system components signal the output to be shown.

https://github.com/gemian/gemian-leds

## Possible Kernel interface improvement

MonkeyofDoom suggested copying the approach from:
https://www.kernel.org/doc/Documentation/leds/leds-lp5562.txt

## Using the PWM controller

The aw9120 chip has a PWM controller as well as the constant current controller, this means you can code more complex animations.

Unfortunately the chip only supports either an animation to max brightness or a specific PWM brightness value.

Example pulsing red led's left to right and back again animation:
```
echo 0x01 0x00 > /proc/aw9120_reg #disable

echo 0x50 0x0FFF > /proc/aw9120_reg #LEDs ON
echo 0x51 0x00FF > /proc/aw9120_reg #LEDs ON
echo 0x55 0x00 > /proc/aw9120_reg #SRAM control
echo 0x56 0x00 > /proc/aw9120_reg #SRAM control

echo 0x01 0x01 > /proc/aw9120_reg #enable

#HOLD
echo 0x53 0x00 > /proc/aw9120_reg
echo 0x54 0x00 > /proc/aw9120_reg

#LOADADDR
echo 0x7e 0x00 > /proc/aw9120_reg

#PROG
echo 0x7f 0x9F03 > /proc/aw9120_reg
echo 0x7f 0xBF00 > /proc/aw9120_reg

#START
echo 0x7f 0xc6ff > /proc/aw9120_reg #LED4R
echo 0x7f 0xe9ff > /proc/aw9120_reg #LED5R
echo 0x7f 0x3C10 > /proc/aw9120_reg
echo 0x7f 0xc9ff > /proc/aw9120_reg #LED5R
echo 0x7f 0xe6ff > /proc/aw9120_reg #LED4R
echo 0x7f 0x3C10 > /proc/aw9120_reg
echo 0x7f 0xc6ff > /proc/aw9120_reg #LED4R
echo 0x7f 0xe3ff > /proc/aw9120_reg #LED3R
echo 0x7f 0x3C10 > /proc/aw9120_reg
echo 0x7f 0xc3ff > /proc/aw9120_reg #LED3R
echo 0x7f 0xecff > /proc/aw9120_reg #LED2R
echo 0x7f 0x3C10 > /proc/aw9120_reg
echo 0x7f 0xccff > /proc/aw9120_reg #LED2R
echo 0x7f 0xe0ff > /proc/aw9120_reg #LED1R
echo 0x7f 0x3C10 > /proc/aw9120_reg
echo 0x7f 0xc0ff > /proc/aw9120_reg #LED1R
echo 0x7f 0xecff > /proc/aw9120_reg #LED2R
echo 0x7f 0x3C10 > /proc/aw9120_reg
echo 0x7f 0xccff > /proc/aw9120_reg #LED2R
echo 0x7f 0xe3ff > /proc/aw9120_reg #LED3R
echo 0x7f 0x3C10 > /proc/aw9120_reg
echo 0x7f 0xc3ff > /proc/aw9120_reg #LED3R
echo 0x7f 0xe6ff > /proc/aw9120_reg #LED4R
echo 0x7f 0x3C10 > /proc/aw9120_reg
echo 0x7f 0x0002 > /proc/aw9120_reg #Jump to START, PC=2

#RUN
echo 0x5f 0x0000 > /proc/aw9120_reg
echo 0x53 0x01 > /proc/aw9120_reg
echo 0x54 0x02 > /proc/aw9120_reg
```

Example pulsing single LED rotating through R/G/B states where the brightness of each colour is more evenly matched:
```
echo 0x01 0x00 > /proc/aw9120_reg #disable

echo 0x50 0x0FFF > /proc/aw9120_reg #LEDs ON
echo 0x51 0x00FF > /proc/aw9120_reg #LEDs ON
echo 0x55 0x00 > /proc/aw9120_reg #SRAM control
echo 0x56 0x00 > /proc/aw9120_reg #SRAM control

echo 0x01 0x01 > /proc/aw9120_reg #enable

#HOLD
echo 0x53 0x00 > /proc/aw9120_reg
echo 0x54 0x00 > /proc/aw9120_reg

#LOADADDR
echo 0x7e 0x00 > /proc/aw9120_reg

#PROG
echo 0x7f 0x9F03 > /proc/aw9120_reg
echo 0x7f 0xBF00 > /proc/aw9120_reg

#START
echo 0x7f 0xafa0 > /proc/aw9120_reg #LED_6_R
echo 0x7f 0x3C20 > /proc/aw9120_reg
echo 0x7f 0xaf00 > /proc/aw9120_reg #LED_6_R
echo 0x7f 0xb050 > /proc/aw9120_reg #LED_6_G
echo 0x7f 0x3C20 > /proc/aw9120_reg
echo 0x7f 0xb000 > /proc/aw9120_reg #LED_6_G
echo 0x7f 0xb1ff > /proc/aw9120_reg #LED_6_B
echo 0x7f 0x3C20 > /proc/aw9120_reg
echo 0x7f 0xb100 > /proc/aw9120_reg #LED_6_B

echo 0x7f 0x0002 > /proc/aw9120_reg #Jump to START, PC=2

#RUN
echo 0x5f 0x0000 > /proc/aw9120_reg
echo 0x53 0x01 > /proc/aw9120_reg
echo 0x54 0x02 > /proc/aw9120_reg
```