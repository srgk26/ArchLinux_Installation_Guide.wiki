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
# Chromium browser

If you are using the Chromium browser, it would also be helpful to have a quick read at: https://wiki.archlinux.org/index.php/Chromium

The main 2 points you would need to take note would be:
* Flash player installation
* Widevine EME installation to play copyright protected material (under DRM) like Netflix

If you would need either of these, you would need to install them in the terminal and restart chromium for changes to take effect:

```
[user@pc ~]$ sudo pacman -S pepper-flash ## To install flash player on chromium
[user@pc ~]$ yay -S chromium-widevine ## To install Widevine EME on chromium for Netflix
```

# Desktop environment tips

The super key (i.e. The 'command' key in Macs or the 'Windows' key in Windows computers) performs operations specific to the desktop environment. For Gnome, pressing the super key shows the applications menu, displaying all the opened applications and all the available applications installed. Applications could also be searched in this menu.

Super key + tab --> useful shortcut to shift between opened applications

It may also be useful to know that double-tapping on the titlebar maximises/restores the application window.

For Gnome, this is a good source to learn more about interacting with the Gnome shell:

https://youtu.be/KSQxPnKwNc8

# Desktop tweak tool

Every major desktop environment has a tweak tool to help 'tweak' the desktop according to your liking. In Gnome, this tweak tool is named 'Tweaks'.

One useful edit to this tweak tool would be to activate the 'User themes' extension to allow you to change the default Gnome shell appearance: 'Tweaks' --> 'Extensions' tab --> Press 'User themes' button --> restart 'Tweaks' for changes to take effect. Themes and background could be changed in the 'Tweaks' --> 'Appearance' tab.

You could use your own custom themes and wallpapers, or you could also download some from the official pacman repository/AUR. For example:

```
[user@pc ~]$ sudo pacman -S arc-gtk-theme arc-icon-theme archlinux-wallpaper ## Downloads some of the popular themes and wallpapers made for Arch Linux
```

# Disk management

Disk management for Linux partitions after Arch Linux installation can be done using the 'Disks' application, instead of the command line. I would also recommend using this GUI to resize Linux partitions as it is safer and corrupt-free as compared to resizing Linux partitions from the command line.

# Other useful references

This Arch wiki link is useful if you are interested in certain set of software applications widely used in Linux, such as photo and video editing tools: https://wiki.archlinux.org/index.php/List_of_applications

This Arch wiki link is useful if you are interested in other desktop environments apart from Gnome: https://wiki.archlinux.org/index.php/Display_manager. If you are interested in other desktop environments, you may also want to disable the 'gdm' display manager and activate 'sddm' or other display managers.