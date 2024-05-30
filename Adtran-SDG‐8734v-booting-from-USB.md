What works:

    Ethernet: lan1, lan2, lan3
    Ethernet: eth1 - 10 SFP+
    Ethernet: eth2 - 10 RF45
    USB storage
    MMC storage
    Linux kernel 6.9-rc1

Nothing else has been tested.

    Partitions: USB:
    /dev/sda5 - Boot - where to put the "fit-multi.itb" file
    /dev/sda6 - Root - where to put the filesystem.

    MMC:
    /dev/mmcblk0p7 - Boot - where to put the "fit-multi-itb" file.
    /dev/mmcblk0p8 - Root - where to put the filesystem.

uboot: Using the serial console port: press "s" then "t" when is says "autoboot in 2 seconds", it will reach the uboot command prompt.

This command boots from the USB:

    setenv bootargs console=ttyS0,115200n1 root=/dev/sda6 rw rootfstype=ext4 rootwait; usb start; fatload usb 0:5 ${loadaddr} fit-multi.itb; bootm ${loadaddr}#conf-sd

This command boots from the MMC:

    setenv bootargs console=ttyS0,115200n1 root=/dev/mmcblk0p8 rw rootfstype=ext4 rootwait; usb start; fatload mmc 0:7 ${loadaddr} fit-multi.itb; bootm ${loadaddr}#conf-sd

Use the same image as before, that you put on an SD card, and instead put it on a USB stick. Note: SD Cards in USB adapters do not get recognised by this particular uboot, so it has to be a USB stick with no hub inbetween.

Compile the "6.9-rc1-bpi" kernel: cd folder (a spare folder)
    git clone https://github.com/jcdutton/linux-bpi.git cd linux-bpi git checkout v6.9-rc1-bpi
    cp -a config-sdg-8734v .config
    source ./arm64a.sh
    make menuconfig
    ...exit and save
    make (and build the kernel in the normal way)
    make-itb-adtran.sh (this creates a "fit-multi.itb" file.

Copy the "fit-multi.itb" to the boot partition of the usb stick by mounting /dev/sda5 sync Copy all the modules to the root partition of the usb stick by mounting /dev/sda6 sync

Place usb stick in the adtran SDG-8734v and boot it. Using the serial console port: press "s" then "t" when is shows "autoboot in 2 seconds", it will reach the uboot command prompt. This uboot command boots from the USB:

    setenv bootargs console=ttyS0,115200n1 root=/dev/sda6 rw rootfstype=ext4 rootwait; usb start; fatload usb 0:5 ${loadaddr} fit-multi.itb; bootm ${loadaddr}#conf-sd

I have not actually placed the images on the MMC yet, because I wish to preserve those bits until I have tested recovery methods.

Notes: Without wireless hardware on the SDG-8734v, cfg80211 tends to crash on boot. You need to blacklist the cfg80211 module.
