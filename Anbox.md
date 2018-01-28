# Anbox

Anbox uses lxc containers to run android on GNU/Linux, it targets a minimal image based upon the android open source project 7.1.1. It comes packaged as a snap, Debian does support snaps so the simple thing would be to just install in the recommended fashion, except anbox don't support debian just yet, so a couple of tweaks: 

Install dependencies (requires adding a repository with anbox support eg gka's [DebianRepository](DebianRepository)):
```
sudo apt-get install anbox-modules-dkms snapd
```
Install anbox snap:
```
sudo snap install --edge -devmode anbox
```
Now reboot, and you should then have 'anbox' in the menu. Its still early days for this anbox so far it just seems to crash (amd64, might work better with arm64). Actually this seems to be the same for other folk, see: [Issues](https://github.com/anbox/anbox/issues)

Keep your anbox uptodate with changes:
```
sudo snap refresh --edge anbox
```

## Gemini has Android available already

However as Gemini already has another partition with a full android install on it. It would therefore be more efficient to tweak Anbox to make use of that and launch it within the container. 

**Status:** Thought experiment

Things to experiment with:
 * create a new lxc container called android
 * remove its debootstrapped file system and link the rootfs directory to the mounted android partition
 * use anbox to launch the container

Problems - might have to switch parts of android to anbox versions. This would then break booting the Gemini into the  pure android as originally supplied.

Maybe best to stick with the snap?

