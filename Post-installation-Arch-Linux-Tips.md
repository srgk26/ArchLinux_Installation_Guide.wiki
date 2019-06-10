This page serves to provide useful tips when using Arch Linux (some of these would apply to Linux in general) post installation. It also provides some of my more personalised customisations of the gnome shell, that may also be of interest to you.

This page applies only after logging into Arch Linux with your admin user account with root privileges (though some also applies for user accounts without root privileges).

# NVIDIA GPU drivers

If your machine has NVIDIA drivers, kindly also check out this page for further information about installing NVIDIA proprietary drivers: https://wiki.archlinux.org/index.php/NVIDIA

# User accounts

General user account tips:
  1. While a user added to the sudoers file will be able to make sudo commands using the user's password, root password is required to access the root account or when typing `[user@pc ~]$ su`.
  2. Unless root, a sudoer making system wide changes (e.g. `[user@pc ~]$ sudo systemctl enable x.service`) will require all other admin users' passwords too.
  3. It is best advised to keep actions as a root user to a minimum and switch over to your user account instead. Using Linux as a root user is dangerous. Any accidental error could be catastrophic. Furthermore, any security breaches or computer hacks while using Linux as root could make system-wide damage to your computer.

User account managements from terminal:

```
[user@pc ~]$ sudo useradd -m -G wheel -s /bin/bash [user] ## Add a new user with root privileges
[user@pc ~]$ sudo useradd -m -s /bin/bash [user] ## Add a new user without root privileges
[user@pc ~]$ sudo usermod -aG wheel [existing_non-wheel user] ## Give root privileges to an existing user without root privileges
[user@pc ~]$ sudo passwd ## Add/change password for root
[user@pc ~]$ sudo passwd [user] ## Add/change password for user
```
# Additional software package installations

I will be installing some additional software packages that would be needed for my more personalised daily use:

```
## instaling additional packages from the pacman package manager
[user@pc ~]$ sudo pacman -S wget cmake tmux chromium atom julia r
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
[user@pc ~]$ git clone https://aur.archlinux.org/yay.git ## Cloning the 'yay' AUR git into home directory
[user@pc ~]$ cd yay ## Change working directory into the 'yay' directory
[user@pc yay]$ makepkg -si ## Building the 'yay' AUR package into the system
[user@pc yay]$ cd ~ && rm -rf yay ## Changing back to home directory and deleting 'yay' directory

## Basic usage of Yay
[user@pc ~]$ yay -Ss <package-name> ## Search an application through Yay in AUR
[user@pc ~]$ yay -S <package-name> ## Install AUR package
[user@pc ~]$ yay -Yc ## Clean unneeded dependencies
[user@pc ~]$ yay -Syu --devel --timeupdate ## Perform system upgrade, but also check for development package updates and use PKGBUILD modification time (not version number) to determine update.
```

# Introducing Junest - lightweight, portable Arch Linux distribution that runs WITHOUT root access

Junest is an Arch Linux distribution that can be used in another Linux environment where you don't have root privileges, to install/remove packages and perform other functions as a fake root user. This essentially bypasses the need to reply on the system administrator for certain extra features, or to compile sources when necessary.

This is the link to the Junest page: https://github.com/fsquillace/junest

There are 3 parts to using Junest:
  1. Downloading Junest and building system image from current Arch Linux system
  2. Downloading Junest on the unprivileged Linux system
  3. Installing Junest on the unprivileged Linux system using the system image previously built

### Installing Junest and building system image from current Arch Linux system

In your current Arch Linux setup:

```
## Downloading Junest
[user@pc ~]$ sudo pacman -Syu ## Perform system update first to build the latest system image
[user@pc ~]$ sudo pacman -S arch-install-scripts
[user@pc ~]$ git clone git://github.com/fsquillace/junest ~/.local/share/junest

## Add this line to ~/.bashrc
export PATH=~/.local/share/junest/bin:$PATH

## Build system image
[user@pc ~]$ junest -b -n
```
The resulting 'junest-x86_64.tar.gz' file is the junest system image that you built from your current system. This system image can be used in your other Linux systems to install junest.

### Installing Junest in your unprivileged Linux system

Firstly, get the previously built junest system image into this new, unprivileged Linux system environment by file transfer or other means.

Type the following to install junest on the unprivileged Linux system:

```
## Downloading Junest
[guest@pc ~]$ git clone git://github.com/fsquillace/junest ~/.local/share/junest

## Add this line to ~/.bashrc
export PATH=~/.local/share/junest/bin:$PATH

## Installing Junest
[guest@pc ~]$ junest -i junest-x86_64.tar.gz ## This junest-x86_64.tar.gz is the system image you built
```

All the junest files and the packages installed by junest are saved in ~/.junest directory. This is the basic usage of junest:

'''
[guest@pc ~]$ junest ## Basic usage without fake root access
[guest@pc ~]$ junest -f ## More advanced usage with fake root access, for example when installing/removing packages
'''
# Compiling debian packages into Arch Linux

Occasionally, some packages may be available in the Debian package repository and not in Arch Linux. Having the largest share of Linux users, it is very likely that some packages were specifically built for Debian, which have not been made available to Arch Linux either officially, or in the AUR. In this case, the debian package itself may be downloaded and installed into the Arch Linux environment with these instructions:

```
## Firstly, download the debian package into the Arch Linux home directory
[user@pc ~]$ yay -S debtap ## Install debtap package from AUR
[user@pc ~]$ debtap [package.deb] ## Replace package.deb with your debian package
[user@pc ~]$ sudo pacman -U [package.pkg] ## Replace package.pkg with the newly created package.pkg
```
# Linuxbrew

In the event a package is not available in any of the debian/pacman repositories, it is possible it might be available in the linuxbrew formulas. Linuxbrew is the Linux version of the Homebrew package manager for Mac OS X. As Linuxbrew does not require root privileges either, this could also be used alongside Junest in unprivileged Linux systems.

This is the URL link for Linuxbrew: https://docs.brew.sh/Homebrew-on-Linux
To install and use Linuxbrew, type:

```
## Instal linuxbrew
[user@pc ~]$ sh -c "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install.sh)"

## Basic linuxbrew usage
[user@pc ~]$ brew install [package] ## Install package
[user@pc ~]$ brew reinstall [package] ## Reinstall package
[user@pc ~]$ brew update [package] ## Update package
```

# Compiling from source

Some required packages may not be available in either of the Pacman/Debian repositories, or in the Linuxbrew formulas. In this case, the only way to install the package would be to compile it from source. While the exact instructions to compile from source vary among sources, these are the typical steps to compile from source:

```
[user@pc ~]$ git clone [github-url.git] ## Clone git repository or download source code by other means
[user@pc ~]$ cd [source dir] ## Change working directory to where the source code is
[user@pc ~]$ ./configure ## Typically, there would be a 'configure' file in the source directory. This 'configure' file should be executed at this step.
[user@pc ~]$ make
[user@pc ~]$ sudo make install ## In unprivileged systems, simply 'make install' could also work. Otherwise, use Junest.
```

In some instances, 'cmake' files instead of 'configure' file would be present. In this case, these are the typical steps to compile from source:

```
[user@pc ~]$ git clone [github-url.git] ## Clone git repository or download source code by other means
[user@pc ~]$ cd [source dir] ## Change working directory to where the source code is
[user@pc ~]$ mkdir build ## Make a new 'build' directory to store all the make files in
[user@pc ~]$ cd build ## Change working directory to the new 'build' directory
[user@pc ~]$ cmake .. ## Execute `cmake` for all the files in the higher directory
[user@pc ~]$ make
[user@pc ~]$ sudo make install ## In unprivileged systems, simply 'make install' could also work. Otherwise, use Junest.
```