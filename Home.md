Welcome to the Gemini-keyboard-Apps (GKA) wiki!

The GKA project is inspired by the old Psion 5 and 3 series PDA's (from the nineties). For young people: PDA's were Smartphones without phone capabilities, handheld devices with mainly organizer apps for taking notes, scheduling calendars and so on.

Both the Psion 3 and 5 series had a clam shell form factor, not unlike kind of miniature laptop.  The 3 Series excelled at typing with two thumbs while holding the device, the  series could be used with touch typing device.

Both the Psion 5 and the new Gemini sport a touch screen. But when typing on a clam shell device, touching the screen is impractical as the whole device tends to move or turn backwards. That's why it's better to have an operation that can be completely navigated with the keyboard.


![](images/gemini-keyboard-uk.png)

Important Keys
For navigation the following keys are important

* The left / right arrow keys
* The up / down arrow keys
* Enter:  -> open selected
* Escape: -> close dialog
* 

This project consists of
* [WindowManager](https://github.com/adamboardman/gemini-keyboard-apps/wiki/WindowManager) with per screen scale factor so that text can auto-scale to sensible sizes between internal and external screens.
* a set of design guidelines for developing keyboard oriented apps
* [KeyCommander](https://github.com/adamboardman/gemini-keyboard-apps/wiki/KeyCommander) - shell with recent files list
* calendar
* phone - being able to make calls is some what essential
* messaging
* [Data](Data) - app that allows configuration and editing of card style customisable fields of data (ie recipes, contacts etc)
* contacts - using above data app with a fixed list of fields?
* migration - wiki pages/instructions on how to move data from/to other devices from the contacts/messages back ends of other devices
* sheet
* [Word](Word)
* email
* browser
* terminal
* maps

We could port applications from a variety of sources (see [Resources](Resources))

An app is only considered a valid app for inclusion if all the following criteria are met:-
1. **every and all functions can be activated with the keyboard**. At no time it should be necessary to touch the screen to perform a function.  
Touch functions may be offered as an alternative, for example selecting a cell in a spreadsheet.  But always, it should also be possible to perform that function with the keys.  
1. the app is **full screen** all the time. Keyboard Apps do not use overlapping windows. The always operate in 'full screen' mode.
1. the app makes use of the DPI of the screen to scale text to readable without putting your nose next to the screen.

These restrictions should only apply when the app is running on the internal screen, when plugged into an external monitor with a mouse also attached they should revert to overlapping window mode. I can also see the utility of being able to run two applications in split screen mode where the use of Planet+Tab to switch focus between the apps comes into play.

We don't exactly know what Planet Computers are ultimately going to provide, nor the licenses it will be released under as they like to keep their cards close to their chest. But it looks like under Android they will be providing a fuller experience, and under Linux (Debian 9.0) they will be just offering the drivers to access the features of the device. Given this its most likely that this project will focus on the basic user level applications for use on the Linux side, who wants to switch OS's and have half their SMS's stored in a different place based upon which OS was booted at the time of reception.

## Timeline
* Currently - build up a list of desired applications, one wiki page each, with desired functionality and a list of current open source applications from other platforms that are available for porting, with pro/con's of each.
* Release of Gemini - Nov/Dec 2017 - we can then evaluate what is provided and hope to get a hint of what Planet computers will be working on next, so we don't duplicate work.

## Funding
* Possibility of using something like https://www.patreon.com/ to raise regular small donations to fund any hosting of apt repository's or to build up a bank of cash to then pay for dev time. Note: need a democratic way of directing cash in the most needed direction.

## Implementation
A custom apt repository that would contain various packages, primarily the user would add our apt repository then install one application 'gemini-keyboard-apps' which would depend upon the whole suite of applications to pull them all in.


## Standard keyboard shortcuts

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