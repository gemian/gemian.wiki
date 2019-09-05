## Useful info for users of Debian Technical Preview 3

This is basically just TP1+TP2 + all the updates.

## Update the bootloader

The official release of this image came along with the update to Android 8.1, unfortunately this meant we lost the changes to allow flashing to the primary boot partition and the inclusion of the bootpartition selected in the cmdline for the kernel.

If you want these features you should swap the boot loader which you can do with a 'download only' where you untick all the partitions except for 'lk' in the flash tool and just flash the one partition.

You will first need to fetch and swap the little kernel boot loader in use:
```
wget https://gemian.thinkglobally.org/system/lk_s.img-android8
mv lk_s.img lk_s.img.original
mv lk_s.img-android8 lk_s.img
```

Then if you've already flashed the multi-boot option you can do the 'download only' flash after only selecting the lk partition (you must use the same scatter/configuration text file as when you last did a 'firmware upgrade'). Or if you've not then do as per the regular instructions for a 'firmware upgrade' to repartition for the multi-boot option.

There are still some other things you need to do and some you might like to do:

## First login

You should select your keyboard layout from the login screen, you only need to do this once after that it is remembered though wont show correctly until you type the first letter of your password.

The default user is gemini, and the password gemini.

You can personalise your device to use your own choice of username by using the 'sudo adduser' command (this will give your new user a uid in the valid range avoiding the clash with lxc android system image values, other ways of adding users will probably give a user account that wont be listed on the login screen).

## Pick a more local mirror and update all the packages

The image comes set as a generic http.debian.net in /etc/apt/sources.list.d/multistrap-debian.list you might get faster downloads with a more local mirror.

Conflicts trying to upgrade libreoffice-base/common can be resolved using `--force-overwrite`, [as documented here](https://www.oesf.org/forum/index.php?showtopic=35403&st=0&p=288925&#entry288925).

## Set your timezone
```
sudo dpkg-reconfigure tzdata
```
##

You might want to set local ntp servers: [local sources](http://www.pool.ntp.org/zone/@)
```
/etc/ntp.conf
```

## Locales

You probably want to pick a language_location specific UTF8 locale:
```
sudo dpkg-reconfigure locales
```
eg for the UK - en_GB.UTF-8.

## Libreoffice

Due to some peculiarity in the system image creation by multistrap our libreoffice installs get their diverts muddled, if you get an issue on upgrading with it complaining about libreoffice do the following:

```
cd /var/cache/apt/archives
sudo dpkg --force-all -i libreoffice*.deb
```

This basically forces a reinstall of all the libreoffice debian packages.

## Connman

Since Android is generating a new mac address for your wifi interface at every reboot and Connman is storing the mac address in its services you would need to enter your wifi passwords every time you reboot.

Fortunately there is a way to lock the mac address.

1) install hexedit: `sudo apt install hexedit`
2) `sudo hexedit /nvdata/APCFG/APRDEB/WIFI` and set a mac address in bytes 04-09 (mind that the base is 0, so it starts at the 5th byte) of the first row (0)
3) set the i attr on the file: `sudo chattr +i /nvdata/APCFG/APRDEB/WIFI`

This will lock down the mac address.

see: [Firmware causes wifi mac address change on reboot](https://www.oesf.org/forum/index.php?showtopic=35810&st=0&p=292144&#entry292144)