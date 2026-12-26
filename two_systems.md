# Two systems on one disk

Special case, only for a machine shared between work and personal use: two independent
Arch installations. Encryption is optional in each one, use it at least for work. For a
normal install the [base guide](base_install.md) is enough.

| Partition | Size | Use                  |
|-----------|------|----------------------|
| 1         | 1G   | `/boot` of system A  |
| 2         | half | root of A            |
| 3         | 1G   | `/boot` of system B  |
| 4         | half | root of B            |

System A is the one that stays. If system B is temporary, its space is at the end of the
disk and can be given to A later. Any of the two can be installed first.

Each system needs its own `/boot`, because both use the same kernel file names.

Rules:
- Different hostname in each system
- Never format the partitions of the other system
- [rEFInd](https://www.rodsbooks.com/refind/) in the `/boot` of each system. The menu of
  system A lists both, so B can be deleted without touching the boot of A

Encryption keeps the other system from reading this one. It does not stop root in one
system from deleting the other or changing its unencrypted `/boot`. A system without
encryption can be read from the other one and by anyone with the disk.

In a system without encryption, format `/dev/ROOT` directly, keep the default `HOOKS`, use
`root=UUID=... rw` with the id of `/dev/ROOT` in `options`, and skip every `cryptsetup`
command.

## Partition the disk

This deletes everything on the disk. Run it from the live USB, `lsblk` first to confirm
the device. Example for a 238G disk:
```
parted /dev/sda mklabel gpt
parted /dev/sda mkpart boot-a fat32 1MiB 1GiB
parted /dev/sda set 1 esp on
parted /dev/sda mkpart root-a 1GiB 114GiB
parted /dev/sda mkpart boot-b fat32 114GiB 115GiB
parted /dev/sda set 3 esp on
parted /dev/sda mkpart root-b 115GiB 100%
lsblk /dev/sda
```

## Install each system

Follow the [base guide](base_install.md) twice, skipping its partition step: partitions 1 and 2
for system A, 3 and 4 for system B. Start the second one once the first works.
These steps change.

### Step 3, encrypt before formatting

A lost passphrase cannot be recovered. Use only characters of the US layout, accents
cannot be typed at boot.
```
cryptsetup luksFormat /dev/ROOT
cryptsetup open /dev/ROOT root
mkfs.ext4 /dev/mapper/root
mkfs.fat -F32 /dev/BOOT
mount /dev/mapper/root /mnt
mount --mkdir /dev/BOOT /mnt/boot
lsblk
```

### Step 4, rEFInd instead of GRUB

In the `pacstrap` line replace `grub` with `refind`.

### Step 8, no GRUB

Skip the whole GRUB step of the base guide and do the steps below instead.

### Step 8, initramfs in both systems

Open `/etc/mkinitcpio.conf` with `nvim` and add `sd-encrypt` between `block` and `filesystems`:
```
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block sd-encrypt filesystems fsck)
```

```
mkinitcpio -P
```

### Step 8, rEFInd

```
mount | grep /boot
refind-install
nvim /boot/EFI/refind/refind.conf
```

`/boot` must be the partition of the system being installed. Change `timeout 20` to `timeout 5` and add this at the end of the file:
```
scanfor manual,external

menuentry "NAME" {
    icon /EFI/refind/icons/os_arch.png
    volume BOOT_PARTUUID
    loader /vmlinuz-linux
    initrd /initramfs-linux.img
    options "rd.luks.name=ROOT_UUID=root root=/dev/mapper/root rw"
}
```

The two values are different kinds of id. Insert them from `nvim`, then move them into place:
```
:r !blkid -s PARTUUID -o value /dev/BOOT
:r !blkid -s UUID -o value /dev/ROOT
```

`BOOT` and `ROOT` are the partitions of the system in that entry, never `/dev/mapper/root`.

Check the file before rebooting, one wrong character is enough to not start:
```
blkid /dev/BOOT /dev/ROOT
tail -12 /boot/EFI/refind/refind.conf
grep ^scanfor /boot/EFI/refind/refind.conf
```

Pacman does not update the copy in `/boot`. After an update of `refind`, run
`sudo refind-install` again, it keeps `refind.conf`.

### Step 8, both systems in the menu of A

The `refind.conf` of one system can be copied to the other, then only the entry of the new
system has to be added. When both are installed, start system A, open its file and add a second
`menuentry` with the name and the two ids of system B:
```
sudo blkid /dev/BOOT /dev/ROOT
sudo nvim /boot/EFI/refind/refind.conf
```

If system B was installed last, its menu starts first. Run `sudo refind-install` in
system A to make its menu the default.

### Step 9, close before rebooting

```
exit
umount -R /mnt
cryptsetup close root
reboot
```

To repair a system from the USB, run `cryptsetup open` before mounting.

## Battery limit

The battery can keep the last limit after a reboot, so set it in both systems, in
`/etc/tlp.d/10-battery.conf`.

System used on AC:
```
START_CHARGE_THRESH_BAT0=75
STOP_CHARGE_THRESH_BAT0=80
```

System used on battery:
```
START_CHARGE_THRESH_BAT0=96
STOP_CHARGE_THRESH_BAT0=100
```

## Boot splash

Only when both systems start correctly. Plymouth shows the logo and asks for the
passphrase on the same screen. In each system:
```
sudo pacman -S plymouth
sudo nvim /etc/mkinitcpio.conf
```

Add `plymouth` before `block`. Without encryption there is no `sd-encrypt`:
```
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole plymouth block sd-encrypt filesystems fsck)
```

```
sudo mkinitcpio -P
```

Then add `quiet splash` to the `options` line of that system in the `refind.conf` of
system A. If the splash fails, press F2 twice on the menu entry and remove `quiet splash`
for that boot. It lasts only a few seconds, the logo before the menu is from the firmware.

With `use_graphics_for linux` in `refind.conf` there is no flash of text between the menu
and the splash.

## Remove system B and keep only A

Copy the data of system B first and check it on the other machine, this deletes it.
From system A, with `lsblk` to confirm that partitions 3 and 4 are the ones of B:
```
lsblk -o NAME,SIZE,PARTLABEL,MOUNTPOINTS
sudo pacman -S --needed parted
sudo parted /dev/sda rm 4
sudo parted /dev/sda rm 3
sudo parted /dev/sda resizepart 2 100%
sudo cryptsetup resize root
sudo resize2fs /dev/mapper/root
df -h /
```

If A is not encrypted, skip `cryptsetup resize` and run `resize2fs` on `/dev/ROOT`.

Delete the `menuentry` of B from `refind.conf`, and its firmware entry with `efibootmgr`
as in step 10 of the base guide.
