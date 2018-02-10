Sorry to start a wiki page on this, but I'm having problems making headway even trying out the current offerings.
I'm running Mint Sonya 64-bit, and I've followed the instructions to set up your repository, but I can't seem to load the necessary pieces:

`$ sudo apt-get install gka-calendar-qt
Reading package lists... Done
Building dependency tree       
Reading state information... Done
Some packages could not be installed. This may mean that you have
requested an impossible situation or if you are using the unstable
distribution that some required packages have not yet been created
or been moved out of Incoming.
The following information may help to resolve the situation:

The following packages have unmet dependencies:
 gka-calendar-qt : Depends: qml-module-qtcontacts but it is not going to be installed
                   Depends: qml-module-qtorganizer but it is not going to be installed
                   Depends: qml-module-qtquick-controls2 but it is not installable
                   Depends: qml-module-qtquick-templates2 but it is not installable
                   Depends: libqt5quickcontrols2-5 but it is not installable
                   Depends: qtorganizer5-eds but it is not going to be installed
E: Unable to correct problems, you have held broken packages.
`

Looking at the Github page I eventually found an INSTALL.md with some more suggestions, but when I try the first...:

`$ sudo apt-get install qml-module-qtquick-controls2  extra-cmake-modules
Reading package lists... Done
Building dependency tree       
Reading state information... Done
Package qml-module-qtquick-controls2 is not available, but is referred to by another package.
This may mean that the package is missing, has been obsoleted, or
is only available from another source

E: Package 'qml-module-qtquick-controls2' has no installation candidate
`

Sorry -- the 'code' option doesn't seem to be working... hope it makes sense.

So... what am I doing wrong?
