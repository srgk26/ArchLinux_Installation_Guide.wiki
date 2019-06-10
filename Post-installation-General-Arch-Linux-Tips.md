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