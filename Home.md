> [!WARNING]
> I do not recommend you to follow this guide. I am just saving it here in case I need it in the future.

# Shared partition
If you want a shared partition to easily share files between Windows and Linux, make sure to create it before installing Arch.

### Windows
1. Create the partition using the Disk Management tool and format it as NTFS. Make sure to assign a drive letter so it shows in File Explorer.

### Arch
1. Install [ntfs-3g](https://wiki.archlinux.org/title/NTFS-3G)
```bash
$ sudo pacman -S ntfs-3g
```

2. Verify the partition name:
```bash
$ lsblk
```

3. Mount the partition
```bash
$ mkdir -p /Windows
$ mount /dev/<partition_name> /Windows
```

### Mount automatically on boot

1. Check the partition UUID:
```bash
$ lsblk -f
```

2. Edit ```/etc/fstab```
```bash
$ sudoedit /etc/fstab
```

3. Append the following line to the end of the file:
```bash
UUID=<shared_partition_uuid>    /Windows    ntfs    defaults    0 2
```

# Arch Linux/Windows 11 dual boot installation guide

1. **Make sure there is enough free space to install.**

2. **Keyboard layout**
```bash
$ loadkeys us-acentos
```
3. **Sync date and time**
```bash
$ timedatectl set-timezone America/Sao_Paulo
$ timedatectl set-ntp on
$ timedatectl
```
4. **Check partitions**
```bash
$ lsblk
$ lsblk -f
# The Windows EFI partition is the one formatted as vfat FAT32 with 100MB
```

5. **Partitioning**
```bash
$ cfdisk /dev/<disk>
# e.g. $ cfdisk /dev/nvme0n1
```
Create 1 partition with the total available space and make sure its type is "Linux filesystem".\
There is no need to create an EFI partition since we'll use the existing one from Windows.

6. **Check partitions**
```bash
$ lsblk
```

7. **Format partition**
```bash
$ mkfs.ext4 -L "Arch" /dev/<partition>
# e.g. $ mkfs.ext4 -L "Arch" /dev/nvme0n1p5
# MAKE SURE TO USE THE NEWLY CREATED PARTITION
```

8. **Mount partition**
```bash
$ mount /dev/<partition> /mnt
```

9. **Configure mirrorlist**
```bash
$ cp /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.bak
$ reflector --verbose --country 'Brazil' -l 5 --sort rate --save /etc/pacman.d/mirrorlist
```

10. **Install essentials**
```bash
$ pacstrap /mnt base sudo linux linux-firmware sof-firmware base-devel grub efibootmgr neovim git networkmanager os-prober man-db man-pages intel-ucode dhcpcd
```

11. **Generate fstab**
```bash
$ genfstab -U /mnt >> /mnt/etc/fstab
```

12. **cd into the new system:**
```bash
$ arch-chroot /mnt
```

13. **Change root password**
```bash
$ passwd
```

14. **Create user**
```bash
$ useradd -m <username>
$ passwd <username>
$ usermod -aG wheel,storage,power <username>

# Edit visudo and uncomment this line: %wheel ALL=(ALL) ALL
$ EDITOR=nvim visudo
```

15. **Locale**
```bash
# Edit /etc/locale.gen and uncomment this line: en_US.UTF-8 UTF-8
$ nvim /etc/locale.gen
$ locale-gen
$ echo LANG=en_US.UTF-8 > /etc/locale.conf
$ export LANG=en_US.UTF-8
```

16. **Hosts**
```bash
$ echo arch > /etc/hostname

# Edit /etc/hosts and add the following:
# 127.0.0.1        localhost
# ::1              localhost
# 127.0.0.1        arch.localdomain        localhost
$ nvim /etc/hosts
```

17. **Configure localtime**
```bash
$ ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime
$ hwclock --systohc
$ timedatectl
```

18. **Configure bootloader**
```bash
$ mkdir /boot/efi
$ lsblk -f
$ mount /dev/<efi_partition> /boot/efi/
# <efi_partition> is the same as Windows, the one formatted as vfat FAT32 with 100MB

$ pacman -S os-prober

# Edit /etc/default/grub and uncomment this line: GRUB_DISABLE_OS_PROBER=false
$ nvim /etc/default/grub

$ grub-install --target=x86_64-efi --bootloader-id="Grub - Arch Linux" --efi-directory=/boot/efi/ --modules="tpm" --disable-shim-lock
$ grub-mkconfig -o /boot/grub/grub.cfg 
# Make sure Windows boot entry is found.
```

19. **Enable network services**
```bash
$ sudo systemctl enable NetworkManager.service
$ sudo systemctl start NetworkManager.service
$ ping google.com
```

20. **Umount and reboot**
```bash
$ exit
$ umount -lR /mnt
$ reboot
```

Next: [Set up environment](https://github.com/uiriansan/hyprdots/wiki/Environment)