# Build Server

Probably Jenkins talking to a couple of build containers, one running qemu so that it can be an arm64 one.

Note: This was performed on a Debian 9 Host, using ipv6, which already had lxc installed and configured hosting other things.

## Jenkins

https://jenkins-debian-glue.org/

Build Nodes setup

Add to /etc/apt/sources.list
```
deb http://jenkins.grml.org/debian jenkins-debian-glue main
deb https://pkg.jenkins.io/debian-stable binary/
```
Install stuff
```
apt-get install openjdk-8-jre-headless apt-transport-https jenkins-debian-glue ttf-dejavu
```

Copy agent.jar into /home/jenkins/bin on build nodes. Use ssh-copy-id to setup keys on build-nodes. Add jenkins to sudoers.d (check jenkins_debian_glue.pp for contents).

However after installing jenkins I then found that there are bugs in the networking in lxc-qemu-arm64-debian, such that you cannot ssh into it :(

Using NAT64 gets access to ipv4 internet.

Using apt-cacher on another server saves bandwidth and network usage (had to modify /usr/bin/build-and-provide-package so that every call to cowbuilder had a --mirror "http://...:3142/ftp.uk.debian.org/debian" added to the command).

Arm64 builds within the same build server can be fixed by adding a file /root/.pbuilderrc containing:
```
PBUILDERSATISFYDEPENDSCMD=/usr/lib/pbuilder/pbuilder-satisfydepends-apt
```
See https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=816097 for more info.

## x86 build container

Add a lxc container for amd64:
```
lxc-create -n d9x86 -t download
Distribution: debian
Release: stretch
Architecture: amd64
```
You should then assign your ip address by editing the config:
```
~/.local/share/lxc/d9x86/config
add:
lxc.network.ipv6 = 2001:.../64

~/.local/share/lxc/d9x86/rootfs/etc/network/interfaces
change:
iface eth0 inet dhcp
to:
iface eth0 inet6 static
        address 2001:...
        network 64

~/.local/share/lxc/d9x86/rootfs/etc/resolv.conf
swap nameserver to one that exists (ignore warning the resolvconf package isn't installed):
nameserver 2001:...
```
This can then be started with:
```
lxc-start -n d9x86
```
Or if you want to see the logs:
```
lxc-start -n d9x86 --logpriority DEBUG --logfile /home/[user]/d9x86log
```
All being well you can now dive into it:
```
lxc-attach -n d9x86
root@d9x86:/# lscpu
Architecture:          x86_64
```

## arm64 build container

Add the magic number support for identifying binaries and mapping to the right architecture:
```
sudo apt-get install binfmt-support 
```
Add Qemu to emulate other cpu architectures, this will automatically register itself with binfmt:
```
sudo apt-get install qemu-user-static
```
Add a lxc container for arm64:
```
lxc-create -n d9arm -t download
Distribution: debian
Release: stretch
Architecture: arm64
```
You should then assign your ip address by editing the config:
```
~/.local/share/lxc/d9arm/config
add:
lxc.network.ipv6 = 2001:.../64

~/.local/share/lxc/d9arm/rootfs/etc/network/interfaces
change:
iface eth0 inet dhcp
to:
iface eth0 inet6 static
        address 2001:...
        network 64

~/.local/share/lxc/d9arm/rootfs/etc/resolv.conf
swap nameserver to one that exists (ignore warning the resolvconf package isn't installed):
nameserver 2001:...
```
This will now almost work, only trouble is that the new container cannot get access to qemu, for that you need to copy or hardlink qemu-user-static inside the containers file system.
```
sudo cp /usr/bin/qemu-aarch64-static ~/.local/share/lxc/d9arm/rootfs/usr/bin/
```
This can then be started with:
```
lxc-start -n d9arm
```
Or if you want to see the logs:
```
lxc-start -n d9arm --logpriority DEBUG --logfile /home/[user]/d9armlog
```
All being well you can now dive into it:
```
lxc-attach -n d9arm
root@d9arm:/# lscpu
Architecture:          aarch64
```

## General notes on making use of lxc containers

The attach method is a bit of a brute force jump in as root, its generally best to setup user accounts and the like.

configure a path:
```
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```
set the passwd:
```
passwd
```
add a user account:
```
adduser foobar
```
allow remote access:
```
apt-get install openssh-server
```
add sudo:
```
apt-get install sudo
```
add your user to the group sudo so they can do sudo things:
```
adduser foobar sudo
```
install other useful things:
```
apt-get install nano iputils-ping git
```
leave:
```
exit
```
Now you can ssh into your container.

## Some useful sources of info

[1] https://wiki.debian.org/LXC

[2] https://nwgat.ninja/cross-compiling-arm-with-lxc/

[3] https://lists.linuxcontainers.org/pipermail/lxc-users/2011-April/001742.html



