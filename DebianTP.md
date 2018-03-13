The Dualboot image lets you press the external key to boot Debian. If you downloaded the TP firmware prior to 6th March, download it again there was an important update that was giving me only a red exclamation tiny Android rather than Debian.

The default user is 'gemini' with the password also 'gemini'.

The keyboard mapping is not yet setup correctly so you may want to connect to your local wifi and then ssh into the device to be able to type useful things like / or - as used in apt-get etc. I found that the wifi password box had the ok/save button off the bottom of the screen so I had to press tab, tab, enter, tab, enter a few times till it saved.

I found that it was set to ftp.ru.debian.org in /etc/apt/sources.list.d/multistrap-debian.list so switched to my more local 'uk', it would make sense to pick a local debian mirror.

The gemini user has no default shell set, sudo nano /etc/password and add /bin/bash to the end of the line for the gimini user, then close and restart your XTerm to fix that.