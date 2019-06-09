This page serves to provide useful tips when using Arch Linux (some of these would apply to Linux in general) post installation. It also provides some of my more personalised customisations of the gnome shell, that may also be of interest to you.

This page applies only after logging into Arch Linux with your admin user account with root privileges (though some also applies for user accounts without root privileges).

# NVIDIA GPU drivers

If your machine has NVIDIA drivers, kindly also check out this page for further information about installing NVIDIA proprietary drivers: https://wiki.archlinux.org/index.php/NVIDIA

# General usage tips

User accounts:
  1. While a user added to the sudoers file will be able to make sudo commands using the user's password, root password is required to access the root account or when typing `su`.
  2. Unless root, a sudoer making system wide changes (e.g. `systemctl enable x.service`) will require all other admin users' passwords too.
  3. It is best advised to keep actions as a root user to a minimum and switch over to your user account instead. Using Linux as a root user is dangerous. Any accidental error could be catastrophic. Furthermore, any security breaches or computer hacks while using Linux as root could make system-wide damage to your computer.

# Additional software package installations

I will be installing some additional software packages that would be needed for my more personalised daily use:

```
## instaling additional packages from the pacman package manager
[user@s-pc ~]$ sudo pacman -S wget cmake tmux chromium atom julia r
```
The packages I downloaded:
* The 'wget' package allows user to download directly with a url link.
* The 'cmake' package allows user to compile sources that requires 'cmake'
* The 'tmux' package is a terminal multiplexer package that allows user to split terminal screens and sessions
* The 'chromium' package allows user to use the chromium browser for web surfing
* The 'atom' package is a text editor/IDE that I use for coding
* The 'julia' and 'r' packages are additional languages that I regularly employ

Arch Linux being a rolling release distribution, it is important to update your system regularly. Simply:
```
## System maintenance using the pacman package manager (only one of these 3 commands)
[user@pc ~]$ sudo pacman -Syu ## If running regularly (i.e. daily-every few days)--> synchronising all packages, refresh package lists, and perform system upgrade.
[user@pc ~]$ sudo pacman -Syyu ## If running after a long-time--> also forcing refresh of all package lists even if they are up to data
[user@pc ~]$ sudo pacman -Syyuu ## If running after a long time--> upgrading/downgrading relevant dependencies for further system support. Useful when change mirrors in /etc/pacman.d/mirrorlist.
```

In addition to the Arch Linux official package repository, Arch User Repository (AUR) offers community packages. While it allows more options, care should also be taken in installing them as some of them may be corrupted, not maintained, or have conflicting dependencies. A tool called 'AUR helper' may be useful in installing AUR packages and all its dependencies, while also managing those dependencies for you. A popular AUR helper is 'Yay'. This is the installation and usage instructions for 'Yay':
```
## Installation instructions for yay
[user@s-pc ~]$ git clone https://aur.archlinux.org/yay.git ## Cloning the 'yay' AUR git into home directory
[user@s-pc ~]$ cd yay ## Change working directory into the 'yay' directory
[user@s-pc yay]$ makepkg -si ## Building the 'yay' AUR package into the system
[user@s-pc yay]$ cd ~ && rm -rf yay ## Changing back to home directory and deleting 'yay' directory

## Basic usage of Yay
[user@pc ~]$ yay -Ss <package-name> ## Search an application through Yay in AUR
[user@pc ~]$ yay -S <package-name> ## Install AUR package
[user@pc ~]$ yay -Yc ## Clean unneeded dependencies
[user@pc ~]$ yay -Syu --devel --timeupdate ## Perform system upgrade, but also check for development package updates and use PKGBUILD modification time (not version number) to determine update.
```