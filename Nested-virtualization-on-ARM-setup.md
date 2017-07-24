**Files linked to jintack.cs.columbia.edu are not available on Jul 24 and Jul 25 for the maintenance.**

# Basic setup

## Kernel configuration
This is a basic defconfig I used. You can cherry-pick this commit from misc branch.

https://github.com/columbia/nesting-pub/commit/07c0b482a520868728f638b07b2663fce8921eb3

I added a very low timer frequency to run things fast on the FastModel. I applied this patch to all three kernels: the host hypervisor, the guest hypervisor, and the nested OS.
You can cherry-pick this commit from misc branch.

https://github.com/columbia/nesting-pub/commit/55aa1bccbec433bd5f8a4d511739f16f30c8f94d


## Kernel parameter
```
kvm-arm.nested=1
```

## QEMU
I used QEMU 2.3.50 and added a few patches to support nested virtualization.
Code is available here.

git@github.com:columbia/qemu-pub.git nested-v2.3.0-model

Pass the nested virtualization option like this.
```
qemu-system-aarch64 -cpu host,nested=true ...
```

# Model setup

## Model command line

This is the command line to run the FastModel.
```
FVP_Base_AEMv8A-AEMv8A -a "cluster0.*=linux-system.axf" -f config.txt
```

```
$ cat config.txt
cache_state_modelled=0
bp.virtioblockdevice.image_path="L0.img"
bp.pl011_uart0.untimed_fifos=1
bp.secure_memory=0
bp.dram_size=0x8
pctl.startup=0.0.0.0,0.0.0.1
cluster0.NUM_CORES=4
bp.refcounter.non_arch_start_at_default=1
gic_distributor.wakeup-on-reset=1
gicv3.gicv2-only=1
gic_distributor.GICD-alias=0x2F000000
#bp.hostbridge.interfaceName=ARMfmuser
bp.hostbridge.userNetworking=true
bp.hostbridge.userNetPorts="8022=22"
bp.smsc_91c111.enabled=true
bp.terminal_0.start_port=6000
bp.terminal_1.start_port=6001
bp.terminal_2.start_port=6002
bp.terminal_3.start_port=6003
cluster0.has_arm_v8-1=true
cluster0.has_arm_v8-3=true
```

## Boot wrapper 
I cloned this repository
```
git://git.kernel.org/pub/scm/linux/kernel/git/mark/boot-wrapper-aarch64.git
```

This is the command line get linux-system.axf binary.

```
$ ./configure --host=aarch64-linux-gnu --with-kernel-dir=$SRC_PATH --with-dtb=fvp-base-gicv2-psci.dtb \
--enable-psci --with-cmdline="console=ttyAMA0 earlycon=pl011,0x1c090000 root=/dev/vda rw rootfstype=ext4 norandmaps kvm-arm.nested=1"
$ make
```
You can find fvp-base-gicv2-psci.dtb from here.

http://jintack.cs.columbia.edu/fvp-base-gicv2-psci.dtb


## Disk Image
This image has a VM image and QEMU binary to launch a KVM guest hypervisor.
Inside the VM image, there is another VM image for a nested VM.

http://jintack.cs.columbia.edu/L0.img

Run $ ./run.sh in the root home directory.

# Tips

## Open multiple consoles in the host hypervisor
It's useful to have multiple consoles to L0. I usually have three consoles: one for the host hypervisor, another one for the guest hypervisor, and the last one for the nested VM.

Copy /etc/init/ttyAMA0.conf to /etc/init/ttyAMA1.conf and edit it to change 'ttyAMA0' to 'ttyAMA1' everywhere. Do the same for ttyAMA2.conf.

This is already done in L0.img image file above.

Then connect to the console using telnet.
```
$ telnet localhost 600x
```

## Open multiple consoles in the guest hypervisor

Add these three lines to the qemu command line.

-chardev socket,server,host=*,nowait,port=6666,telnet,id=mychardev0 \
-device virtio-serial-device \
-device virtconsole,chardev=mychardev0

This is already done in L0.img image file above.

Then from the host hypervisor, run this command to get the console to the guest hypervisor.
```
$ telnet localhost 6666
```

## Scripts to run a VM and a nested VM

Running nested virtualization on the FastModel is pretty slow, so I wrote simple scripts to automate tests. The scripts will launch a VM and a nested VM, then run hackbench in the nested VM. I used the telegram messenger to notify me the progress. Take a look at common.py for it.

Download these files.

http://jintack.cs.columbia.edu/common.py

http://jintack.cs.columbia.edu/ex1.py

http://jintack.cs.columbia.edu/ex2.py

```
/*
 * Run this one first in a shell.
 * This script wait until a VM boots and then 
 * launch the nested VM and run hackbench.
 */
$ python ex2.py 

/* 
 * Run this in another shell.
 * This script will launch the VM.
 */
$ python ex1.py
```

