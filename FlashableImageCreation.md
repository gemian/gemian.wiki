# Cosmo

Cosmo install images are built using debos.

This has been tested on a Ubuntu and Debian amd64 desktop, there are known issues with running on the Cosmo or within an LXC container.

Install dependencies:
```
sudo apt install golang git libglib2.0-dev libostree-dev qemu-system-x86 qemu-user-static debootstrap systemd-container user-mode-linux
```

Fetch and build original go debos and dependencies:
```
go get -u github.com/go-debos/debos/cmd/debos
```

Switch the git config to pull from gemian repo as you actually need our branched version:
```
nano ~/go/src/github.com/go-debos/debos/.git/config :> replace github.com/go-debos/debos -> github.com/gemian/debos
```

Rebuild now you have our branched version:
```
go get -u github.com/go-debos/debos/cmd/debos
```

Pull down our recipes:
```
git clone https://github.com/gemian/gemian-debos-recipes.git
```

Generate flashable image:
```
sudo ~/go/bin/debos cosmopda.yaml -t image:gemian-cosmocom.img -t output:image -t variant:kde-plasma
```

Optionally resize the image:
```
e2fsck -f gemian-cosmocom.img
resize2fs -M gemian-cosmocom.img
```