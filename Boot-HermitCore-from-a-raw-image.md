Sometime is it useful to boot HermitCore from a raw image. For instance, [Google Compute Platform](https://cloud.google.com/compute/docs/images/import-existing-image) depends on this image format.

In this tutorial, an image will be created for the application _stream_. At first, we create with `qemu-img` an image in raw format. A size of 1 Gb is the smallest possible size for the Google Compute Platform and *large* enough for the stream benchmark.

```bash
$ qemu-img create -f raw disk.raw 1G
Formatting 'disk.raw', fmt=raw size=1073741824
```

Next lets load the nbd kernel module (you read it right, the Network Block Device), and associate the previous image to one of the nbd devices.

```bash
sudo modprobe nbd max_part=16
sudo qemu-nbd -c /dev/nbd0 -f raw disk.raw
```

Like a normal hard disk, we have to partition the image. The following command create one big partition. 

```bash
$ sudo echo ';' | sudo sfdisk /dev/nbd0
Checking that no-one is using this disk right now ... OK

Disk /dev/nbd0: 1 GiB, 1073741824 bytes, 2097152 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes

>>> Created a new DOS disklabel with disk identifier 0xe2111e23.
Created a new partition 1 of type 'Linux' and of size 1023 MiB.
/dev/nbd0p2: 
New situation:

Device      Boot Start     End Sectors  Size Id Type
/dev/nbd0p1       2048 2097151 2095104 1023M 83 Linux

The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```

Now, we are able to format our partition.

```bash
$ sudo mkfs.ext3 /dev/nbd0p1
mke2fs 1.42.13 (17-May-2015)
Discarding device blocks: failed - Input/output error
Creating filesystem with 261888 4k blocks and 65536 inodes
Filesystem UUID: d23f221b-9703-42e7-826e-970b0bb9c6d6
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (4096 blocks): done
Writing superblocks and filesystem accounting information: done
```

Afterwards, we are able to mount the partition, to install grub and our application.

```bash
$ sudo mount /dev/nbd0p1 /mnt/
$ sudo grub-install --root-directory=/mnt --no-floppy --modules="normal part_msdos ext2 multiboot biosdisk" /dev/nbd0
$ sudo cp /opt/hermit/bin/ldhermit.elf isodir/boot/
$ sudo cp /opt/hermit/x86_64-hermit/extra/benchmarks/stream /mnt/boot/
```

Finally, the configuration file `/mnt/boot/grub.cfg` has been created for the bootloader. In this case, the configuration file looks as follows:

```bash
default=0
timeout=0

menuentry "stream" {
	multiboot /boot/ldhermit.elf -uart=io:0x3f8
	module /boot/stream
	boot
}
```

Sometimes it is useful to define the IO port for the UART device as kernel parameter because is currently not able to detect all existing UART devices. In this example, we define 0x3f8 as IO port.

Don't forget to unmount the devices:

```bash
$ sudo umount /mnt
$ sudo qemu-nbd -d /dev/nbd0 
```

Now, you are able to upload the raw image to Google Compute Platform and to create an instance from this file.