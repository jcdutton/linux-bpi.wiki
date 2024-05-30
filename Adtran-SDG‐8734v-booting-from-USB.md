What works on the Adtran SDG-8734v:
1) Ethernet: lan1, lan2, lan3
2) Ethernet: eth1 - 10 SFP+
3) Ethernet: eth2 - 10 RF45
4) USB storage
5) MMC storage
6) Linux kernel 6.9-rc1
7) Recovery, in case it is needed. Boot via serial/uart works using
the same method as works with the BPI-R4.

Nothing else has been tested.

Partitions:
USB:
/dev/sda5  -  Boot - where to put the "fit-multi.itb" file
/dev/sda6  -  Root - where to put the filesystem.

MMC:
/dev/mmcblk0p7 - Boot - where to put the "fit-multi-itb" file.
/dev/mmcblk0p8 - Root - where to put the filesystem.

uboot:
Using the serial console port: press "s" then "t" when it says
"autoboot in 2 seconds", it will reach the uboot command prompt.

This command boots from the USB:
setenv bootargs console=ttyS0,115200n1 root=/dev/sda6 rw
rootfstype=ext4 rootwait; usb start; fatload usb 0:5 ${loadaddr}
fit-multi.itb; bootm ${loadaddr}#conf-sd

This command boots from the MMC:
setenv bootargs console=ttyS0,115200n1 root=/dev/mmcblk0p8 rw
rootfstype=ext4 rootwait; usb start; fatload mmc 0:7 ${loadaddr}
fit-multi.itb; bootm ${loadaddr}#conf-sd

Use the same image as before, that you put on an SD card, and instead
put it on a USB stick.
Note: SD Cards in USB adapters do not get recognised by this
particular uboot, so it has to be a USB stick with no hub inbetween.

git pull the latest and then compile the "6.9-rc1-bpi" kernel as you
did before on the BPI-R4:
cd folder   (a spare folder)
git clone https://github.com/jcdutton/linux-bpi.git
cd linux-bpi
git checkout v6.9-rc1-bpi

cp -a config-sdg-8734v .config
source ./arm64a.sh
make menuconfig
...exit and save
make   (and build the kernel in the normal way)
make-itb-adtran.sh     (this creates a "fit-multi.itb" file.

Copy the "fit-multi.itb" to the boot partition of the usb stick by
mounting /dev/sda5
sync
Copy all the modules to /lib/modules/ on the root partition of the usb
stick by mounting /dev/sda6
sync

Place usb stick in the adtran SDG-8734v and boot it.
Using the serial console port: press "s" then "t" when is shows
"autoboot in 2 seconds", it will reach the uboot command prompt.
This uboot command boots from the USB:
setenv bootargs console=ttyS0,115200n1 root=/dev/sda6 rw
rootfstype=ext4 rootwait; usb start; fatload usb 0:5 ${loadaddr}
fit-multi.itb; bootm ${loadaddr}#conf-sd

Notes:
Without wireless hardware on the SDG-8734v, cfg80211 tends to crash on
boot.  You need to blacklist the cfg80211 module.