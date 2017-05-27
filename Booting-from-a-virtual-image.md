Beside the registration of our HermitCore loader to your Linux system, it is also possible to build an image and to boot within a virtual machine from this file.

At first, we create an image file in which we will install the HermitCore test application _pi_. An image size of 512 Mb is enough for nearly all HermitCore applications.

> qemu-img create -f qcow2 pi.qcow2 512M

Depending on your distribution naming scheme, the tool `qemu-img` could be renamed to `kvm-img`.