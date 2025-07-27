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

## Linking
If you want to link some useful utilities automatically, run `/mnt/install`. This should set up a few basic symlinks.

If you want to do this manually, you can do that as well.
```bash
/mnt/bin/ln /mnt/bin/ln ln
```
From here on out, any tool you need to install or set up can just be linked like this.
```bash
ln /mnt/bin/insmod insmod
```
You'll definitely want to symlink `insmod`.

## Partitoning the disk
This goes just like it does on any other system, except we're limited to BIOS-era partitioning.
Keep this in mind.
```bash
/mnt/fdisk /dev/sda
```
*(Replace `/dev/sda` with the disk you want to partition)*

A good layout starts at sector 2048 to leave space for the bootloader, followed by a 100MB Fat32 (`0xB`/Win95 FAT32) Partition to boot into, followed by the partition for all the files to land in.

Assuming you have a 20GB Disk, your partition layout could be something like this.
```bash
/dev/sda1 0.1GB FAT32 (Bootable)
/dev/sda2 19.9GB EXT4*
```
_**Note**: Technically `sda2` is Ext2 here._

To get this layout, simply run the following two commands.
```bash
/mnt/mkdosfs /dev/sda1
/mnt/mkfs.ext2 /dev/sda2
```

## Mounting a partition
Through the CD we can also access `insmod`, which lets us load and initialize any modules we need. In this case, we need the modules to mount FAT32 first and foremost.

```bash
insmod /mnt/mod/fs/nls/nls_base.ko
insmod /mnt/mod/fs/nls/nls_cp437.ko
insmod /mnt/mod/fs/nls/nls_iso8859-1.ko
insmod /mnt/mod/fs/fat/fat.ko
insmod /mnt/mod/fs/fat/vfat.ko
```
_**Note**: If you linked `insmod` earlier you don't need to type the full path to it!_

Create a separate directory for our disk to be mounted to,
so you don't lose access to the tools on the CD.
```bash
mkdir fatdisk
mount /dev/sda1 fatdisk vfat
```
**Congratulations! You've just partitioned and mounted a disk by hand!**

# Installing a bootloader
For this step, we're making use of a project called [Limine](https://github.com/limine-bootloader/limine).

***
```bash
/mnt/limine bios-install /dev/sda
```
If you didn't mark a partition as bootable, you may need to pass the `--force-mbr` flag as well.

Copy the needed files to the new disk.
```bash
cp /mnt/limine-bios.sys /fatdisk/limine-bios.sys
cp /mnt/limine-bios-hdd.bin /fatdisk/limine-bios-hdd.bin
cp /mnt/limine.conf /fatdisk/limine.conf
cp /mnt/linux /fatdisk/linux
```