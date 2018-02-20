Welcome to the Gemian (Gemini-Keyboard-Apps) - wiki

The wiki is for those who want to get involved in the project and help out, for people who just want to try out the apps you should visit the main site: [Gemini Keyboard Apps](http://gka.thinkglobally.org/)

# Debian Linux

This project is focused on improving the Linux user experience for all the available input methods Keyboard+Touch+Mouse. So that we can remain within the Linux side all the time. Switching OS's would result in for example broken text message conversations with messages stored in a different place based upon which OS was booted at the time of message reception.

The Gemini device is shipping without Linux, but with an installer to let us choose:
 * Debian 9 - Proper open source desktop apps available, need to port phone parts.
 * Sailfish - Appears to have good phone feature support, presume cannot run regular Linux desktop apps?
 * Ubuntu 17.04 - Ubuntu discontinued support Jan 2018 so no packages are available until you upgrade, tracking 6 month releases is going to be annoying, would be better to track Long Term Support (LTS) releases eg 16.04, 18.04, the same as the KDE Neon team do.
 * Postmarket OS - Sounds like its not very complete just yet.

This project is focused on Debian 9 as we like the idea of having full desktop apps available when mouse and screen are available, but also having nice small screen keyboard friendly apps when on the move.

# Implementation

The project is aiming to be delivered via an additional apt repository (Debian's package format) that contains our packages.

* [DebianRepository](DebianRepository) - Containing branched packages.
* [SnapPackages](SnapPackages) - may not be useful see discussion.
* [UseOtherRepositorys](UseOtherRepositorys) - we can pull packages from other distros with lxc or docker to keep them contained.

## Discussions on components in progress

We have started work on some applications, you can see screenshots and installation instructions for installing on a Debian 9 install on the [GKA](http://gka.thinkglobally.org/) page. The github organisation 'gemian' contains all our branched components.

The full list of applications in the works:

* [Calendar](Calendar) - Fresh QML app using underlying QtPim API's and talking to EDS.
* [Contacts](Contacts) - Fresh QML app using underlying QtPim API's and talking to EDS.
* [Data](Data) - Fresh EFL app using sqlite as the data store.
* [Phone](Phone) - Port of Ubuntu-Touch dialer-app (QML) (untested due to lack of hardware - unlikely to work until drivers are ported or Debian-Halium is created)
* [Messaging](Messaging) - Port of Ubuntu-Touch messaging-app (QML) (untested due to lack of hardware - unlikely to work until drivers are ported or Debian-Halium is created)

QML is the basis of the MeeGo/Sailfish/UbuntuTouch projects.  
EFL is the basis of the Tizen project.

## Discussions on future components

* [WindowManager](WindowManager) with per screen scale factor so that text can auto-scale to sensible sizes between internal and external screens.
* Lock screen - with emergency contact details available
* ability to turn on/off WiFi, Bluetooth, Cellular Data
* [KeyCommander](KeyCommander) - shell with recent files list
* sheet
* [Word](Word)
* [Email](Email)
* [Browser](Browser)
* terminal
* [Maps](Maps)
* [Firewall](Firewall) - It could be useful to be able to block internet access to some applications based upon the connectivity available, eg when your paying for it.
* [Migration](Migration) - wiki pages/instructions on how to move data from/to other devices from the contacts/messages back ends of other devices
* [Anbox](Anbox) - Android in a box - using lxc containers
* [Radio](Radio) - Apparently the radio hardware in the device should work, so we need some way to tune in
* a set of design guidelines for developing keyboard oriented apps

We could port applications from a variety of sources (see [Resources](Resources))

## Build server

[BuildServer](BuildServer) - Setup notes on build server.

## App rules

An app is only considered complete if all the following criteria are met:-
1. **every and all functions can be activated with the keyboard**. At no time should it be necessary to touch the screen to perform a function.  
Touch functions may be offered as an alternative, for example selecting a cell in a spreadsheet.  But always, it should also be possible to perform that function with the keys.  
1. the app is **full screen** on the internal screen. Keyboard Apps do not use overlapping windows.  
1. the app makes use of the DPI of the screen to scale text to readable without putting your nose next to the screen.

These restrictions should only apply when the app is running on the internal screen, when plugged into an external monitor with a mouse also attached they should revert to overlapping window mode. I can also see the utility of being able to run two applications in split screen mode where the use of Planet+Tab to switch focus between the apps comes into play.

## Working with Upstreams

We don't exactly know what Planet Computers are ultimately going to provide, nor the licenses it will be released under as they like to keep their cards close to their chest. But it looks like under Android they will be providing a fuller experience, and under Linux (Debian 9.0) they will be just offering the drivers to access the features of the device.

We should aim to get any branched applications changes pushed upstream so that with the next release of Debian there are less packages that need to be branched.

## Timeline

* Currently - continue to discuss list of desired applications, one wiki page each, with desired functionality and a list of current open source applications from other platforms that are available for porting, with pro/con's of each.
* Development - continue to improve keyboard+letterbox UI's of apps in the works.
* Release of Gemini - February-April 2017 - first hands on hardware indicate debian driver support is still quite limited, so when we get devices we'll need to start with that as a primary focus.

## Funding

* [Funding Options](FundingOptions)

## Keyboard

![](images/gemini-keyboard-uk.png)

### Keyboard mappings

For navigation the following keys are important

* The left / right / up / down arrow keys -> usual navigation function
* Enter -> open selected
* Escape -> close dialog
* Ctrl+[letter] -> access a feature directly
* Alt/Planet+[letter] -> access a menu option directly
* Alt-Tab -> usual linux application switching

The Gemini has various feature buttons printed on the keyboard Volume/Brightness/Flight mode etc we should aim to support these.

We need a key to launch the app launcher, under Android this will be the Planet key but as this doubles as the Alt key on linux and we wish to support the normal usage of full range of desktop linux applications we cannot borrow that key. Currently thinking Fn+Ctrl will be used to launch the app launcher, then arrow keys then enter to select.

## Power management

Likely to be a hot issue, will need to find and use monitoring tools to identify badly behaved apps/drivers and raise upstream bugs etc. Hopefully the supplied drivers will all be modern ones using interrupts rather than polling etc.

## Wear levelling

We need to make our flash media last as long as possible: https://en.wikipedia.org/wiki/Wear_leveling

We can also stop linux from doing more writes than we need [ReducingWrites](ReducingWrites).