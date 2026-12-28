# Notes

## Kernel

Cloned the Raspberry Pi kernel tree and built aarch64:

```sh
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- bcm2711_defconfig
./scripts/config --set-str CONFIG_LOCALVERSION "-v8-kapil"
make prepare
make -s kernelrelease          # what uname -r will print
make savedefconfig && wc -l .config defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) Image dtbs
```

## BusyBox

Downloaded the source tarball from busybox.net. Ran `make menuconfig` and enabled static linking, disabled the TC applet. Then:

```sh
make CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)
```

The result is a single statically linked `busybox` binary.

## Initramfs

Directory layout:

```
initramfs/
├── bin/
│   ├── busybox
│   └── sh -> busybox
├── sbin/
├── etc/mdev.conf
├── dev/
├── proc/
├── sys/
├── newroot/
└── init
```

I packed it:

```sh
cd initramfs
sudo mknod dev/console c 5 1
sudo mknod dev/null    c 1 3
find . | cpio -H newc -o | gzip > ../initramfs.igz
```

and copied `initramfs.igz` to the FAT boot partition.

## init

```sh
#!/bin/sh

/bin/busybox --install -s /bin/
/bin/busybox --install -s /sbin/

mount -t proc     proc     /proc
mount -t sysfs    sysfs    /sys
mount -t devtmpfs devtmpfs /dev

echo
echo "[uname -a]"
uname -a
echo
echo "[/proc/version]"
cat /proc/version
echo
echo "[/proc/cmdline]"
cat /proc/cmdline
echo

exec /bin/sh
```

## U-Boot

```
setenv bootargs 'console=ttyAMA1,115200 earlycon=pl011,mmio32,0xfe201000 root=/dev/mmcblk0p2 rootfstype=ext4 rootwait rw init=/init'
fatload mmc 0:1 ${kernel_addr_r}  Image
fatload mmc 0:1 ${fdt_addr_r}     bcm2711-rpi-4-b.dtb
fatload mmc 0:1 ${ramdisk_addr_r} initramfs.igz
booti  ${kernel_addr_r} ${ramdisk_addr_r}:${filesize} ${fdt_addr_r}
```

## Things that went wrong
Tried `console=serial0,115200` at first; nothing printed. Switched to `console=ttyAMA1,115200` and the kernel came up fine.

First I tried `bin/sh` as a direct symlink to busybox without a proper initramfs setup — the kernel panicked with an init-exited error right after exec. Switched to a real initramfs with `/init` as the entry point.

## Known limitation

Keyboard input over serial doesn't work in the shell — I can see the shell prompt and all `echo`/`cat` output, but typing produces nothing. That's why the required `uname`, `/proc/version` and `/proc/cmdline` outputs are printed from `init` itself before `exec /bin/sh`, instead of being typed interactively.
