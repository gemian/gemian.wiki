The [Asahi Linux](https://asahilinux.org/) project is developing some debug tools for arm64 chips. These could be of use to help debug kernel reboots, graphics and other parts of the soc's in use.

The idea is to port our bootloader(lk) to arm64, switch it from EL1 to EL2 so it can do hypervisor things and add debugging tools. The existing lk is aarch32 so could only run 32bit guests in HV mode, it uses custom MTK SMC SIP calls to jump directly to 64bit kernels.

### Educational links

Arm registers/porting to 64bit:
* https://gist.github.com/winocm/bd32816ab630e772690417cb32e5235b - ARM SysReg+SysOp information from Qemu 6.0-ish.
* https://armkeil.blob.core.windows.net/developer/Files/pdf/graphics-and-multimedia/Porting%20to%20ARM%2064-bit.pdf - Porting to 64-bit ARM

MMU info:
* https://lowenware.com/blog/osdev/aarch64-mmu-programming/ - AArch64 MMU Programming
* https://ashw.io/blog/arm64-pgtable-tool - arm64-pgtable-tool: translation tables made easy!
* https://www.raspberrypi.org/forums/viewtopic.php?t=227139 - Understanding AArch64 MMU

Hypervisors: 
* https://ashw.io/blog/arm64-hypervisor-tutorial/1 - tutorial series on writing a bare metal hypervisor for 64-bit Arm systems!
* https://github.com/AsahiLinux/m1n1 - Asahi Linux's mac hypervisor