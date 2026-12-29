# Base installation

UEFI, GRUB, one root partition and `/boot`.

`DISK`, `BOOT` and `ROOT` stand for the real devices, check them with `lsblk` every time.
On NVMe disks the partitions are `nvme0n1p1`, `nvme0n1p2`.

## 0. Before deleting anything

- Copy keys, documents and repos with unpushed commits, stashes or uncommitted changes
- Check that the copy opens on the other machine
- Push the dotfiles, the new system downloads them from GitHub

## 1. Live USB

Disable secure boot, boot the USB and connect:
```
iwctl station wlan0 scan
iwctl station wlan0 connect NAME
ping -c 3 archlinux.org
```

Check the clock, the boot mode and the disks:
```
timedatectl
ls /sys/firmware/efi/efivars | head -3
lsblk -o NAME,SIZE,TYPE,FSTYPE,MODEL,TRAN,MOUNTPOINTS
```

If `efivars` does not exist, the USB booted in BIOS mode and this guide does not apply.

### Install over SSH

Avoids typing the commands by hand, they can be pasted from another machine.
On the machine being installed, set a temporary password for the live USB and get the IP:
```
passwd
ip -4 a
```

From the other machine:
```
ssh root@IP
```

If SSH complains that the host key changed, remove the old one:
```
ssh-keygen -R IP
```

## 2. Partitions

Whole disk for one system, this deletes everything on it:

| Partition | Type             | Size |
|-----------|------------------|------|
| BOOT      | EFI System       | 1G   |
| ROOT      | Linux filesystem | rest |

```
fdisk /dev/DISK
```

Inside `fdisk`, nothing is written until `w`, leave with `q` to cancel:

1. `g`: new GPT table
2. `n`, Enter, Enter, `+1G`: BOOT
3. `t`, `1`: set its type to EFI System
4. `n`, Enter, Enter, Enter: ROOT with the rest
5. `p`: check both partitions
6. `w`: write

If it asks to remove an old signature, answer `Y`.

There is no swap partition, zram replaces it. Hibernation does not work with zram.

For two encrypted systems on one disk see [Two systems](two_systems.md).

## 3. Format and mount

This deletes the data in both partitions.
```
mkfs.ext4 /dev/ROOT
mkfs.fat -F32 /dev/BOOT
mount /dev/ROOT /mnt
mount --mkdir /dev/BOOT /mnt/boot
lsblk
```

`/boot` must be mounted before `genfstab`, otherwise it is missing from `fstab`.

## 4. Base system

`vconsole.conf` has to exist before `pacstrap`, or `mkinitcpio` reports an error.
Use `amd-ucode` on AMD.
```
mkdir -p /mnt/etc
echo KEYMAP=us > /mnt/etc/vconsole.conf
pacstrap -K /mnt base linux linux-firmware intel-ucode grub efibootmgr sudo neovim git yadm iwd dhcpcd openssh rsync zram-generator
genfstab -U /mnt >> /mnt/etc/fstab
cat /mnt/etc/fstab
arch-chroot /mnt
```

`fstab` must have two entries: `/` and `/boot`.

## 5. Time, language and hostname

```
ln -sf /usr/share/zoneinfo/America/Argentina/Catamarca /etc/localtime
hwclock --systohc
```

Open `/etc/locale.gen` and uncomment `en_US.UTF-8 UTF-8`:
```
nvim /etc/locale.gen
```

```
locale-gen
echo LANG=en_US.UTF-8 > /etc/locale.conf
echo HOSTNAME > /etc/hostname
```

## 6. Users

```
passwd
useradd -m -G wheel gabox
passwd gabox
id gabox
```

Open the sudo config and uncomment `%wheel ALL=(ALL:ALL) ALL`:
```
EDITOR=nvim visudo
```

## 7. Network and zram

Create the zram config:
```
nvim /etc/systemd/zram-generator.conf
```

With this content:
```
[zram0]
zram-size = min(ram / 2, 4096)
compression-algorithm = zstd
```

```
systemctl enable iwd dhcpcd systemd-timesyncd
```

Optional, to continue over SSH after the reboot:
```
systemctl enable sshd
```

## 8. GRUB

Open `/etc/default/grub` with `nvim` and add this line, it hides the firmware entries
that GRUB adds to the menu:
```
GRUB_DISABLE_BOOTNEXT=true
```

```
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

## 9. Reboot

```
exit
umount -R /mnt
reboot
```

If the system does not start, boot the USB, mount both partitions again
and enter with `arch-chroot /mnt`.

If the login says `Login incorrect`, log in as root, check the user with `id gabox`,
set the password again and clear the lock left by the failed attempts:
```
passwd gabox
faillock --user gabox --reset
```

## 10. Old firmware entries

Formatting the disk does not delete boot entries of previous systems. Some firmwares, like
the MSI, drop them on the next boot. List them:
```
efibootmgr
```

Delete only entries whose partition UUID no longer exists in `blkid`:
```
sudo efibootmgr -b NUMBER -B
```

Next: [Desktop](qtile_install.md)
