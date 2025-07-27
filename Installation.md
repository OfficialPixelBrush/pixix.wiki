_**Note**: This page is still a heavy WIP, as there is no consistent way to install pixix yet!_

## Mounting the CD
To install pixix to the disk you need to follow these steps pretty closely.
Since pixix aims to be as minimal as reasonably possible, very few utilities
are included within the initramfs, and require mounting the CD.

First you need to see what block devices are even available. This can be done by checking `/sys`.
```bash
ls s /sys/block
```
*(The `s` flag makes it so symlinks are shown!)*

For me, this shows `sr0` and `sda`. `sr0` is the device we're looking for, representing the CD.
It's also accessible via `/dev` but that's too full of virtual terminals to be of any use for this.

Since the `mount` application is part of the initramfs, we can easily mount the disk as follows.
```bash
mount /dev/sr0 /mnt iso9660
```

This gives you access to many more utilities, such as `mkdir`, `ln`, `pitch` and `insmod`, among others.

## Linking (Optional)
while this is entirely optional, it makes working with the CD a lot easier and prevent heaps of unneeded typing.
```bash
/mnt/bin/ln /mnt/bin/ln ln
```
From here on out, any tool you need to install or set up can just be linked like this.
```bash
ln /mnt/bin/insmod insmod
```
You'll definitely want to mount `insmod`.

## Partitoning the disk
This goes just like it does on any other system, except we're limited to BIOS-era partitioning.
Keep this in mind.
```bash
/mnt/fdisk /dev/sda
```
*(Replace `/dev/sda` with the disk you want to partition)*

From here you can run `mkfs.ext2` to turn any desired partition into an `ext2` formatted one.
```bash
/mnt/mkfs.ext2 /dev/sda1
```

## Mounting a partition
Through the CD we can also access `insmod`, which lets us load and initialize the `ext4` module,
which lets us access both `ext4` partitions but also `ext2` ones as well.

```bash
insmod /mnt/mod/fs/mbcache.ko
insmod /mnt/mod/fs/jbd2/jbd2.ko
insmod /mnt/mod/lib/crc16.ko
insmod /mnt/mod/fs/ext4/ext4.ko
```
_**Note**: If you linked `insmod` earlier you don't need to type the full path to it!_

Create a separate directory for our disk to be mounted to,
so you don't lose access to the tools on the CD.
```bash
mkdir /disk
mount /dev/sda1 /disk ext4
```
*Replace `/dev/sda1` with the partition you just partitioned, if its something different.*

**Congratulations! You've just partitioned and mounted a disk by hand!**

# Installing a bootloader
_**Note**: I just found out Limine doesn't support ext4, so I'll need to investigate a workaround. As a result, everything past this point is irrelevant for the time being._

For this step, we're making use of a project called [Limine](https://github.com/limine-bootloader/limine).

***
```bash
/mnt/limine bios-install /dev/sda
```
If you didn't mark a partition as bootable, you may need to pass the `--force-mbr` flag as well.

Copy `limine-bios.sys` to the new disk.
```bash
cp /mnt/limine-bios.sys /disk/limine-bios.sys
```
