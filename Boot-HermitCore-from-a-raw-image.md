Sometime is it useful to boot HermitCore from a raw image. For instance, [Google Compute Platform](https://cloud.google.com/compute/docs/images/import-existing-image) depends on this image format.

In this tutorial, an image will be created for the application _stream_. At first, we create with `dd` an raw file. A size of 1 Gb is the smallest possible size for the Google Compute Platform and *large* enough.

```bash
$ dd conv=notrunc if=/dev/zero of=disk.raw bs=1G count=1
1+0 records in
1+0 records out
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 1.03282 s, 1.0 GB/s
```

Like a normal hard disk, we have to partition the image. The following command create one big partition. 

```bash
]$ echo ';' | sfdisk ./stream.raw
Checking that no-one is using this disk right now ... OK

Disk ./stream.raw: 50 MiB, 52428800 bytes, 102400 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes

>>> Created a new DOS disklabel with disk identifier 0x69d82e2d.
Created a new partition 1 of type 'Linux' and of size 49 MiB.
./stream.raw2: 
New situation:

Device        Boot Start    End Sectors Size Id Type
./stream.raw1       2048 102399  100352  49M 83 Linux

The partition table has been altered.
Syncing disks
```

Afterwards, we have to setup two loop devices. One will be used for writing GRUB and its additional codes to MBR, and the second will be used for mounting filesystem of your operating system.

```bash
$ sudo losetup --find --show stream.raw
/dev/loop1
$ sudo losetup --find --show -o 1048576 stream.raw
/dev/loop2
```

**Note:** The numbers of the loop devices depend on your systems and if you already setup another loop device. The option `-o` defines the offset from start of the file. The offset 1048576 is actually 1024^2 = 1MB and that's the start of our partition. Now, we are able to format our partition.

```bash
$ sudo mke2fs /dev/loop2
mke2fs 1.42.13 (17-May-2015)
Discarding device blocks: done                            
Creating filesystem with 50176 1k blocks and 12544 inodes
Filesystem UUID: 86d1e2f7-35a9-42b9-89e3-8386e63fd0f4
Superblock backups stored on blocks: 
	8193, 24577, 40961

Allocating group tables: done                            
Writing inode tables: done                            
Writing superblocks and filesystem accounting information: done
```

Afterwards, we are able to mount the partition, to install grub and our application.

```bash
$ sudo mount /dev/loop2 /mnt
$ sudo grub-install --root-directory=/mnt --no-floppy --modules="normal part_msdos ext2 multiboot biosdisk" /dev/loop1
$ sudo cp /opt/hermit/bin/ldhermit.elf isodir/boot/
$ sudo cp /opt/hermit/x86_64-hermit/extra/benchmarks/stream /mnt/boot/
```

**Note:** `loop1`is the MBR, while `loop2`is our partition.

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
$ sudo losetup -d /dev/loop1 /dev/loop2
```

Now, you are able to upload the raw image to Google Compute Platform and to create an instance from this file.