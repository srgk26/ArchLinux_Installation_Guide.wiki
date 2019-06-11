This section provides tips on handling packages and system maintenance in general. Package managers are the core of every Linux distribution, and learning to use the package manager from the command line offers the best perspective into understanding Arch Linux, as well as exploiting Arch Linux's capabilities to its fullest.

# Additional software package installations

I will be installing some additional software packages that would be needed for my more personalised daily use:

```
## instaling additional packages from the pacman package manager
[user@pc ~]$ sudo pacman -S wget cmake npm tmux chromium atom julia r libreoffice-fresh-en-gb
```
The packages I downloaded:
* The 'wget' package allows user to download directly with a url link.
* The 'cmake' package allows user to compile sources that requires 'cmake'
* The 'npm' package is the default package manager for the Javascript runtime environment Node.js
* The 'tmux' package is a terminal multiplexer package that allows user to split terminal screens and sessions
* The 'chromium' package allows user to use the chromium browser for web surfing
* The 'atom' package is a text editor/IDE that I use for coding
* The 'julia' and 'r' packages are additional languages that I regularly employ
* The 'libreoffice-fresh-en-gb' package provides the libreoffice alternative to the proprietary MS office suite, the the 'fresh' version being the beta development version of the 'still' libreoffice version. 'en-gb' stands for the default language being British English.

If you would like to install all packages listed in a file, type:
```
[user@pc ~]$ sudo pacman -S $(cat install.txt) ## packages to install are listed in install.txt
```
This command would be useful to search for a package in the pacman official repository:

```
[user@pc ~]$ pacman -Ss [package] ## Replace 'package' with your package
```

# Pacman system maintenance

Arch Linux being a rolling release distribution, it is important to update your system regularly. Simply:
```
## System maintenance using the pacman package manager (only one of these 3 commands)
[user@pc ~]$ sudo pacman -Syu ## If running regularly (i.e. daily-every few days)--> synchronising all packages, refresh package lists, and perform system upgrade.
[user@pc ~]$ sudo pacman -Syyu ## If running after a long-time--> also forcing refresh of all package lists even if they are up to data
[user@pc ~]$ sudo pacman -Syyuu ## If running after a long time--> upgrading/downgrading relevant dependencies for further system support. Useful when change mirrors in /etc/pacman.d/mirrorlist.
```
# Arch User Repository(AUR) helper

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

During any AUR package installations with Yay, it would typically ask:
* Diffs to show? --> Typical response would be 'N'
* Packages to cleanBuild --> Typical response would be 'A'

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

In the event a package is not available in any of the debian/pacman repositories, it is possible it might be available in the linuxbrew formulae. Linuxbrew is the Linux version of the Homebrew package manager for Mac OS X. As Linuxbrew does not require root privileges either, this could also be used alongside Junest in unprivileged Linux systems.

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

Some required packages may not be available in either of the Pacman/Debian repositories, or in the Linuxbrew formulae. In this case, the only way to install the package would be to compile it from source. While the exact instructions to compile from source vary among sources, these are the typical steps to compile from source:

```
[user@pc ~]$ git clone [github-url.git] ## Clone git repository or download source code by other means
[user@pc ~]$ cd [source dir] ## Change working directory to where the source code is
[user@pc ~]$ ./configure ## Typically, there would be a 'configure' file in the source directory. This 'configure' file should be executed at this step.
[user@pc ~]$ make
[user@pc ~]$ make check ## Checks for errors
[user@pc ~]$ sudo make install
```

For unprivileged Linux users:

```
[user@pc ~]$ git clone [github-url.git] ## Clone git repository or download source code by other means
[user@pc ~]$ cd [source dir] ## Change working directory to where the source code is
[user@pc ~]$ ./configure --prefix=$HOME/.local ## Change prefix to a local directory for the file to be installed there instead.
[user@pc ~]$ make
[user@pc ~]$ make check ## Checks for errors
[user@pc ~]$ make install
```

In some instances, 'cmake' files instead of 'configure' file would be present. In this case, these are the typical steps to compile from source:

```
[user@pc ~]$ git clone [github-url.git] ## Clone git repository or download source code by other means
[user@pc ~]$ cd [source dir] ## Change working directory to where the source code is
[user@pc ~]$ mkdir build ## Make a new 'build' directory to store all the make files in
[user@pc ~]$ cd build ## Change working directory to the new 'build' directory
[user@pc ~]$ cmake .. ## Execute `cmake` for all the files in the higher directory
[user@pc ~]$ make
[user@pc ~]$ make check ## Checks for errors
[user@pc ~]$ sudo make install ## In unprivileged systems, simply 'make install' could also work. Otherwise, use Junest.
```