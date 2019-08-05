# Arch Linux Installation Instructions

This guide provides instructions for the very basic installation of Arch Linux on your system. We will be installing Arch Linux on our systems by first installing Manjaro due to the much simpler installation that Manjaro installation provides, yet similar to Arch Linux. This will bypass problems in the non-detection of WiFi during direct Arch Linux installation and easier installation of grub bootloader at the end.

Also, I would argue of the benefits of having Manjaro installed as a backup distribution. For a start, while Arch Linux is still a stable distribution if system maintenance is properly carried out routinely, it is still a rolling release distribution. In the event of any system failure, or any other problem that may arise with Arch Linux use, it will be possible to access data stored in the Arch Linux partition via Manjaro. It will also be easier to rectify any problems via Manjaro as well.

# Windows and current Linux users

While procedures 1-3 are rather platform-specific to Mac OS X systems, the objectives remain the same regardless of your current platform. The basic idea for procedures 1-3 is:

  1. Partition hard drive to leave free space for linux
  2. Create bootable USB drive containing the Manjaro live media installation ISO image
  3. Reboot computer

### For current Linux users

For current Linux users, the initial steps are much more straightforward. You could install Arch Linux directly from within your current Linux distribution (feel free to install Manjaro too if you wish). The only requirements are:

  1. Download 'arch-install-scripts' from your native OS's package manager
  2. Allocate a partition of the default type 'Linux Filesystem' for Arch Linux. Using `$ sudo cgdisk /dev/sdx` is recommended. Have a look at procedure 2 for a better idea if you wish.
  3. Reboot your system with `$ sudo reboot` for the partitioning changes to take effect.

Also, if you are not using a pacman-based distribution, kindly have a look at: https://wiki.archlinux.org/index.php/Install_from_existing_Linux for your OS-specific tweaks to aid in the installation process.

After which, feel free to proceed directly to procedure 5, tweaking some of the steps as required.

### For current Windows users

**This is only a rough guide of the procedures as the exact Windows procedures differ between Windows versions and among computer manufacturers. Also follow the guidelines of procedures 1-3 to understand better the requirements.**

  1. Use the 'Computer Management Tool' to partition your hard drive, allocating as much free space as possible for Linux installation later.
  2. Download Manjaro ISO image for your desktop environment from https://manjaro.org/download/.
  3. Use 3rd party software applications like 'Rufus' to create a bootable USB image of the Manjaro ISO file.
  4. Restart your computer. Depending on your Windows version, this is either by holding the 'shift' key (Windows 8/10) or the 'F8' key (earlier Windows versions) during computer restart. This should open up the 'Advanced Startup Options' menu (or similar to earlier versions of Windows). Select your USB device to launch.

# System76 computer users

Users using system76 wishing to install Arch Linux, this article would also be of use to take note during the installation procedure:

https://ebobby.org/2018/07/15/archlinux-on-oryp4/

Mainly, you would need to set up your boot partition on the `/boot/efi` esp (EFI system partition), instead of `/boot` esp mount point, simply because System76's firmware updates recognise only the `/boot/efi` esp. 

## Procedure 1: Partition hard drive for Mac OS X to leave as much space as desired for GNU/Linux

For Mac OS X:
  1. Press cmd + spacebar to open spotlight. Type to open 'Disk Utility'
  2. From the Disk Utility toolbar, click the 'View' button, and then select the 'Show All Devices' item from the dropdown menu.
  3. Click the main device of the computer to install Linux in. This would usually be disk0. Click on the 'Partition' tab. Click the '+' button and select size (as much as desired). Type 'To-delete' under Name. Select 'APFS' as the Format. Click 'Apply' to partition the disk. This partitioning process could take hours at times and the Mac could be unusable until complete. So please be patient and plan this partitioning beforehand.

## Procedure 2: Create ***Manjaro*** Installer USB drive

  1. Go to https://manjaro.org/download/ --> choose your desktop environment --> download the ISO image file to your downloads folder.
  2. Now, we need to verify the ISO image with the GPG signature and create the Manjaro installer USB drive. Platform specific instructions are in:
<ul>https://wiki.manjaro.org/index.php?title=Check_a_Downloaded_ISO_Image_For_Errors</ul>
<ul>https://wiki.archlinux.org/index.php/USB_flash_installation_media</ul>

<strong>The following are for Mac OS X systems only. For Windows, kindly look in the links above.</strong>

  3. Press cmd + spacebar to open spotlight. Type to open 'Terminal'.
  4. To check the GPG signature of the ISO image, copy and paste:

*Note: Do not copy either the '$' or the '#' that comes in front of the code, or the user/pc identifier before these. $ signifies non-root user, # signifies root user. # at the end of code signifies comment character.*

```
PCs-MacBook-Pro:~ user$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" ## Install Homebrew package manager for OS X
PCs-MacBook-Pro:~ user$ brew install coreutils ## Install coreutils package for the sha256sum command
PCs-MacBook-Pro:~ user$ cd ~/Downloads ## Change directory to the downloads folder
PCs-MacBook-Pro:Downloads user$ sha1sum manjaro-gnome-18.0.4-stable-x86_64.iso ## Replace the name of the Manjaro ISO image file with the one you downloaded
```

  5. The above process would have printed a public key. Visually check if this key is the same as the SHA1 key printed in the Manjaro downloads page. For Gnome, this page is: https://manjaro.org/download/gnome/. If the 2 keys match, proceed to the next step. 
  6. Now insert your USB drive. Make sure it is empty, or empty it before continue. **The following steps WILL wipe away all content in your USB drive.** To create a bootable USB device with the Manjaro installation live media, copy and paste:

```
PCs-MacBook-Pro:Downloads user$ diskutil list ## Identify the USB drive
PCs-MacBook-Pro:Downloads user$ diskutil unmountDisk /dev/disk2 ## Unmount the USB drive, replacing '2' with the disk number of your USB drive.
PCs-MacBook-Pro:Downloads user$ sudo dd if=./manjaro-gnome-18.0.4-stable-x86_64.iso of=/dev/rdisk2 bs=1m ## Transfer iso image to USB drive, replacing '2' with the disk number of your USB drive and the name of the Manjaro ISO image file to the one you downloaded. Requires root password.
```

Now the ISO image has been copied into your USB drive.

## Procedure 3: Reboot your computer

Now restart and boot your computer to show all bootable devices available. For Macbooks, this is done by holding down the 'options' key while restarting. For other laptops, please refer to your specific hardware instructions.

When all the bootable devices are displayed, click to open the bootable USB device.

## Procedure 4: Installing Manjaro on computer

From this point onwards, all procedures remain exactly the same for Windows and Mac systems as all operations will now be run under Linux.

  1. Enter Manjaro live environment by navigating to the "Boot: Manjaro.x86_64 gnome" option and press enter.
  2. Click 'Menu' toolbar at the top-left corner of the screen --> open 'Settings' --> connect to WiFi --> exit.
  3. Open 'Terminal' from the sidebar. Type the following:

```
[manjaro@manjaro-gnome ~]$ su ## Change to root user
[manjaro-gnome manjaro]# lsblk ## View all devices. Identify the device where Manjaro will be installed. This is usually 'sda'.
[manjaro-gnome manjaro]# fdisk -l ## This is another way to view all devices.
[manjaro-gnome manjaro]# cgdisk /dev/sda ## Shows all partitions for device 'sda', with options to add/delete/change partitions. Follow the instructions provided below.
```

  4. The following steps will be used to partition the device for Manjaro, Arch Linux and swap partition:
<div>
<ul>a. Use the arrow keys to navigate to the partition named 'To-delete' and click on [delete] to delete that partition. This creates free space over that partition.</ul>
<ul>b. Over the free space, perform the following:
<ul>Click on [New] and perform the following for 'Manjaro' partition:
<ul>1. For 'First sector:', simply press enter to choose the default.</ul>
<ul>2. For 'Size in sectors', enter 10GB (or as much space preferred - minimum is 10GB) and press enter.</ul>
<ul>3. For 'Hex code', simply press enter to choose the default.</ul>
<ul>4. For 'Enter new partition name', type 'Manjaro'.</ul></ul>
<ul>Click on [New] on the remaining free space to repeat for 'Arch Linux' partition:
<ul>1. For 'First sector:', simply press enter to choose the default.</ul>
<ul>2. For 'Size in sectors', enter 300GB (or as much/less space preferred - minimum is 10GB) and press enter.</ul>
<ul>3. For 'Hex code', simply press enter to choose the default.</ul>
<ul>4. For 'Enter new partition name', type 'Arch Linux'.</ul></ul>
<ul>Click on [New] on the remaining free space to repeat for swap partition (i.e. extra RAM for Linux systems):
<ul>1. For 'First sector:', simply press enter to choose the default.</ul>
<ul>2. For 'Size in sectors', enter 1GB (or as much/less space preferred) and press enter.</ul>
<ul>3. For 'Hex code', type '8200' and press enter.</ul>
<ul>4. For 'Enter new partition name', type 'Linux swap'.</ul></ul>
<ul>Click on [Write] to apply changes and type 'yes' to confirm.</ul></div>
<div><ul>c. Type the following to activate the swap partition:

```
[manjaro-gnome manjaro]# mkswap /dev/sda5 ## Replace '5' with the number for the Linux swap partition
[manjaro-gnome manjaro]# swapon /dev/sda5 ## Replace '5' with the number for the Linux swap partition
```
<ul>d. Close the Terminal window.</ul></div>
<div>5. In the welcome window, click 'Launch installer' to launch the installer.</div>
<div>6. Choose your timezone, keyboard layout and language</div>
  7. Partition your device by performing the following:
<div><ul>a. Click on the 'Replace a partition' option.</ul>
<ul>b. Click on the 'Encrypt system'. Enter your passphrase used to unlock the encryption.</ul>
<ul>c. Select the 'Manjaro' disk to install Manjaro in.</ul>
<ul>d. Click next. Create username and password to log into Manjaro account. Also select the option for 'Use the same password for the administrator account'. Otherwise, create a new password for the root account.</ul>
<ul>e. Click next. <strong>Check all details very carefully</strong>,especially so a wrong partition is not selected to be erased. Click 'Install'.</ul></div>
  8. Once installation is complete, click 'Restart now' to reboot computer.

## Procedure 5: Installing Arch Linux from within Manjaro

Similar to booting into the Manjaro installer USB, now boot into the newly created 'EFI' partition containing the Manjaro installation. Before seeing the main main however, there would first be a prompt asking for de-encryption passphrase before continue. Enter passphrase (*tip: reboot computer instead if passphrase is entered once wrongly*) and log into Manjaro.

After logging into Manjaro, open up terminal (located on the sidebar) and type the following:

```
[user@pc ~]$ su ## Type root password to perform operations as root user
[pc user]# pacman -S arch-install-scripts vim ## Install necessary functionalities to install Arch Linux and vim text editor
[pc user]# fdisk -l ## Identify device for Arch Linux install.
[pc user]# mkfs.ext4 /dev/sda4 ## Replace '4' with the number for Arch Linux partition, configuring partition into ext4 type file system.
[pc user]# mount /dev/sda4 /mnt ## Mount Arch Linux partition onto /mnt
[pc user]# vim /etc/pacman.d/mirrorlist ## Edit pacman mirror list from https://www.archlinux.org/mirrorlist/all/https/ to reflect appropriate mirrorlist for Arch Linux
## Country : United_Kingdom
Server = https://archlinux.uk.mirror.allworldit.com/archlinux/$repo/os/$arch
Server = https://mirror.bytemark.co.uk/archlinux/$repo/os/$arch
Server = https://www.mirrorservice.org/sites/ftp.archlinux.org/$repo/os/$arch
Server = https://mirror.netweaver.uk/archlinux/$repo/os/$arch
Server = https://mirrors.ukfast.co.uk/sites/archlinux.org/$repo/os/$arch

[pc user]# pacstrap -i /mnt base base-devel vim gnome gnome-extra broadcom-wl ## Replace gnome/gnome-extra with your desktop environment of choice
### For other desktop environments, also install 'sddm' or similar. Kindly refer to https://wiki.archlinux.org/index.php/Display_manager for more information
### During the installation of gnome-extra packages, I chose only these selections (avoiding all games): 1-4 7-8 10 14 17 21 25-26 29 31-34
[pc user]# genfstab -U /mnt >> /mnt/etc/fstab ## Generate fstab
[pc user]# arch-chroot /mnt ## Change root into the Arch Linux root partition
[root@pc /]# ln -sf /usr/share/zoneinfo/Europe/London /etc/localtime ## Change Europe/London to your location, setting location
[root@pc /]# hwclock --systohc ## Set local timezone
[root@pc /]# vim /etc/locale.gen ## Uncomment the languages desired
en_GB.UTF-8 UTF-8

[root@pc /]# locale-gen ## generate locales
[root@pc /]# vim /etc/locale.conf ## Creating locale configuration file with your language of choice
LANG=en_GB.UTF-8

[root@pc /]# vim /etc/vconsole.conf ## If you would like to change keyboard layout
KEYMAP=de-latin1 ## Example keyboard layout

[root@pc /]# vim /etc/hostname ## Create hostname file for network configuration
ArchLinux

[root@pc /]# vim /etc/hosts ## Add matching entries
127.0.0.1       localhost
::1             localhost
127.0.1.1       ArchLinux.localdomain   ArchLinux

[root@pc /]# passwd ## Set root password
[root@pc /]# visudo ## Uncomment this line (line 82); allow users to be added to the group 'wheel', which grants them sudo permissions
%wheel ALL=(ALL) ALL

[root@pc /]# useradd -m -G wheel -s /bin/bash [user] ## Replace [user] with your username. This commands creates a user account with sudo privileges (since this account is added to the group 'wheel')
[root@pc /]# passwd [user] ## Replace [user] with your username. This command allows you to set your password for your account.
[root@pc /]# systemctl enable gdm.service NetworkManager.service ## Activate Gnome desktop environment, where gdm is Gnome's display manager, and the network manager for gnome. For other desktop environments, replace 'gdm.service' with 'sddm.service' instead.
[root@pc /]# exit
[pc user]# pacman-mirrors --geoip && pacman -Syyu ## Return Manjaro's pacman mirrorlist
[pc user]# umount -R /mnt ## unmount Arch Linux partition
[pc user]# update-grub ## Updates current grub bootloader to look for newly installed Arch Linux OS using os-prober and add it to /boot/grub/grub.cfg
### If you would like to change the default timeout options, manually change the timeout (say '5' to '10') in /etc/default/grub
### BE VERY CAREFULL WITH THIS STEP - ERRORS WOULD MESS UP BOOTUP. If you would like to change the ordering of the entries displayed on the grub main menu upon reboot, manually rearrange 'menuentry ...' in /boot/grub/grub.cfg (lines 174-243 & 248-283)
[pc user]# reboot ## system reboot
```

Upon reboot, click on the same EFI partition as for Manjaro, type the password for decryption, and select Arch Linux in the grub menu to boot. Use your username and password to login, and you are good to go!

### Using systemd-boot instead of grub for installation

The procedure above makes use of the already installed grub bootloader by Manjaro. If you would like to use encrypted systemd-boot EFI boot partition instead, perform these additional steps:

```
[pc user]# cgdisk /dev/sda ## Create a 512MB EFI partition (Hex code: EF00) named 'EFI System Partition'
[pc user]# cryptsetup -yv luksFormat /dev/sda3 ## Encrypting Arch Linux Partition, type password used for decryption
[pc user]# cryptsetup luksOpen /dev/sda3 cryptroot ## Decrypt and open Arch Linux Partition
[pc user]# mkfs.ext4 /dev/mapper/cryptroot
[pc user]# mount /dev/mapper/cryptroot /mnt
[pc user]# mkfs.vfat /dev/sda1 ## Replacing '1' with number for Arch Linux EFI Partition, configuring partition into vfat32 file system
[pc user]# mkdir /mnt/boot
[pc user]# mount /dev/sda1 /mnt/boot ## Replacing '1' with number for Arch Linux EFI Partition, mounting EFI partition

### After arch-chroot into Arch Linux root partition:
[root@pc /]# bootctl install ## Installing systemd-boot bootloader
[root@pc /]# vim /boot/loader/loader.conf ## Edit Arch Linux EFI boot loader configuration
default arch
timeout 5

[root@pc /]# vim /boot/loader/entries/arch.conf ## Edit Arch Linux EFI boot loader configuration
title Arch Linux Encrypted
linux /vmlinuz-linux
initrd /initramfs-linux.img
options rw cryptdevice=UUID=<insert UUID of sda3 here without quotation marks>:cryptroot root=/dev/mapper/cryptroot ## tip: In vim, press esc + `:r! blkid` to get blkid

[root@pc /]# vim /etc/mkinitcpio.conf (line 52) --> add hook
...............................
... keyboard **encrypt** fsck)

[root@pc /]# mkinitcpio -p linux ## Installs initramfs/vmlinuz-linux images onto /boot
[root@pc /]# mkdir /etc/pacman.d/hooks
[root@pc /]# vim /etc/pacman.d/hooks/100-systemd-boot.hook ## Automatically updates systemd-boot
[Trigger]
Type = Package
Operation = Upgrade
Target = systemd

[Action]
Description = Updating systemd-boot
When = PostTransaction
Exec = /usr/bin/bootctl update

### Continue with the remaining procedures from above.
```
To use unencrypted systemd-boot EFI boot partition, perform these additional steps instead:

```
[pc user]# cgdisk /dev/sda ## Create a 512MB EFI partition (Hex code: EF00) named 'EFI System Partition'
[pc user]# mkfs.ext4 /dev/sda3
[pc user]# mount /dev/sda3 /mnt
[pc user]# mkfs.vfat /dev/sda1 ## Replacing '1' with number for Arch Linux EFI Partition, configuring partition into vfat32 file system
[pc user]# mkdir /mnt/boot
[pc user]# mount /dev/sda1 /mnt/boot ## Replacing '1' with number for Arch Linux EFI Partition, mounting EFI partition

### After arch-chroot into Arch Linux root partition:
[root@pc /]# bootctl install ## Installing systemd-boot bootloader
[root@pc /]# vim /boot/loader/loader.conf ## Edit Arch Linux EFI boot loader configuration
default arch
timeout 5

[root@pc /]# vim /boot/loader/entries/arch.conf ## Edit Arch Linux EFI boot loader configuration
title Arch Linux
linux /vmlinuz-linux
initrd /initramfs-linux.img
options root=PARTUUID=<insert PARTUUID of sda3 here without quotation marks> rw ## tip: In vim, press esc + `:r! blkid` to get blkid

[root@pc /]# mkdir /etc/pacman.d/hooks
[root@pc /]# vim /etc/pacman.d/hooks/100-systemd-boot.hook ## Automatically updates systemd-boot
[Trigger]
Type = Package
Operation = Upgrade
Target = systemd

[Action]
Description = Updating systemd-boot
When = PostTransaction
Exec = /usr/bin/bootctl update

### Continue with the remaining procedures from above.
```