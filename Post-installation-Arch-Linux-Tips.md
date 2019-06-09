This page serves to provide useful tips when using Arch Linux (some of these would apply to Linux in general). It also provides some of my more personalised customisations of the gnome shell, that may also be of interest to you.

## NVIDIA GPU drivers

If your machine has NVIDIA drivers, kindly also check out this page for further information about installing NVIDIA proprietary drivers: https://wiki.archlinux.org/index.php/NVIDIA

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