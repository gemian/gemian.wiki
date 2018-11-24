# Gemini LED's

The gemini has a [AW9120](http://www.awinic.com.cn/product_nei.php?id=77) to control the information LED's, it has 20 led controller outputs that are programmable to have looping patterns with fades etc. The twenty outputs are grouped into 3's for the R+G+B's for the block of 5 in the middle of the cover, and the one off to the right, with the final two outputs used for the inside indicator. The power indicator is to the left and not powered by this chip.

Short term - use current driver to turn on/off LED's to indicate Caps Lock and Wifi/BT/GPRS.

Longer term task - improve driver to expose full power of the controller, with close to zero core CPU required for transitions and updates.

## Debian LED service

We have started a DBUS service that lets multiple apps/system components signal the output to be shown.

https://github.com/gemian/gemian-leds

## Possible Kernel interface improvement

MonkeyofDoom suggested copying the approach from:
https://www.kernel.org/doc/Documentation/leds/leds-lp5562.txt