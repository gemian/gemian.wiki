## Useful tips for debugging:

Tail the dmesg logs:
```
dmesg -w
```

Tail the journal:
```
sudo journalctl -f
```

Tail just the repowerd logs:
```
sudo journalctl -f --unit=repowerd
```

DBus introspection:
```
dbus-send --session --dest=org.freedesktop.DBus --type=method_call --print-reply /org/freedesktop/systemd1 org.freedesktop.DBus.Introspectable.Introspect

busctl tree org.freedesktop.login1
busctl introspect org.freedesktop.login1 /org/freedesktop/login1/seat/self
busctl introspect org.freedesktop.login1 /org/freedesktop/login1/session
busctl introspect org.freedesktop.login1 /org/freedesktop/login1/session/self

sudo dbus-send --system --dest=net.connman --type=method_call --print-reply / net.connman.Manager.GetProperties
```

DBus monitoring
```
sudo dbus-monitor --system
sudo dbus-monitor --session
dbus-monitor --system
dbus-monitor --session
```


Identifying which process is each :1.111 number:
```
busctl
```

#### Stuck at Bootloader Screen?

Check Xorg logs for errors:
First, plug the USB-C cable into the left side of the Gemini and attach the USB-A end to a Linux machine. On the linux machine, in a terminal, run `ssh gemini@10.15.19.82` , then log in with your normal gemini user. From there:
```
cat /var/log/Xorg.0.log
```
You may need to try booting a few times to be able to get in.

You can also try restarting X11:
```
sudo systemctl restart display-manager
```

#### Connection dropping whilst debugging
##### USB Tethering
You can also connect over the USB cable:
```
Old:
ssh -Y gemini@10.15.19.82
ssh -Y cosmo@10.15.19.82
Bookworm onwards:
ssh -Y gemian@10.15.19.82
```
The "-Y" option allows X11 apps to tunnel to the local desktop over the ssh session. (Useful later.)

### Kernel debugging

#### Stuck kernel

The initramfs will be available to telnet over usb if the kernel fails to boot (sailfish boat loader feature).

The rndis device might auto dhcp if your attached to a linux box running network manager, if not you can setup the usb network with with:
```
sudo ip addr add 192.168.2.10/24 dev usb0; sudo ip link set usb0 up
```
Then telnet in:
```
telnet 192.168.2.15 23
```
To see what went wrong.

#### Rebooting kernel
Check the /proc/last_kmsg which contains the last boots kernel log circular buffer

#### If modules refuse to load
```
sudo depmod -a
```

### Uart for debugging
https://www.oesf.org/forum/index.php?topic=35286.0 or
https://www.oesf.org/forum/index.php?topic=35013.0 has some pictures from the uart. Attention: 1.8V!

Can also be connected via the USB port with a modified cable.

### Live kernel debugging

Check that CONFIG_KALLSYMS is enabled, then enable the root user to see the pointers:
```
sudo sysctl -w kernel.perf_event_paranoid=1 
sudo sysctl -w kernel.kptr_restrict=1 
```

Then you can see where the kernel has loaded all its symbols in /proc/kallsyms

## Halium / Android lxc container debugging
You can use /system/bin/logcat to list logging from the android side.

## Package building

To test build a package locally on the device before uploading it for build server building.

First you need to get install the dependencies and build tools:
```
sudo apt install devscripts build-essential
```
If the package is one we have already in the repository then you can get its dependencies with apt:
```
sudo apt build-dep [pkgname]
```
Otherwise you will get a list of missing packages to install manually when you try to build the package.

Checkout the source either with git or apt source after adding source repositories. Then from inside the project source directory build your project:
```
debuild -b -uc -us
```
This will make a fresh set of debian packages one directory level up from the project in question which you can install with dpkg:
```
dpkg -i ../[pkgname]_arm64.deb
```

### Download debian packages without installing

```
sudo apt-get install <pkgname list> -d --reinstall
```
Will download files to: /var/cache/apt/archives/

## KDE specific

### Debugging output from KDE-QT components

You can get logging from KDE components by exporting component specific debug requests, eg:

Debugging shortcut keys
```
kill {pid of existing kglobalaccel5 process}
QT_LOGGING_RULES="k*=true" /usr/bin/kglobalaccel5
```
This will give logging directly on the console.

Debugging the power devil:
```
kill {pid of existing org_kde_powerdevil process}
export QT_LOGGING_RULES=powerdevil-runtime.debug=true
/usr/lib/aarch64-linux-gnu/libexec/org_kde_powerdevil -session {NNNNNN As listed when finding pid NNNNNN}
```

If ssh'ing in you also need to export the display before the above will work:
```
export DISPLAY=:0
```

## Keyboard issues

The keyboard layout should be selected on install via /etc/default/keyboard being created on first boot by the gemian-setup package as selected by the installer menu.

However when we move between debian versions or for other distros it can be useful to know some useful commands.

To get a one off layout for this boot for testing (setxkbmap -model planet<gemini|cosmo|astro> -layout <us|gb|jp|...>):
```
setxkbmap -model planetastro -layout jp
```

To see what the rules look like:
```
setxkbmap -print
```
Gives:
```
xkb_keymap {
        xkb_keycodes  { include "evdev+aliases(qwerty)" };
        xkb_types     { include "complete"      };
        xkb_compat    { include "complete+japan"        };
        xkb_symbols   { include "pc+planet_vndr/astro(jp)+inet(evdev)+planet_vndr/astro(escape)"        };
        xkb_geometry  { include "pc(pc104)"     };
};
```

If you want to see what the resultant keymap for the display:
```
xkbcomp $DISPLAY resultant.xkb
```

## TLS/Lib issues

Compiling gst-plugins-bad on the device itself leads to the following error whilst its trying to load all the librarys:
ImportError: /usr/lib/aarch64-linux-gnu/libgomp.so.1: cannot allocate memory in static TLS block

This can be fixed for make on the cmdline with a:
```
export LD_PRELOAD=/usr/lib/aarch64-linux-gnu/libgomp.so.1
```

To preload the failing library first so ensure its TLS memory is allocated a block, no idea why this doesn't cause one of the other ones to fail as presumably the end result of all taking TLS would still cause them to fail.

You can also run make with a debug flag telling it to output all the libs its loading, if you pipe it to a file:
```
LD_DEBUG=libs make &> ../libsused.txt
```
You can then process that file to extract the info on the amount of TLS used by each lib:
```
for l in `grep trying ../libsused.txt | cut -d '=' -f 2`; do echo lib=$l;  readelf -Wl $l | grep TLS; done
```
Strangely building the project on the build server works fine, so I've not investigated how to actually fix this for building on the device. Documenting for interest.

## Cosmo specific
### Working on experimental kernels
On the cosmo installing a kernel package automatically dd's it to the current boot partition. If your working on experimental kernels this might not be what you want.
The simplest thing todo is to make use of an unused boot partition, eg if you've installed your DEBIAN_KDE kernel to the EMPTY_NORMAL_BOOT_3 (41), and you then want to use EMPTY_NORMAL_BOOT_4 (42) for your experiments you can rename it, then flash the provided installer kernel to it:
```
sudo parted /dev/block/mmcblk0 name 42 GEMIAN
sudo dd if=cosmo-customos-installer/linux-cosmo-boot.img of=/dev/disk/by-partlabel/GEMIAN
```
Then after rebooting and selecting that boot partition installing a new experimental kernel will only overwrite that boot partition leaving your DEBIAN_KDE original one selectable if you broke something as a way back in without having to re-run the installer.

## Pulseaudio

Pulseaudio is run as the current user and auto respawns if killed, so stop the service
```
systemctl --user restart pulseaudio.service
```

Then you can run within gdb.

```
gdb /usr/bin/pulseaudio
(gdb) run
```
Running with -vvvv will give more info that may be helpful. eg in: "/usr/lib/systemd/user/pulseaudio.service" then:
```
systemctl --user daemon-reload
```
Also useful is restart once your tailing the logs (sudo journalctl -f):
```
pulseaudio -k
```

It can also help to run /system/bin/logcat & in the background first so that any interesting logs there come through in place.

## Frame Buffer
You can get interesting debug info including the FPS displayed as an overlay using the /sys/kernel/debug/disp/cmd_help info.
```
# echo disp_info:0x010f > /d/mtkfb
```
Then to clear
```
# echo disp_info:0x0 > /d/mtkfb
```
