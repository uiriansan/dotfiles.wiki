Credits to [Hunter512](https://www.reddit.com/r/archlinux/comments/10pq74e/my_easy_method_for_setting_up_secure_boot_with/) and [Foxboron](https://github.com/Foxboron/sbctl/wiki/Linux-Windows-Dual-Boot-with-Windows-Bitlocker).

# Enable secure boot

1. If you didn't install Grub with ```--efi-directory=<efi_partition> --modules="tpm" --disable-shim-lock```, reinstall it:
```bash
# Mount the EFI partition
$ sudo mount /dev/<efi_partition> /boot/efi/

# Install Grub
$ sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi/ --bootloader-id=GRUB --modules="tpm" --disable-shim-lock

# Regenerate Grub config
$ sudo grub-mkconfig -o /boot/grub/grub.cfg
```
2. Install sbctl:
```bash
$ sudo pacman -S sbctl
```

3. Boot into your BIOS UEFI settings and set secure boot to setup mode.\
Can't help you here. RTFM.

4. Check if setup mode is enabled:
```bash
$ sbctl status
```

5. Create secure boot keys:
```bash
$ sudo sbctl create-keys
```

6. Enroll your keys with Microsoft's CA certificate:
```bash
$ sudo sbctl enroll-keys -m
```

7. Verify that your keys have successfully been enrolled:
```bash
$ sbctl status 
```

8. Check which files need to be signed for secure boot to work:
```bash
$ sudo sbctl verify
```
There is no need to sign every Microsoft file. ```bootmgfw.efi```, ```bootmgr.efi``` and ```memtest.efi``` should be enough. For the Linux ones, just sign everything. The command above may not show ```/boot/vmlinuz-linux```, but you'll have to sign this one as well.
```bash
# These are the ones I needed to sign, adjust according to your needs
$ sudo sbctl sign -s /efi/EFI/Boot/bootx64.efi
$ sudo sbctl sign -s "/efi/EFI/Grub - Arch Linux/grubx64.efi"
$ sudo sbctl sign -s /efi/EFI/grub-uefi/grubx64.efi
$ sudo sbctl sign -s /boot/vmlinuz-linux
$ sudo sbctl sign -s /efi/EFI/Microsoft/Boot/bootmgfw.efi
$ sudo sbctl sign -s /efi/EFI/Microsoft/Boot/bootmgr.efi
$ sudo sbctl sign -s /efi/EFI/Microsoft/Boot/memtest.efi
```
 You may get an error because of an issue with certain files being immutable. To make those files mutable, run the following command for each file then re-sign afterwards:
```bash
$ sudo chattr -i /sys/firmware/efi/efivars/<filename> 
```

9. Verify that everything has been signed:
```bash
$ sudo sbctl verify
```

10. Boot into your BIOS UEFI settings again, make sure secure boot is enabled and reboot.
```bash
$ sbctl status
```
\
You can now play Riot's games in the same computer Arch is installed (you really shouldn't, tho).

-- --
Prev: [Extras](https://github.com/uiriansan/hyprdots/wiki/Extras)