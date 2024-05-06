I have created a linux kernel repo on github:
https://github.com/jcdutton/linux-bpi
checkout the branch: v6.9-rc1-bpi
It has about 20-30 changesets on top of vanilla mainline linux kernel v6.9-rc1.

There is a readme "README.BPI" explaining a bit on how to build the
kernel for the bpi-r4.

The SD card image is about 230MB. Where would you like me to upload it to?
SD card image checksums:
c01a738b6914b8d28c5e7c5e50279d19  bpi-r4_bookworm_6.9.0-rc1-for-ct.img.gz
f23308834d27ef3c68fd2ed0514652d94b5cb0694c2a30a0f49851f30c61eb1a
bpi-r4_bookworm_6.9.0-rc1-for-ct.img.gz

Some details regarding the provenance of the contents of the SD card,
in case you wish to verify its source or replace parts with a source
you trust.
The SD image is based on this file:
From this thread:

https://forum.banana-pi.org/t/bpi-r4-sd-debian-bookworm-bullseye-images-on-kernel-6-8-0-dango/17487

https://chmura.badhabbitsmusic.pl/s/RmeHLFT4Mm8tX4f/download?path=%2F&files=bpi-r4_bookworm_6.8.0-rc3-dango.img.gz

The image contains the boot files, uboot etc. and then loads the linux kernel image from a fat partition 5 of the SD card.  "bpi-r4.itb" that was created and compiled from the above repo.

The / filesystem is ext4 and on partition 6 of the SD card.  The /lib/modules contents is also from the repo compiled above.

The / filesystem on partition 6 can be replaced by any Linux distro you wish. The Linux kernel will work with any modern Linux distro.

