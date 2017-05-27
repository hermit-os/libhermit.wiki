Beside the registration of our HermitCore loader to your Linux system, it is also possible to build an image and to boot within a virtual machine from this file.

At first, we create an image file in which we will install the HermitCore test application _pi_. An image size of 512 Mb is enough for nearly all HermitCore applications.

```bash
qemu-img create -f qcow2 pi.qcow2 512M
```

Depending on your distribution naming scheme, the tool `qemu-img` could be renamed to `kvm-img`.

Next lets load the nbd kernel module (you read it right, the Network Block Device), and associate the previous image to one of the nbd devices.

```bash
sudo modprobe nbd max_part=16
sudo qemu-nbd -c /dev/nbd0 pi.qcow2
```

You should now be able to partition your disk at will. In this example I’ll create root partition with a size of 512Mb. 

```bash
sudo sfdisk /dev/nbd0 << EOF
,512M
EOF
```

Next we need to format the newly created partitions and mount them.

```bash
sudo mkfs.ext3 /dev/nbd0p1
sudo mount /dev/nbd0p1 /mnt/
```

Now, we are able to copy the HermiCore application to the disk.

```bash
sudo cp /opt/hermit/x86_64-hermit/extra/tests/pi /mnt/
```

Afterwards, we have to install grub to the virtual image.

```bash
sudo grub-install /dev/nbd0 --root-directory=/mnt
```