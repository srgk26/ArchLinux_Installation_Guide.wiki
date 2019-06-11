# Table of Contents
**Introduction**
<br>**Main content:**
* [Linux terminal guide](https://github.com/srgk26/ArchLinux_Installation_Guide/wiki/Linux-Terminal-Guide) --> Short guide to the Linux terminal
* [Arch Linux Installation](https://github.com/srgk26/ArchLinux_Installation_Guide/wiki/Arch-Linux-Installation-via-Manjaro) --> Complete Arch Linux installation instructions
* [Package & System Management](https://github.com/srgk26/ArchLinux_Installation_Guide/wiki/Post-installation-Package-&-System-Management) --> Tips of system and package management, using Arch Linux in unprileged systems, compiling packages from source, and more
* [General usage & Customisations](https://github.com/srgk26/ArchLinux_Installation_Guide/wiki/Post-installation-General-Arch-Linux-Usage-&-Customisations) --> General tips on using Arch Linux and the various customisations of the desktop that you may find useful.

# Introduction

Welcome to the ArchLinux Installation Guide wiki!

Thank you for taking your time to read this. While this tutorial serves to be as comprehensive as possible, it also serves to be a more compact version of the [ArchWiki](https://wiki.archlinux.org) page. While I would definitely encourage you to read the ArchWiki, it may be daunting for new users, especially the page for installation instruction.

While much of the content of this installation instructions make use of the the ArchWiki and various other sources cited in the footnote of this wiki, it also takes a unique approach of installing Arch Linux by first installing Manjaro instead. The main advantage is installing Arch Linux directly would require ethernet cable for the internet access needed to install Arch Linux on to the system. Users without ethernet access would find it much more difficult getting WiFi drivers working in the initial steps of the installation process. Installing Manjaro gets around this problem by installing all the necessary drivers when installing Manjaro.

Also, installing and using Manjaro serves as a stepping stone to intalling the more difficult Arch Linux. It provides you some experience in using Linux on your desktop using a distribution that is equally user friendly while being very similar to Arch Linux itself, using the same pacman package manager for installing packages. Manjaro installation also takes care of installing the GRUB bootloader, which makes the bootloader setup for Arch Linux easier towards the end of the installation process as well. Furthermore, I would argue that having an extra partition for Manjaro would always be handy to access the Arch Linux partition in the event of any technical failures  that need remote intervention.

While this tutorial is designed for beginners and more advanced Linux users alike, it would help for beginners to the Linux terminal to also take a look at the [guide to the Linux terminal](https://github.com/srgk26/ArchLinux_Installation_Guide/wiki/Linux-Terminal-Guide).

I would also strongly encourage looking at [package management tips](https://github.com/srgk26/ArchLinux_Installation_Guide/wiki/Post-installation-Package-&-System-Management) for somepotentially useful tips in system maintenance, using package managers properly, building packages from source, using Arch Linux in an unprivileged system, and more. You may also find [general usage tips](https://github.com/srgk26/ArchLinux_Installation_Guide/wiki/Post-installation-General-Arch-Linux-Usage-&-Customisations) useful for general Arch Linux tips and further customisations of your desktop.