The Raspberry PI module provides an all-in-one print server, scale server, and proxy for future sensors. To install, clone the image to your SD card. Instructions: (Mike, please improve these instructions to actually be correct, thanks!)
  * Format entire SD card with FAT32 filesystem:
    * (Windows/Mac) Use SD Formatter 4 from the SD associations website (https://www.sdcard.org/downloads/formatter_4/)
    * (Linux) use gparted, fdisk, or whatever disk utility you like.
  * Download this file: http://ecocloud.ca/index.php/s/c6BHZm1j5TrcoDb/download.
  * Extract the file and copy it's contents to the newly formatted sd card
  * Insert the sd card in the Raspberry Pi and boot it up.
  * login as root with the password: raspberry
  * run the command setup-interfaces and follow the steps to configure networking for your local network
  * (optional) run setup-dns to configure dns nameservers so addresses will resolve correctly
  * run the command lbu commit to save the changes to the system config

If the Pi is hosting a printer you must also configure a print queue in CUPS for that (These instructions assume a Zebra GC420 series printer, for other printers the instructions may vary slightly):
  * go to https://<ip_address_of_pi>:631/admin
  * click "add printer", (a dialog may pop up asking for a user and password use username=root password=raspberry)
  * Select the printer named something like "Zebra Technologies ZTC ...." under Local Printers
  * On the next screen set the name to something short like "zpl" (take note of this, it is needed later to send print jobs)
  * click continue
  * on the next screen under "Model" select "Zebra ZPL Label Printer" and click "Add printer"
  * now the printer is installed. ssh into the Pi as root and run the command "lbu commit" to save the printer config.

```
wget http://ecocloud.ca/index.php/s/c6BHZm1j5TrcoDb/download
dd if=/tmp/image.img of=/dev/sdc
```