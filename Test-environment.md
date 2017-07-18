# Basic setup

## Model setup
```
./configure --host=aarch64-linux-gnu --with-kernel-dir=$SRC_PATH --with-dtb=fvp-base-gicv2-psci.dtb \
--enable-psci --with-cmdline="console=ttyAMA0 earlycon=pl011,0x1c090000 root=/dev/vda rw rootfstype=ext4 norandmaps kvm-arm.nested=1"
```

## Kernel parameter
kvm-arm.nested=1

## Kernel configuration

### Timer hack

## QEMU

## Model command line

# Tips

## Open multiple serial in L0

## Open multiple serial in the guest

## Scripts to run L1 and L2

