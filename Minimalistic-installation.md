## Procedure 1: Partition hard-drive for Mac OS X to leave as much space as desired for GNU/Linux

Unfortunately, this step applies only for Mac OS X systems. For Windows OS, please look for alternative instructions to partition your hard drive and proceed to Procedure 2.

For Mac OS X:
  1. Press cmd + spacebar to open spotlight. Type to open 'Disk Utility'
  2. From the Disk Utility toolbar, click the 'View' button, and then select the 'Show All Devices' item from the dropdown menu.
  3. Click the main device of the computer to install Linux in. This would usually be disk1. Click on the 'Partition' tab. Click the '+' button and select size (as much as desired). Type 'To delete' under Name. Select 'Apple File System (APFS)' as the Format. Click 'Apple' to partition the disk.

## Procedure 2: Create ***Manjaro*** Installer USB drive

We will be installing Arch Linux on our systems by first installing Manjaro due to the much simpler installation that Manjaro installation provides, yet similar to Arch Linux. This will bypass problems in non-detection of WiFi during direct Arch Linux installation and easier installation of bootloader at the end.

These instructions apply only for Mac OS X systems. For Windows, clear instructions are provided in:
https://wiki.archlinux.org/index.php/USB_flash_installation_media. After creating the Manjaro

  1. Go to https://manjaro.org/download/ --> choose your desktop environment --> download **both** the ISO image and the GPG signature to your downloads folder.
  2. Now, we need to verify the ISO image with the GPG signature and create the Manjaro installer USB drive. Platform specific instructions are in:
https://wiki.manjaro.org/index.php?title=Check_a_Downloaded_ISO_Image_For_Errors
https://wiki.archlinux.org/index.php/USB_flash_installation_media

Windows users, please refer to the website links above, applying it to Manjaro instead of Arch Linux. For Mac OS X:
  3. Press cmd + spacebar to open spotlight. Type to open 'Terminal'
  4. Copy and paste:

*Note: Do not copy either the '$' or the '#' that comes in front of the code. $ signifies non-root user, # signifies root user. # at the end of code signifies comment character.*
<br>
```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" ## Install Homebrew package manager for OS X
$ brew install coreutils ## Install coreutils package for the sha256sum command
$ cd ~/Downloads ## Change directory to the downloads folder
$ sha256sum  manjaro-xfce-0.8.1-x86_64.iso ## Change the manjaro ISO image file to the one you downloaded
```
  5. Now insert your USB drive. Make sure it is empty, or empty it before continue. **The following steps WILL wipe away all content in your USB drive.** Cope and paste:
<br>
```
$ diskutil list ## Identify the USB drive
$ diskutil unmountDisk /dev/disk2 ## Unmount the USB drive, replacing '2' with the disk number of your USB drive.
$ sudo dd if=path/to/arch.iso of=/dev/rdisk2 bs=1m ## Transfer iso image to USB drive, replacing '2' with the disk number of your USB drive. Requires root password.
```

Now the ISO image has been copied into your USB drive.

## Procedure 3: Reboot your computer

Now restart and boot your computer to show all bootable devices available. For Macbooks, this is done by holding doen the 'options' key while restarting. For other laptops, please refer to your specific hardware instructions.