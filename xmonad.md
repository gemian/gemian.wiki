xmonad is a dynamically tiling X11 window manager. The Gemini PDA screen is quite wide, so xmonad seems to be a very good fit for windows management.

# Status
Investigations on hold as the software Debian Stretch is too old
1. Xmobar at ver. 0.24, current 0.29
2. Xmonad at ver. 0.12, current 0.15
3. Haskell compiler at ver. 8.0.1, while 8.0.2 required to compile Xmobar at least.

# Installation
Install Xmonad as root:
```
apt-get install xmonad
```
1. Logout and choose XMonad as session in top-left corner of the login manager.
2. Use `<Alt>+<Shift>+<Enter>` to open terminal.
3. Create `.xsessionrc` file with contents
```
xss-lock gemian-lock &
```

# Power management
Closing lid does not work, see https://github.com/gemian/repowerd/issues/1.

1.9% battery drain per hour when
- screen off
- wifi off
- bluetooth off

`systemctl suspend` is unstable - logs need to be analyzed as well.

## PowerTOP
Not working - complains about MSR missing.

# Xmobar
Not working
- wireless essid
- battery percentage
- ac on/off

Works
- cpu percentage
- memory
- date
