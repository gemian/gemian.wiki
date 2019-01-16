# Gemini LED's

The gemini has a [AW9120](http://www.awinic.com.cn/product_nei.php?id=77) to control the information LED's, it has 20 led controller outputs that are programmable to have looping patterns with fades etc. The twenty outputs are grouped into 3's for the R+G+B's for the block of 5 in the middle of the cover, and the one off to the right, with the final two outputs used for the inside indicator. The power indicator is to the left and not powered by this chip.

Short term - use current driver to turn on/off LED's to indicate Caps Lock and Wifi/BT/GPRS.

Longer term task - improve driver to expose full power of the controller, with close to zero core CPU required for transitions and updates.

Update: now implemented see below.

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

Though for animations the feeding directly to the chip register to program it might actually be the most flexible way of organising things.

## Using the PWM controller

The aw9120 chip has a PWM controller as well as the constant current controller, this means you can code more complex animations.

Unfortunately the chip only supports animations with PWM levels changed by a value of one per time step. eg. fading the red channel from 0-255 whilst also fading the green from 0-20 will have both red and green fading evenly from 0-20 where the red will then continue to 255 for the remaining time steps. So if you want to fade to a specific RGB value it makes for interesting other colours on the way. You can offset the start of the animations of each colour step.

Install 'gemian-leds-scripts' for some example scripts.