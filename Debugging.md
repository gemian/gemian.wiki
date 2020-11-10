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

#### Stuck at Bootloader Screen?

Check Xorg logs for errors:
First, plug the USB-C cable into the left side of the Gemini and attach the USB-A end to a Linux machine. On the linux machine, in a terminal, run `ssh gemini@10.15.19.82` , then log in with your normal gemini user. From there:
```
cat /var/log/Xorg.0.log
```
You may need to try booting a few times to be able to get in.

#### Connection dropping whilst debugging

You can also connect over the USB cable:
```
ssh -Y gemini@10.15.19.82
ssh -Y cosmo@10.15.19.82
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

### Uart for debugging
https://www.oesf.org/forum/index.php?showtopic=35013 has some pictures from the uart. Attention: 1.8V!

Can also be connected via the USB port with a modified cable.

## Halium / Android lxc container debugging
You can use /system/bin/logcat to list logging from the android side.

## Package building

To test build a package locally on the device before uploading it for build server building.
```
debuild -b -uc -us
```
