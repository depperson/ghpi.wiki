### Install TinyCore Linux:
* http://tinycorelinux.net/7.x/armv6/releases/RPi/README
* http://tinycorelinux.net/corebook.pdf

### Add wifi support:
* http://tinycorelinux.net/dCore/armv7/GK802/README-wifi.txt

### Install dependencies
Use tce-ab to install apache2, apache2-mod-php5..
* tce-load -wi apache2.4.tcz
* tce-load -wi apache2.4-mod-php5.tcz


### Patch the kernel
mount /mnt/mmcblk0p1
cp kernel/w1-gpio-overlay.dtb /mnt/mmcblk0p1/overlays

### Voila?