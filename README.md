# Gateworks-ventana-Debian
These are ready to use builds for the gateworks ventana series.

There are a few varients here

1. Debian13-gateworks-kernel-ventana-5x00-LARGE-FLASH.bin
   Features the offical gateworks kernel latest for this series at the time this is made.
   Includes tainted propriatary kernel with full support for video.
   Built for the large flash models. (1GB/2GB flash boards).
  JTAG version

  
2. Debian13-gateworks-kernel-ventana-5x00-rootfs.tar.gz
Features the offical gateworks kernel latest for this series at the time this is made.
   Includes tainted propriatary kernel with full support for video.
   Built for the large flash models. (1GB/2GB flash boards).
   USB/SATA/MSATA/microSDcard build


1 And 2 are located here
https://github.com/Rob-Rogers/Gateworks-ventana-Debian/releases/tag/Debian13-Ventana-GateworksKernel






4. Debian13-generic-kernel-ventana-5x00-SMALL-FLASH.bin
Features a generic kernel.org kernel, not tainted by propriatry evil and stripped down to fit in the 256MB flash.
JTAG version

5.Debian13-generic-kernel-ventana-5x00-ROOTFS.tar.gz
Features a generic kernel.org kernel, not tainted by propriatry evil and stripped down to fit in the 256MB flash.
 USB/SATA/MSATA/microSDcard build




Generic-kernel.config
Kernel configuration file required to build your own kernel and DTBs.

To compile your own use line this after you customise the kernel config.

make -j$(nproc) uImage dtbs LOADADDR=0x10008000

It will place your uImage (kernel file) and build the DTB's so you can 
Please note if the default DTB doesn't suit your hardwre configuration perfectly you can edit this before compile.
