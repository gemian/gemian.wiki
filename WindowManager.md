We need an efficient window manager that is preferably available on Debian and supports a per screen scale factor.

## Dual Screen or Mirror only

One option for the mirror only case is to then detect the presence/absence of the external screen and change the scale based upon that. Possibly also dropping the brilliance/backlight on the internal screen and also flipping the touch sensor to a touch-pad mode where any drags just move the mouse pointer on the screen by the drag amount, will be interesting to see if the drivers give us any hint of pressure amount to enable tap detection.

## Meta-Keys

Keyboard driven window managers eg (xmonad and ratpoison) use a meta key, alt (Planet) and ctrl respectively, these are classically used for menu shortcuts and in app shortcuts. We may need to modify apps to avoid useful keys or change the meta combinations to avoid problems. It might be useful to shift them to ctrl+alt+... as no apps would be using that double combination.

GKA-Data-e app already has a clash with Ctrl-t for table properties which makes that combination unavailable in ratpoison.

## Comparison

[Wikipedia Comparison - DE's](https://en.wikipedia.org/wiki/Comparison_of_X_Window_System_desktop_environments)

[Reddit Comparison - small WM's](https://www.reddit.com/r/unixporn/comments/4tfdzu/ram_usage_of_small_window_managers_a_comparison/)

## DPI or Pixels per Degree at Distance (PDD)

Internal screen DPI:nnn  
External screen DPI:nnn  
Projectors would need a DPI that includes a factor of the distance the audience is from the screen, so perhaps DPI is not the right thing to use? You really need a Pixels per degree of eyeball vision at expected eyeball distance.

From reading the comments from supporters on the indiegogo page, some folk may actually want to have text readable with their nose to the screen and others whilst sitting it on a desk at arms length, so perhaps the screen settings should start with a sane default but let the user pick their own value.

## Possible window managers

### LXQt

A rewrite of LXDE using much the QT libs so would also be a good fit for porting apps from UT or Sailfish origin.

RAM: 390-410M

### Enlightenment

Would probably need a more recent version packaging for Debian only E17 available D9, looks to have a good bling to cpu/ram usage ratio. Could be a good fit for porting apps from Tizen origin.

RAM: 190-210M

It has a mobile mode supported by the Illume module - This is a module to make Enlightenment tuned for embedded touchscreen displays such as on phones and web-pads with windows always being fullscreen and having a simplified application launcher and manager. Still not tried the Illume module.

### ratpoison
 
A tiling window manager which lets the user manage application windows without using a mouse and avoids window decorations as much as possible. Available as debian package, needs addition of a /usr/share/xsessions/ratpoison.desktop file to appear in the list of available desktops. (Exec & TryExec should say ratpoison) to logout you just do a Ctrl-t : quit, appears to use its own menu configuration files so will need some work to make it useful.

Problems: Eric BF reports that ratpoison key grabber has the classic problem common to most linux window mangers of considering a 'named' key such as Fn+R=Print(uk) taking the entire key rather than just the Fn+ modified vesion.

RAM: 160M

### stumpwm (suggested by Eric BF)

Eric BF reports that this window manager doesn't have the classic named key grabbing problem of other wm's key grabbers.

### XMonad (suggested by Simon5mx)

http://xmonad.org/

It is a tiling WM entirely driven by the keyboard. As a quick primer, mod-shift-return will bring up a terminal window; do the same again and you will have two terminal windows side-by-side. A mod-p-firefox will give you a FF on the lhs of screen and the two terminal windows stacked on the rhs. mod-h or l will widen or narrow the FF window. mod+, will put your three windows in three columns side-by-side. shift+mod+2 will move your FF window to workspace_2 & mod+2 will now switch you into workspace 2 (you have 9 in all). See 
https://wiki.haskell.org/wikiupload/b/b8/Xmbindings.png

RAM: 182M

### Sway (suggested by greguu)

"A drop-in replacement for the i3 window manager, but for Wayland instead of X11. It works with your existing i3 configuration and supports most of i3's features, and a few extras."
http://swaywm.org/
A lot of apps running by both Sway and i3wm users are keyboard-only driven.

Not available as a package on debian 9.

### i3wm (suggested by greguu)

"A tiling window manager designed for X11, inspired by wmii, and written in C. It supports tiling, stacking, and tabbing layouts, which it handles dynamically."
https://i3wm.org/

Available on debian 9.

Works well, keyboard driven, since the "Planet" key is also Alt, that makes a good "Mod" key. 

#### TL;DR fixing i3
```
sudo apt update && sudo apt install i3
sudo sed -i -e 's/47/48/' -e 's/pango://' /etc/i3/config.keycodes
i3-config-wizard -m alt # or set your user's WM to i3 to launch an i3 session from login
```

#### The how and why of fixing i3
There is a bug in the i3-config-wizard triggered by a missing keycode 47 (normally semicolon, but the Cosmo/Gemini didn't keep that on the home row which changed how it appears to i3). The wizard launches when you first enter an i3 session without a valid config file in your home directory either `~/i3/config` or `~/.config/i3/config`. This bug leads to the wizard only writing out a partial config which results in a very hard to use i3. If `wc -l ~/.config/i3/config` only shows ~50 lines or less, congratulations you've hit the bug, the default config should be ~170 lines. You can work around this by changing the missing keycode to one that is valid for the wizard. `sudo sed -i 's/47/48/' /etc/i3/config.keycodes` replaces the semicolon with backslash/bar which is in the place that you would expect semicolon, so it fits the mappings quite nicely. While we are fixing the config, it also appears that the kernel/userland of Gemian doesn't have the right fonts/libraries to display the `pango:` decorated fonts in the default i3 config, so we can strip that out of the template file used by the wizard to generate the config as well. `sudo sed -i 's/pango://' /etc/i3/config.keycodes`.

### LXDE

RAM: 360-380M

### Plasma 5

Designed for touch use, based on the Plasma tech by KDE.  Uses Qt.

Same codebase has different profiles for e.g. Mobile, Netbook or Desktop, would allow for changing form on monitor plugin.

Example users: due to be default on Pinebook https://www.pine64.org/?product=pinebook and https://puri.sm/shop/librem-5/

RAM: around 330M (see: http://embra.edinburghlinux.co.uk/~jr/EuOZTL3.png )

### Mir/Unity8

As used by UBPorts, designed to be good for convergence which is a similar concept to the switching between internal/external screens sizing things differently as we would like.

### Gnome

Heavy weight, discounted.

RAM: 460-480M

### KDE (as part of Debian 9)

Heavy weight, discounted.

RAM: 490-510M
