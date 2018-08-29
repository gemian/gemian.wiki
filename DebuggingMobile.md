## Debugging mobile/cellular connectivity

This is still under development, though send/receive of SMS and Mobile Data can now be tested.

### on Device

You can install the UI's which also pulls in the dependencies:
```
apt-get install dialer-app messaging-app
```

Add radio user & group:
```
sudo groupadd -g 1001 radio
sudo useradd -u 1001 -g 1001 -s /usr/sbin/nologin radio
```

If you needed to add the groups, then a system reboot may be needed, or at least restarting more than just ofono.

Then enable ofono:
```
sudo systemctl enable ofono
sudo systemctl start ofono
```

It may take a restart, check if cellular appears in cmst or not:
```
sudo systemctl restart ofono
```

Then setup ofono:
```
ofono-setup
```

Now the updated cmst (Connman UI) has a 'Mobile' tab, after restarting ofono you can 'Power' the Cellular part. 

This should then enable the dialer to get your local network. You have a reasonable chance of making use of dialer & messaging apps to the degree that they are working. Unless your up for helping to fix them then there is little point trying this, they are known to be incomplete.

TODO: Various UI glitches, monitor for incoming calls, switch audio automatically between 'phone', 'speaker phone', 'headset', 'BT-headset', launch the dialer-app, answer on external button. Volunteers with unlimited call plans wanted to help figure out what the relevant DBus messages to post are for each of the desired audio states. i.e. make a call then experiment with pavucontrol-qt, and ofono-scripts set-*-volume or similar tools to get the audio working.

#### Suggested cmst settings

Interface:  
* Use Start Options  
* Retain State

Program Control:  
* Enable Autostart

Start Options:  
* Start Minimized  

#### Mobile-Data

After doing the above to get ofono active, you can then use cmst to view cellular status.

At least for SIM's on the UK giffgaff network you can stop here as ofono+connman+cmst auto configure and allow UI based connections. Please update with info on other networks.

If you find that things don't work by automatic, then you then need to install ofono-scripts and do some custom tweaks depending on how much auto-configured for your network:
```
cd /usr/share/ofono/scripts

# List current contexts and check for an internet one
./list-contexts
# Set up an internet APN if it is missing, with giffgaff (UK) the APN was automatically created
./create-internet-context APN username password

# Get the number for the new context
./list-contexts

# If your internet context was /ril_0/context2 
./activate-context 2

# setup networking
connmanctl services

# connect to cellular connection
connmanctl connect ...

```

Best of luck.

#### Calls

You can use 'dialer-app' to make calls, and incoming calls launch a lxqt message box and seem to auto-answer after a couple of rings (this is not what we want).

You wont get audio within the calls other than on a one call at a time basis. To enable that you go to 'LXQT menu->Sound&Video->PulseAudio Volume Control'. Under configuration there is droid_card.primary - profile, select  call mode. Then under output/input select 'output to speaker', and 'input from call'. The next call should now have these set, but it resets on hangup.

### on Desktop

If you want to work on the UI's for these things it can help to install ofono-phonesim on the desktop.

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
