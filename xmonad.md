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
1.9% battery drain per hour when
- screen off
- wifi off
- bluetooth off

`systemctl suspend` is unstable - logs need to be analyzed as well.

# Xmobar