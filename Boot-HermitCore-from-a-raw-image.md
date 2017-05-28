Sometime is it useful to boot HermitCore from a raw image. For instance, [Google Compute Platform](https://cloud.google.com/compute/docs/images/import-existing-image) depends on this image format.

In this tutorial, an image will be created for the application _stream_. At first, we create with `dd` an raw file. A size of 50 Mb (=512 block size * 102400 block) is for `stream` large enough.

```bash
$ dd if=/dev/zero of=stream.raw bs=512 count=102400
102400+0 records in
102400+0 records out
52428800 bytes (52 MB, 50 MiB) copied, 0.138028 s, 380 MB/s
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

The option `-o` defines the offset from start of the file. The offset 1048576 is actually 1024^2 = 1MB and that's the start of our partition.