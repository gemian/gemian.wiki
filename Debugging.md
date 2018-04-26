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
