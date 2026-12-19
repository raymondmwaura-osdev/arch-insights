# Arch Setup

This file documents how to setup everything needed after a fresh arch linux install. It includes things like installing programs I need, getting their configuration files from a repository, setting up wifi among other things.

## Create user

```
adduser --create-home -G wheel raymond
```

+ Use `passwd raymond` to set a password for the user.
+ Allow the user to use `sudo` without a password by uncommenting this line in the sudoers file:
    `%wheel ALL=(ALL:ALL) NOPASSWD: ALL`

## Programs I Use

```
## Essential packages
pacman -S \
    iwd \
    man-db \
    wl-clipboard \
    brightnessctl \
    sway \
    swaybg \
    git \
    firefox \
    tmux \
    which \
    alacritty \
    openssh \
    wofi \
    nvim \
    waybar \
    sudo \

    # Remember to run `fc-cache` after installing a new font.
    ttf-jetbrains-mono-nerd 
```

```
## Nice to have packages
pacman -S \
    imv
```

---

## Setup Wifi

```
pacman -S iwd
sudo systemctl enable --now iwd
```

+ Create `/etc/systemd/network/config.network` and write this in it:
```
[Match]
Name=wlan0

[Network]
DHCP=yes
```

```
sudo systemctl enable --now systemd-networkd
sudo systemctl enable --now systemd-resolved
```

+ Test: `ping google.com`.

---

## Get Config Files

```
cd ~
git clone git@github.com:raymondmwaura-osdev/my-configs.git
```

+ The git clone command requires the ssh key. I still haven't figured a fixed way to get the ssh key on the new arch system. I copied it from the old one. I need to think of a way to get the ssh key without having a copy on a previous version, like when reinstalling on the same disk partition and overwriting the previous system. I am also thinking of having a token that an automation program will use to clone it. The automation program can handle the entire setup or even the entire installation and setup.

---

At this point, everything critical is setup and the rest can be setup when needed.

---
