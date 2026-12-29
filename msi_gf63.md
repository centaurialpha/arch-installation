# MSI GF63 Thin 10SC

Intel i5-10500H and NVIDIA GTX 1650. Follow the [base](base_install.md) and
[desktop](qtile_install.md) guides, then do this.

`msi.txt` in the dotfiles installs the drivers, `nvidia-open` and `msi-ec`.

## 1. NVIDIA power saving

On this generation the driver keeps the GPU always on. Get its address with `lspci`:
```
echo 'options nvidia NVreg_DynamicPowerManagement=0x02' | sudo tee /etc/modprobe.d/nvidia-pm.conf
echo 'RUNTIME_PM_ENABLE="02:00.0"' | sudo tee /etc/tlp.d/30-nvidia.conf
```

Reboot, wait a minute and check, it must say `suspended`:
```
cat /sys/bus/pci/devices/0000:02:00.0/power/runtime_status
```

`nvidia-smi` wakes the GPU up. To run a program on it use `prime-run PROGRAM`.

## 2. Fan and battery driver

The `msi-ec` module of the kernel does not support firmware `16R5EMS1.102`, the one in the
AUR does, `msi.txt` installs it. After a reboot this must show the speed:
```
cat /sys/devices/platform/msi-ec/cpu/realtime_fan_speed
```

## 3. Turbo

With turbo, two busy threads take the CPU to 95 C in two seconds. Without it, all of
them reached 70 C in a short test. Turn it off except in the performance profile:
```
sudo nvim /etc/tlp.d/10-cpu.conf
```

```
TLP_PROFILE_AC=BAL
TLP_PROFILE_BAT=BAL
CPU_BOOST_ON_PRF=1
CPU_BOOST_ON_BAL=0
CPU_BOOST_ON_SAV=0
```

## 4. Silent fan

Below 55 C the firmware keeps the fan at 38%, about 2300 RPM, and the `silent` mode of
`msi-ec` changes nothing. The first step of its fan table is byte 114 of the embedded
controller, with 0 there the fan stops and starts again by itself at 55 C. Only with the turbo off.

These must be the speeds of the table, `38 43 48 54 60 70 85`, otherwise stop here:
```
sudo modprobe ec_sys write_support=1
sudo od -An -tu1 -j114 -N7 /sys/kernel/debug/ec/ec0/io
```

Set it on every boot and after suspending. It does nothing if a BIOS update changes the firmware:
```
sudo nvim /etc/systemd/system/fan-stop.service
```

```
[Unit]
Description=Stop the fan below 55 C
After=systemd-modules-load.service sys-kernel-debug.mount suspend.target

[Service]
Type=oneshot
ExecCondition=/usr/bin/grep -qx 16R5EMS1.102 /sys/devices/platform/msi-ec/fw_version
ExecStart=/usr/bin/modprobe ec_sys write_support=1
ExecStart=/usr/bin/dd if=/dev/zero of=/sys/kernel/debug/ec/ec0/io bs=1 seek=114 count=1 conv=notrunc
ExecStart=/usr/bin/modprobe -r ec_sys

[Install]
WantedBy=multi-user.target suspend.target
```

```
sudo systemctl daemon-reload
sudo systemctl enable --now fan-stop
```

To undo it, disable the service and write 38 again:
```
sudo modprobe ec_sys write_support=1
printf '\x26' | sudo dd of=/sys/kernel/debug/ec/ec0/io bs=1 seek=114 count=1 conv=notrunc
```

## 5. Battery limit

It needs `msi-ec`. The battery is `BAT1`:
```
echo 'STOP_CHARGE_THRESH_BAT1=80' | sudo tee /etc/tlp.d/20-battery.conf
sudo tlp start
```
