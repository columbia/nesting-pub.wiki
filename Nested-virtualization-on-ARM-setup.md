# Basic setup

## Kernel configuration
This is a basic defconfig I used.
This is in misc branch.

https://github.com/columbia/nesting-pub/commit/c359e97e5f37fe7e16f9329e2fe292390d89085d

I added a very low timer frequency to run things fast on the FastModel. I applied this patch to all three kernels: the host hypervisor, the guest hypervisor, and the nested OS.
This is also in misc branch.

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
```
https://github.com/ARM-software/arm-trusted-firmware
```

## Disk Image
This image has a VM image and QEMU to launch a KVM guest hypervisor.
Inside the VM image, there is another VM image for a nested VM.

http://jintack.cs.columbia.edu/L0.img

Run $ ./run.sh in the root home directory.

# Tips

## Open multiple serial in L0

## Open multiple serial in the guest

## Scripts to run L1 and L2

