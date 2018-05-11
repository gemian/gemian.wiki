# Connman or Networkmanager

We have a choice of networking managers

After installing them you can easily switch:
* cm2nm:
```
sudo systemctl stop connman
sudo systemctl disable connman
sudo systemctl enable NetworkManager
sudo systemctl start NetworkManager
```

* nm2cm:
```
sudo systemctl stop NetworkManager
sudo systemctl disable NetworkManager
sudo systemctl enable connman
sudo systemctl start connman
```

## Connman

Currently works for WiFi, but does strange things with mobile data.

The current combo of ofono+connman+cmst in stretch fails in a few ways:
* Fails to init ofono if cmst is not running
* If both ofono and wifi are active when returning from flight mode will automatically connect ofono first, even thought wifi was the active connection previously, and cmst wont permit re-ordering of cellular contexts with wifi ones.
* Nothing notices incoming calls, and ofono(ubports branch) crashes on incoming calls.

## NetworkManager

Currently works for WiFi but fails to correctly set the /etc/resolv.conf file so you need to manually add in a DNS server.(This is only an issue if you have connman and NetWorkmanager installed at the same time this may be causing an issue with resolvconf but troubleshoot is ongoing.)

NetworkManager is built without ofono support in Debian 9, because of this after starting ofono NetworkManager will not see the ril.
