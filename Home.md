Welcome to the Gemini-keyboard-Apps (GKA) wiki!

The GKA project is inspired by the old Psion 5 and 3 series PDA's (from the nineties). For young people: PDA's were Smartphones without phone capabilities, handheld devices with mainly organizer apps for taking notes, scheduling calendars and so on.

Both the Psion 3 and 5 series had a clam shell form factor, not unlike kind of miniature laptop.  The 3 Series excelled at typing with two thumbs while holding the device, the  series could be used with touch typing device.

Both the Psion 5 and the new Gemini sport a touch screen. But when typing on a clam shell device, touching the screen is impractical as the whole device tends to move or turn backwards. That's why it's better to have an operation that can be completely navigated with the keyboard.

# Linux

This project is focused on improving the linux side user apps so that we can remain within the linux side all the time. Switching OS's would result in for example broken text message conversations with messages stored in a different place based upon which OS was booted at the time of message reception.

# Implementation

The project is aiming to be delivered via an additional apt repository that contains initially a 'gemini-keyboard-apps' meta package that depends on all the requisites within Debian. Then as we branch, customise and extend components it will contain these and the meta package will then pull in these modified versions.

* [DebianRepository](DebianRepository) - to pull in packages of regular debian to use
* [SnapPackages](SnapPackages) - to pull in newly created snaps (may not be useful see discussion)
* [UseOtherRepositorys](UseOtherRepositorys) - we can pull packages from other distros with lxc and docker

Initial investigations of versions of Window Managers contained in the Debian 9 release indicate that we are likely to want more up to date ones. The light touch approach may not be the best. Newer KDE has a much lighter footprint and projects like kube/sink look promising in terms of making it easy to improve the UI in QTQuick. The Enlightenment packages available are very old and even the latest branches don't support keyboard just yet, but it looks likely they will soon.

## Discussions on components

* [WindowManager](WindowManager) with per screen scale factor so that text can auto-scale to sensible sizes between internal and external screens.
* ability to turn on/off WiFi, Bluetooth, Cellular Data
* [KeyCommander](KeyCommander) - shell with recent files list
* [Calendar](Calendar)
* [Contacts](Contacts)
* [Phone](Phone) - being able to make calls is some what essential
* messaging
* [Data](Data) - app that allows configuration and editing of card style customisable fields of data (ie recipes etc)
* sheet
* [Word](Word)
* [Email](Email)
* browser - firefox-esr - keyboard navigation looks OK
* terminal
* maps
* [Migration](Migration) - wiki pages/instructions on how to move data from/to other devices from the contacts/messages back ends of other devices
* a set of design guidelines for developing keyboard oriented apps

We could port applications from a variety of sources (see [Resources](Resources))

## App rules

An app is only considered complete if all the following criteria are met:-
1. **every and all functions can be activated with the keyboard**. At no time should it be necessary to touch the screen to perform a function.  
Touch functions may be offered as an alternative, for example selecting a cell in a spreadsheet.  But always, it should also be possible to perform that function with the keys.  
1. the app is **full screen** on the internal screen. Keyboard Apps do not use overlapping windows.  
1. the app makes use of the DPI of the screen to scale text to readable without putting your nose next to the screen.

These restrictions should only apply when the app is running on the internal screen, when plugged into an external monitor with a mouse also attached they should revert to overlapping window mode. I can also see the utility of being able to run two applications in split screen mode where the use of Planet+Tab to switch focus between the apps comes into play.

## Working with Upstreams

We don't exactly know what Planet Computers are ultimately going to provide, nor the licenses it will be released under as they like to keep their cards close to their chest. But it looks like under Android they will be providing a fuller experience, and under Linux (Debian 9.0) they will be just offering the drivers to access the features of the device.

We should aim to get all branched applications changes pushed upstream so that with the next release of Debian there are less packages that need to be branched.

## Timeline

* Currently - build up a list of desired applications, one wiki page each, with desired functionality and a list of current open source applications from other platforms that are available for porting, with pro/con's of each.
* Release of Gemini - Jan 2017 - we can then evaluate what is provided and hope to get a hint of what Planet computers will be working on next, so we don't duplicate work, they may do some work on linux apps too.

## Funding

* Possibility of using something like http://paypal.com, https://liberapay.com (€ complicated percentage) or https://www.patreon.com/ ($ 10%) to raise regular small donations to fund any hosting of apt repository's or to build up a bank of cash to then pay for dev time. Or per bug: https://www.bountysource.com/ to pay for individual bugs fixed.

Note: Need a democratic way of directing cash in the most needed direction. Perhaps donors and code contributors would all get a vote.

## Keyboard

![](images/gemini-keyboard-uk.png)

### Important Keys
For navigation the following keys are important

* The left / right arrow keys
* The up / down arrow keys
* Enter:  -> open selected
* Escape: -> close dialog

### Standard keyboard shortcuts

Options:-

Follow the more Linux centric pattern:  
Planet+space to show menu and give it focus for navigation with arrow keys/enter/escape  
Planet+tab to switch applications  
Ctrl+tab to move keyboard focus within application  

Or make something specific to Gemini:  
The Planet key shows the menu bar  
Tapping the Planet key again, moves the open menu 1 to the right; The right arrow key does the same.  
Escape key hides the menu  
Left Right keys close the current menu and open the next / previous one.  
Planet+space to launch a quick run search box that will launch specified app. 

## Power management

Likely to be a hot issue, will need to find and use monitoring tools to identify badly behaved apps/drivers and raise upstream bugs etc. Hopefully the supplied drivers will all be modern ones using interrupts rather than polling etc.