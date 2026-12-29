# Desktop

Packages and config come from the [dotfiles](https://github.com/centaurialpha/dotfiles).
Run everything as the normal user.

## 1. Network

```
iwctl station wlan0 connect NAME
ping -c 3 archlinux.org
```

## 2. Dotfiles and packages

```
yadm clone https://github.com/centaurialpha/dotfiles.git
yadm status
~/.config/packages/install.sh --minimal
```

- `--minimal` installs only the base and desktop lists
- `--work` adds the work list, Docker and the VPN client, it can be used with `--minimal`
- The hardware list is chosen from the machine model

## 3. st, dmenu and Neovim

```
mkdir -p ~/projects/suckless
cd ~/projects/suckless
git clone https://github.com/centaurialpha/st.git
git clone -b current https://github.com/centaurialpha/dmenu.git
make -C st
sudo make -C st install
make -C dmenu
sudo make -C dmenu install
git clone -b new https://github.com/centaurialpha/nvim-config.git ~/.config/nvim
echo qtile > ~/.config/wm
command -v st dmenu qtile
```

Open `nvim` once and leave it open for a few minutes, it compiles the parsers and
blink.cmp and downloads the language servers. Then restart it.

## 4. Keyboard

US layout, accents with AltGr: `AltGr + a` is á, `AltGr + n` is ñ.
```
sudo localectl set-x11-keymap us pc105 altgr-intl
localectl
```

## 5. Start

The keyring keeps the secrets of Chromium and other programs. To open it with the login
password instead of a window, edit `/etc/pam.d/login`:
```
sudo nvim /etc/pam.d/login
```

Add the first line after the `auth` include and the second one after the `session` include:
```
auth       optional     pam_gnome_keyring.so
session    optional     pam_gnome_keyring.so auto_start
```

Do it before opening Chromium. Otherwise Chromium creates another keyring
with its own password and keeps asking for it.

Check the file before closing the session, a mistake there can block the login.

Reboot, log in and run:
```
startx
```

The qtile bar shows an agent only if its folder (`~/.claude`, `~/.codex`, `~/.grok`)
exists when qtile starts. Restart qtile after adding one:
```
qtile cmd-obj -o cmd -f restart
```

## 6. kmscon

Better console on a second tty, `tty1` stays as it is. It does not use the X11 keyboard
or the st fonts, so it needs its own config:
```
sudo mkdir -p /etc/kmscon
sudo nvim /etc/kmscon/kmscon.conf
```

With this content, the font has the icons already fitted to one cell:
```
xkb-layout=us
xkb-variant=altgr-intl
font-name=Hurmit Nerd Font Mono
font-size=24
no-mouse
```

`Hurmit` is Hermit in the Nerd Fonts names. For a thicker text add `:bold` to the name.
The pointer never hides over programs that use the mouse, like tmux, so it is off. Remove
`no-mouse` to scroll and select with it.

```
sudo systemctl disable --now getty@tty2.service
sudo systemctl enable --now kmsconvt@tty2.service
```

## 7. Battery

TLP comes with the packages and changes profile by itself: performance on AC, balanced
on battery. Optional, only for a laptop that is almost always on AC: limit the charge to
make the battery last more years:
```
sudo nvim /etc/tlp.d/10-battery.conf
```

With this content, some laptops only support the `STOP` value:
```
START_CHARGE_THRESH_BAT0=75
STOP_CHARGE_THRESH_BAT0=80
```

```
sudo tlp start
sudo tlp-stat -b
```

For a full charge before a trip run `sudo tlp fullcharge`, or click the battery in the bar.

`tlpctl` and the power icon only work from the machine itself, use `sudo` over SSH.

TLP saves power on WiFi when on battery. On the T480s it stalled long copies and SSH
sessions, keep it off there:
```
sudo nvim /etc/tlp.d/20-wifi.conf
```

```
WIFI_PWR_ON_BAL=off
WIFI_PWR_ON_SAV=off
```

```
sudo tlp start
```

The screen uses more than the rest of the system on a console, lower it there:
```
brightnessctl set 30%
```

## 8. Copy data from another machine

GPG lock files and sockets of the other machine must not be copied:
```
rsync -a USER@HOST:.ssh ~/
rsync -a --exclude 'S.*' --exclude '*.lock' --exclude '.#lk*' USER@HOST:.gnupg ~/
rsync -a --partial --info=progress2 --exclude node_modules --exclude .venv --exclude __pycache__ --exclude suckless/st --exclude suckless/dmenu USER@HOST:projects ~/
```

`st` and `dmenu` are excluded because step 3 already cloned them, the copy would mix two versions.

Chromium bookmarks are the `Bookmarks` file of each profile, copy it with Chromium closed.

## 9. Accounts and tools

Tailscale:
```
sudo tailscale up
```

Claude Code:
```
curl -fsSL https://claude.ai/install.sh | bash
```

Commits are signed, they fail until the GPG key is copied. Check both keys:
```
gpg -K
ssh -T git@github.com
```

With the SSH key in place, dotfiles can be uploaded too:
```
yadm remote set-url origin git@github.com:centaurialpha/dotfiles.git
```

Set a wallpaper:
```
wall FILE
```
