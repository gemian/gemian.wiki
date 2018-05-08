# The Gemini Bootloader

There are two buttons that we can use to select the boot partition, source: [lk](https://github.com/dguidipc/gemini-lk)

The important time window for the bootloader is between the buzz that indicates the boot is happening and the appearance of the splash screen. At some point in that process the bootloader check the status of the on (esc) button and the external silver button.

With two buttons there are four combinations available (This is true for the DebianTP downloaded on 13th March 2018):
```
 [ESC][SILVER]
  [ON][EXT]
1. [0][0] - boot Android
1. [0][1] - boot Debian Linux
1. [1][0] - boot Recovery (dead android)
1. [1][1] - boot Recovery (duplicate)
```

## Four combinations only Three in use

So we have a fourth state available which could be re-purposed for another OS? eg Sailfish/UBports/postmarketos/experimental kernel, as selected by the user. The current SF/UB images circulating just piggy back on the linux partition in a hidden folder for data, they only need a different kernel to launch them. So it would just need another 16MB partition for this to be possible.

## Historic key combinations

Dual DebianTP+Android image downloaded prior to 6th March 2018:
```
 [ESC][SILVER]
  [ON][EXT]
1. [0][0] - boot Android
1. [0][1] - boot Recovery (dead android)
1. [1][0] - boot Debian Linux
1. [1][1] - boot Recovery (duplicate)
```
