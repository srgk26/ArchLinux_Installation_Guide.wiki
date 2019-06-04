# Minimalistic Installation Instructions

This guide provides instructions for the very basic installation of Arch Linux on your system. To refer to my more personalised installation set of instructions, please refer to the 'Personalised Installation' wiki page. This could be useful if you would like more clarity and the configuration options available for Arch Linux installations.

Also, Windows users kindly note, procedures 1-3 are rather platform-specific to Mac OS X systems. While the desired goal at each procedure remains the same, the method would differ. Please feel free to refer to the links provided below and other alternative instructions for more detail to execute procedures 1-3. Procedures 4 onward would apply for both Mac OS X and Windows systems.

## Procedure 1: Partition hard-drive for Mac OS X to leave as much space as desired for GNU/Linux

Unfortunately, this procedure applies only for Mac OS X systems. For Windows OS, please look for alternative instructions to partition your hard drive and proceed to Procedure 2.

For Mac OS X:
  1. Press cmd + spacebar to open spotlight. Type to open 'Disk Utility'
  2. From the Disk Utility toolbar, click the 'View' button, and then select the 'Show All Devices' item from the dropdown menu.
  3. Click the main device of the computer to install Linux in. This would usually be disk0. Click on the 'Partition' tab. Click the '+' button and select size (as much as desired). Type 'To-delete' under Name. Select 'APFS' as the Format. Click 'Apply' to partition the disk. This partitioning process could take hours at times and the Mac could be unusable until complete. So please be patient and plan the partitioning beforehand.

## Procedure 2: Create ***Manjaro*** Installer USB drive

We will be installing Arch Linux on our systems by first installing Manjaro due to the much simpler installation that Manjaro installation provides, yet similar to Arch Linux. This will bypass problems in non-detection of WiFi during direct Arch Linux installation and easier installation of bootloader at the end.

  1. Go to https://manjaro.org/download/ --> choose your desktop environment --> download the ISO image file to your downloads folder.
  2. Now, we need to verify the ISO image with the GPG signature and create the Manjaro installer USB drive. Platform specific instructions are in:
https://wiki.manjaro.org/index.php?title=Check_a_Downloaded_ISO_Image_For_Errors
https://wiki.archlinux.org/index.php/USB_flash_installation_media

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
[manjaro-gnome manjaro]# cgdisk /dev/sda ## Shows all partitions for device 'sda', with options to add/delete/change partitions. Follow the instructions provided below.
```

  4. The following steps will be used to partition the device for Manjaro, Arch Linux and swap partition:
<div>
<ul>a. Use the arrow keys to navigate to the partition named 'To-delete' and click on [delete] to delete that partition. This creates free space over that partition.</ul>
<ul>b. Over the free space, perform the following:
<ul>Click on [New] and perform the following for 'Manjaro' partition:
<ul>1. For 'First sector:', simply press enter to choose the default.</ul>
<ul>2. For 'Size in sectors', enter 5GB (or as much space preferred - minimum is 5GB) and press enter.</ul>
<ul>3. For 'Hex code', simply press enter to choose the default.</ul>
<ul>4. For 'Enter new partition name', type 'Manjaro'.</ul></ul>
<ul>Click on [New] on the remaining free space to repeat for 'Arch Linux' partition:
<ul>1. For 'First sector:', simply press enter to choose the default.</ul>
<ul>2. For 'Size in sectors', enter 300GB (or as much/less space preferred - minimum is 5GB) and press enter.</ul>
<ul>3. For 'Hex code', simply press enter to choose the default.</ul>
<ul>4. For 'Enter new partition name', type 'Arch Linux'.</ul></ul>
<ul>Click on [New] on the remaining free space to repeat for swap partition (i.e. extra RAM for Linux systems):
<ul>1. For 'First sector:', simply press enter to choose the default.</ul>
<ul>2. For 'Size in sectors', enter 1GB (or as much/less space preferred) and press enter.</ul>
<ul>3. For 'Hex code', type '8200' and press enter.</ul>
<ul>4. For 'Enter new partition name', type 'Linux swap'.</ul></ul>
<ul>Click on [Write] to apply changes and type 'yes' to confirm.</ul></div>
<div><ul>c. To resize partitions instead, type <code>[manjaro-gnome manjaro]# cfdisk</code> and press [Resize] to resize partition. Press [Write] to apply these changes.</ul>
<ul>d. Type the following to activate the swap partition:

```
[manjaro-gnome manjaro]# mkswap /dev/sda5 ## Replace '5' with the number for the Linux swap partition
[manjaro-gnome manjaro]# swapon /dev/sda5 ## Replace '5' with the number for the Linux swap partition
```
<ul>e. Close the Terminal window.</ul></div>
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

After logging into Manjaro, type the following:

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
### During the installation of gnome-extra packages, I chose only these selections (avoiding all games): 1-4 7-8 10 14 17 21 25-26 29 31-34
[pc user]# genfstab -U /mnt >> /mnt/etc/fstab ## Generate fstab
[pc user]# arch-chroot /mnt ## Change root into the Arch Linux root partition
### If your machine has NVIDIA drivers, kindly also check out this page for further information about installing NVIDIA proprietary drivers: https://wiki.archlinux.org/index.php/NVIDIA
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
[root@pc /]# systemctl enable gdm.service NetworkManager.service ## Activate Gnome desktop environment, where gdm is Gnome's display manager, and the network manager for gnome
[root@pc /]# exit
[pc user]# pacman-mirrors --geoip && pacman -Syyu ## Return Manjaro's pacman mirrorlist
[pc user]# update-grub ## Updates current grub bootloader to look for newly installed Arch Linux OS using os-prober and add it to /boot/grub/grub.cfg
[pc user]# umount -R /mnt ## unmount Arch Linux partition
### If you would like to change the ordering of the entries displayed on the grub main menu upon reboot, manually rearrange 'menuentry ...' in /boot/grub/grub.cfg
[pc user]# reboot ## system reboot
```

Upon reboot, Click on the same EFI partition as for Manjaro, type the password for decryption, and select Arch Linux in the grub menu to boot.

The procedure above makes use of the already installed grub bootloader by Manjaro. If you would like to use encrypted systemd-boot EFI boot partition instead, perform these additional steps:

```
[pc user]# cgdisk /dev/sda ## Create a 512MB EFI partition (Hex code: EF00) named 'Arch Linux EFI Partition'
[pc user]# cryptsetup -yv luksFormat /dev/sda4 ## Encrypting Arch Linux Partition, type password used for decryption
[pc user]# cryptsetup luksOpen /dev/sda4 cryptroot ## Decrypt and open Arch Linux Partition
[pc user]# mkfs.ext4 /dev/mapper/cryptroot
[pc user]# mount /dev/mapper/cryptroot /mnt
[pc user]# mkfs.vfat /dev/sda6 ## Replacing '6' with number for Arch Linux EFI Partition, configuring partition into vfat32 file system
[pc user]# mkdir /mnt/boot
[pc user]# mount /dev/sda6 /mnt/boot ## Replacing '6' with number for Arch Linux EFI Partition, mounting EFI partition

### After arch-chroot into Arch Linux root partition:
[root@pc /]# bootctl-install ## Installing systemd-boot bootloader
[root@pc /]# vim /boot/loader/loader.conf ## Edit Arch Linux EFI boot loader configuration
default arch
timeout 5

[root@pc /]# mkdir /boot/loader/entries
[root@pc /]# vim /boot/loader/entries/arch.conf ## Edit Arch Linux EFI boot loader configuration
title Arch Linux
linux /vmlinuz-linux
initrd /initramfs-linux.img
options root=PARTUUID=<insert PARTUUID of sda4 here without quotation marks> rw ## tip: In vim, press esc + `:r! blkid` to get blkid

### Continue with the remaining procedures from above.
```

Log into Arch Linux Gnome desktop with:
<ul>username: root</ul>
<ul>password: <i>your password</i></ul>

Then perform the following to add users and grant them sudo access:
  1. Open account settings from the top right corner of the screen. Add users (standard or administrator) and passwords.
  2. Add users to the sudoers file to give them root permission:

```
[root@pc /]# vim /etc/sudoers ## Edit sudoers file
### Add individual users just below `root ALL=(ALL) ALL` by adding the following:
user ALL=(ALL) ALL ## Replace user with the username
```
User account tips:
  1. While a user added to the sudoers file will be able to make sudo commands using the user's password, root password is required to access the root account or when typing `su`.
  2. Unless root, a sudoer making system wide changes (e.g. `systemctl enable x.service`) will require all other admin users' passwords too.
  3. It is best advised to keep actions as a root user to a minimum and switch over to your user account instead.

Arch Linux tips:
  1. Arch Linux being a rolling release distribution, it is important to update your system regularly. Simply:
```
[user@pc ~]$ sudo pacman -Syu ## If running regularly (i.e. daily-every few days), synchronising all packages, refresh package lists, and perform system upgrade.
[user@pc ~]$ sudo pacman -Syyu ## If running after a long-time, also forcing refresh of all package lists even if they are up to data
[user@pc ~]$ sudo pacman -Syyuu ## If running after a long time, upgrading/downgrading relevant dependencies for further system support. Useful when change mirrors in /etc/pacman.d/mirrorlist.
```
  2. Arch User Repository (AUR) offers community packages. While it allows more options, care should also be taken in installing them as some of them may be corrupted, not maintained, or have conflicting dependencies. A tool called 'AUR helper' may be useful in installing AUR packages. A popular AUR helper is 'Yay'. This is the installation and usage instructions for 'Yay'

```
## Installation of Yay
[user@pc ~]$ git clone https://aur.archlinux.org/yay.git
[user@pc ~]$ cd yay
[user@pc ~]$ makepkg -si

## Basic usage of Yay
[user@pc ~]$ yay -Ss <package-name> ## Search an application through Yay in AUR
[user@pc ~]$ yay -S <package-name> ## Install AUR package
[user@pc ~]$ yay -Yc ## Clean unneeded dependencies
[user@pc ~]$ yay -Syu --devel --timeupdate ## Perform system upgrade, but also check for development package updates and use PKGBUILD modification time (not version number) to determine update.
```