## Debugging mobile - on desktop

Check that phonesim is configured in ofono:
/etc/ofono/phonesim.conf
```
[phonesim]
Address=127.0.0.1
Port=12345
```

Check that you have telepathy configured:
 .local/share/telepathy/mission-control/accounts.cfg 
```
# Telepathy accounts

[ofono/ofono/account0]
manager=ofono
protocol=ofono
DisplayName=SIM 1
AutomaticPresence=0;;;
param-modem-objpath=/phonesim
Enabled=true
ConnectAutomatically=true
HasBeenOnline=true
NormalizedName=
```

Run phonesim in one tab:
```
ofono-phonesim -p 12345 -gui /usr/share/phonesim/default.xml
```

Stop system ofono:
```
sudo systemctl stop ofono
```

Note: this works with the upstream ofono not the gemian branch.

Run ofono in debug mode:
```
sudo OFONO_AT_DEBUG=1 ofonod -n -d
```

Enable and online:
```
ofono/test/enable-modem
ofono/test/online-modem
```
