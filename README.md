# arch-installation
Installation notes for Arch Linux on a ThinkPad t480s and MSI GF63 Thin.

- [Base installation](base_install.md)
- [Desktop](qtile_install.md)
- [MSI GF63 Thin](msi_gf63.md), NVIDIA, fan and temperature
- [Two encrypted systems on one disk](two_systems.md), special case
- [Qemu VM](qemu.md)

## Troubleshooting

### Bluetooth

```
sudo pacman -S bluez bluez-utils
sudo systemctl enable --now bluetooth.service
```

Connect device

```
bluetoothctl
power on
scan on
pair DEVICE
trust DEVICE
connect DEVICE
scan off
```
