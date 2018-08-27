Some random notes/possible items to include in the next TP release.

## Rebooting

It would be nice to work out the random rebooting/freezing, which interestingly is much more reproducible on buster.
Nikita suggested it might be related to a deadlock in our mishmash X+sleep environment, having watched this old video about [how crazy X11 is](https://m.youtube.com/watch?v=RIctzAQOe44) I'm slightly more inclined to say maybe we just cut our losses and move with the times and go to Wayland, particularly as we want to be battery efficient. I'm assuming that we'd be able to take some of the work from sailfish/[wlroots](https://github.com/NotKit/wlroots) for that? And possibly work with them to get the external display stuff working too? (assuming they are planning on supporting that). Or move to [fyne.io](http://fyne.io) which is rumoured to be also targeting Wayland on Gemini also.

## Cellular

I'm hoping we can continue the mobile work to support phone calls, from the looks of it the sms+data is partially working depending on randomness of mobile networks (some reports on osef).

This will involve:
1. Audio routing - this should be automatic based upon device state.
Prioritising BT headset/audio jack headset then, open/closed state of device to pick where the call audio should go. It would be best if someone with an unlimited call plan was to work on this.
2. Lock screen support - lock screen needs to become 'call' aware and should have the ability to answer/reject calls etc. Probably add clock/other info to lock screen at the same time.
3. Repowerd - needs to extend call support currently it looks to handle it a bit, basically it needs to keep the device fully powered whilst there is a call in progress, or an incoming one is noticed and we are ringing/vibrating/pulsing LED's etc.
4. Notifications - currently a new text message will launch a notification in lxqt land, I've not actually looked to see what component is responsible for this, but whatever it is its a candidate for handling incoming calls. Currently its 'Activity' buttons don't work, it would be nice if for example messaging/dialer could be opened from these popups.
5. LEDs - currently gemian-leds handles the caps lock and wifi/cellular/bluetooth status on LED's 6&7, I'm thinking of waiting till MonkeyOfDoom(irc) has finished the work on improving the LED driver started here - https://github.com/mdgem/kernel-3.18-geminipda - before doing some kind of nice editor for the block of five.
6. It sounds like x27 folk have to change some settings in Android before SFOS can talk mobile things, I'm guessing that applies to Debian as well, can we have details of those changes so that we can make things work for Linux only folk too. This may not be the case, conflicting rumours.

## USB support

Given that we have so many things that can be plugged into the USB port it seems that the sensible thing to do is to support modules, it sounds like its quite easy see [Thread on OESF](https://www.oesf.org/forum/index.php?showtopic=35098&view=findpost&p=286814) and [Jürgen's Modular Howto](http://www.mygnu.de/index.php/2018/06/modular-linux-kernel-for-the-gemini-pda/) we just need to decide on the best plan for packaging it. I think the last suggestion I heard was to package the kernel, modules and headers so that you can apt-get them together, add a 'androidboot.bootpartition=boot2' to the kernel cmdline from the boot loader to indicate which partition the boot is active from. This will then allow the kernel upgrade to update the correct boot partition, however for those without the relevant boot loader it can display a user facing message to remind the user that they need to 'dd' flash the kernel manually as we don't know which partition they are using for the current boot.

## Security updates

It seems we forgot to include the security repo for debian stable, so thats an easy fix. Also there is a security pull request on the gemian kernel repo for someone to review. We also need to regenerate the host keys for each device (as part of first boot tool?).

## First boot

A first boot setup tool might be nice to allow easy configuration of for example locales/timezones.