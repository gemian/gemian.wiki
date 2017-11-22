We need an efficient window manager that is preferably available on Debian and supports a per screen scale factor.

[Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_X_Window_System_desktop_environments)

## DPI or Pixels per Degree at Distance (PDD)

Internal screen DPI:nnn  
External screen DPI:nnn  
Projectors would need a DPI that includes a factor of the distance the audience is from the screen, so perhaps DPI is not the right thing to use? You really need a Pixels per degree of eyeball vision at expected eyeball distance.

From reading the comments from supporters on the indiegogo page, some folk may actually want to have text readable with their nose to the screen and others whilst sitting it on a desk at arms length, so perhaps the screen settings should start with a sane default but let the user pick their own value.

## Possible window managers

### LXDE

Looks to be the default shipping on Gemini Debian.

RAM: 360-380M

### LXQt

A rewrite of LXDE using much the QT libs so would also be a good fit for porting apps from UT or Sailfish origin.

RAM: 390-410M

### Enlightenment

Would probably need a more recent version packaging for Debian only E17 available D9, looks to have a good bling to cpu/ram usage ratio. Would be a good fit for porting apps from Tizen origin.

RAM: 190-210M

It has a mobile mode supported by the Illume module - This is a module to make Enlightenment tuned for embedded touchscreen displays such as on phones and web-pads with windows always being fullscreen and having a simplified application launcher and manager.

### Gnome

Heavy weight, discounted.

RAM: 460-480M

### KDE (presumably Plasma 4 or very old Plasma 5, specifics unknown)

Heavy weight, discounted.

RAM: 490-510M

### Plasma 5

Designed for touch use, based on the Plasma tech by KDE.  Uses Qt.

Same codebase has different profiles for e.g. Mobile, Netbook or Desktop, would allow for changing form on monitor plugin.

Example users: due to be default on Pinebook https://www.pine64.org/?product=pinebook and https://puri.sm/shop/librem-5/

RAM: around 330M (see: http://embra.edinburghlinux.co.uk/~jr/EuOZTL3.png )