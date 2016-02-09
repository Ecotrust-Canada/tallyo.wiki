The Raspberry PI module provides an all-in-one print server, scale server, and proxy for future sensors. To install, clone the image to your SD card. Instructions: (Mike, please improve these instructions to actually be correct, thanks!)

  * Copy this file http://ecocloud.ca/index.php/s/c6BHZm1j5TrcoDb/download.
  * from a linux host with SD card inserted, do:

```
wget http://ecocloud.ca/index.php/s/c6BHZm1j5TrcoDb/download
dd if=/tmp/image.img of=/dev/sdc
```