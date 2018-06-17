## Debugging mobile

### on Device

Note: this requires having 'Connman UI Setup' / 'Connman System Tray' / cmst running at the time for it to work.

You can:
```
apt-get install dialer-app messaging-app
```

Then enable ofono:
```
sudo systemctl enable ofono
sudo systemctl start ofono
```

For some reason it takes a restart:
```
sudo systemctl restart ofono
```

Then setup ofono:
```
ofono-setup
```

Now the updated cmst (Connman UI) has a 'Mobile' tab, after restarting ofono you can 'Power' the Cellular part. 

This should then enable the dialer to get your local network. You have a reasonable chance of making use of dialer & messaging apps to the degree that they are working. Unless your up for helping to fix them then there is little point trying this, they are known to be incomplete.

TODO: Various UI niggles, monitor for incoming calls, launch the dialer-app, answer on external button, allow reading of SMS messages (currently summary only is visible), allow sending of SMS messages add mobile data options to connman UI.

#### Mobile-Data

After doing the above to get ofono active, you can then use cmst to pick 4G connection type (lte) and enable mobile data.

You then need to install ofono-scripts and do some custom tweaks depending on how much auto-configured for your network:
```
cd /usr/share/ofono/scripts
# there are bugs still to be squashed for gsm so pick lte (if you followed the above instruction then you already did this within the cmst UI)
./set-tech-preference /ril_0 lte

# List current contexts and check for an internet one
./list-contexts
# Set up an internet APN if it is missing
./create-internet-context APN username password
# for giffgaff: ./create-internet context giffgaff.com giffgaff password

# Get the number for the new context
./list-contexts

# If /ril_0/context2 
./activate-context 2

# setup networking
connmanctl services

# connect to cellular connection
connmanctl connect ...

```


It is also possible to use connmanctl for some of the above, and ultimately the cmst UI.

### on Desktop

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

Note: for desktop use this works with the upstream ofono not the gemian branch which is for hardware use.

Run ofono in debug mode:
```
sudo OFONO_AT_DEBUG=1 ofonod -n -d
```

Enable and online:
```
ofono/test/enable-modem
ofono/test/online-modem
```
