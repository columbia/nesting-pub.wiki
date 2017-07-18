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

## Model setup
```
./configure --host=aarch64-linux-gnu --with-kernel-dir=$SRC_PATH --with-dtb=fvp-base-gicv2-psci.dtb \
--enable-psci --with-cmdline="console=ttyAMA0 earlycon=pl011,0x1c090000 root=/dev/vda rw rootfstype=ext4 norandmaps kvm-arm.nested=1"
```

# Tips

## Open multiple serial in L0

## Open multiple serial in the guest

## Scripts to run L1 and L2

