Welcome to the ArchLinux_Installation_Guide wiki!
# pacman -S arch-install-scripts (To install pacstrap on Manjaro)
# fdisk -l && cfdisk && cgdisk /dev/sda && ldblk && blkid

# mkfs.ext4 /dev/sda3
# mkfs.vfat /dev/sda4
# mount /dev/sda3 /mnt
# mkdir /mnt/boot
# mount /dev/sda4 /mnt/boot
# nano /etc/pacman.d/mirrorlist 

## Country : United_Kingdom
Server = http://archlinux.uk.mirror.allworldit.com/archlinux/$repo/os/$arch
Server = https://archlinux.uk.mirror.allworldit.com/archlinux/$repo/os/$arch
Server = http://mirror.bytemark.co.uk/archlinux/$repo/os/$arch
Server = https://mirror.bytemark.co.uk/archlinux/$repo/os/$arch
Server = http://mirrors.manchester.m247.com/arch-linux/$repo/os/$arch
Server = http://www.mirrorservice.org/sites/ftp.archlinux.org/$repo/os/$arch
Server = https://www.mirrorservice.org/sites/ftp.archlinux.org/$repo/os/$arch
Server = http://mirror.netweaver.uk/archlinux/$repo/os/$arch
Server = https://mirror.netweaver.uk/archlinux/$repo/os/$arch
Server = http://arch.serverspace.co.uk/arch/$repo/os/$arch
Server = http://archlinux.mirrors.uk2.net/$repo/os/$arch
Server = http://mirrors.ukfast.co.uk/sites/archlinux.org/$repo/os/$arch
Server = https://mirrors.ukfast.co.uk/sites/archlinux.org/$repo/os/$arch

# pacstrap /mnt base base-devel dialog networkmanager broadcom-wl alsa-utils xorg xorg-twm xorg-xclock xterm gnome gnome-extra ttf-dej
avu chromium os-prober tmux atom julia r
# genfstab -U /mnt >> /mnt/etc/fstab
[s-pc srgk26]# arch-chroot /mnt

[root@s-pc /]# bootctl install
# ln -sf /usr/share/zoneinfo/Europe/London /etc/localtime
# hwclock --systohc
# nano /etc/locale.gen
--> uncomment en_GB.UTF-8 UTF-8
# locale-gen
# nano /etc/locale.conf
LANG=en_GB.UTF-8
# nano /etc/hostname
ArchLinux
# nano /etc/hosts
127.0.0.1       localhost
::1             localhost
127.0.1.1       ArchLinux.localdomain   ArchLinux

# passwd (Set password)
# nano /boot/loader/loader.conf
default arch
timeout 4
# nano /boot/loader/entries/arch.conf
title Arch Linux
linux /vmlinuz-linux
initrd /initramfs-linux.img
options root=PARTUUID=<insert UUID of sdxY here> rw (type 'blkid' in terminal, esc + :r!blkid in vim; no "")
# systemctl enable gdm.service (to enable Gnome GUI setup upon login)

(ctrl + d)[s-pc srgk26]# umount -R /mnt
(ctrl + d)[srgk26@s-pc ~]$ reboot

After 

If want to delete partition, use cgdisk. If want to resize, use cfdisk. If want to keep using Manjaro, restore Manjaro's  /etc/pacman.d/mirrorlist:
# pacman-mirrors --geoip && pacman -Syyu

After partition:

cryptsetup -yv luksFormat /dev/sda7
cryptsetup luksOpen /dev/sda7 cryptroot

mkfs.ext4 /dev/mapper/cryptroot
mount /dev/mapper/cryptroot /mnt
mkdir -p /mnt/boot/efi
mkfs.vfat /dev/sda6
mount /dev/sda6 /mnt/boot/efi
pacstrap /mnt base base-devel networkmanager gnome gnome-extra os-prober tmux atom julia r
genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt

mkdir /boot/grub

## Install grub
grub-mkconfig -o /boot/grub/grub.cfg
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB

## Adding other OS into grub menu
os-prober
grub-mkconfig -o /boot/grub/grub.cfg
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB

vim /etc/mkinitcpio.conf
add to Hooks="": encrypt --> in-between keyboard & fsck

vim /etc/default/grub
line 13: GRUB_ENABLE_CRYPTODISK=y







8200 for Linux swap
1GB for Linux swap partition
After partition:

cryptsetup -yv luksFormat /dev/sda7
cryptsetup luksOpen /dev/sda7 cryptroot

mkfs.ext4 /dev/mapper/cryptroot
mount /dev/mapper/cryptroot /mnt
mkdir -p /mnt/boot/efi
mkfs.vfat /dev/sda6
mount /dev/sda6 /mnt/boot/efi
mkswap /dev/sda8
swapon /dev/sda2
pacstrap /mnt base base-devel networkmanager gnome gnome-extra os-prober tmux atom julia r
genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt

pacman -S grub efibootmgr dosfstools os-prober mtools
grub-install --target=x86_64-efi  --bootloader-id=arch_uefi --recheck
mkdir /boot/grub
grub-mkconfig -o /boot/grub/grub.cfg

pacman -S efibootmgr

pacman -S grub-customizer
pacman -S grub-theme-vimix
