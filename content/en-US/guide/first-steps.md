---
title: First steps
prompt: "swaydesk-desktop-config setup"
crumb: guide/first-steps
weight: 1
description: How to log in to the Swaydesk session and what to do the first time.
---
Once the packages are installed, Swaydesk shows up as one more session on the login screen. The desktop you already had stays there, and the two keep their settings apart.

## Logging in

If you already use a login screen, such as GNOME's (GDM), KDE's (SDDM) or Mint's and Xfce's (LightDM), **there's nothing to do but pick the session**. Swaydesk shows up there as one more option, and the desktop you already had stays:

- **GDM:** click your name and, before typing the password, the gear icon in the bottom right corner;
- **SDDM:** use the session menu in the bottom left corner;
- **LightDM:** use the session icon or menu (on Mint, next to your name; in other themes, on the top panel).

Pick **Sway Desktop** and enter your password. The login screen remembers the choice for next time. If you also see a session called just **Sway**, that one comes from the Sway package and has none of Swaydesk: use **Sway Desktop**.

### The Swaydesk login screen

Swaydesk also has a login screen of its own, the `swaydesk-greeter` package, with the same look as the lock screen. With GDM, SDDM or LightDM it's optional. Without a display manager, as on a minimal or server install, the system starts in a text console, and this is what gives you a graphical login. What it does:

- it lists the accounts on the machine with their pictures, plus **Other user…** to type a name;
- it remembers the last account and each person's session, with **Sway Desktop** at the top of the list;
- after the password, it asks whatever else the system needs, such as a code or a new password when the old one has expired;
- it uses the system keyboard layout and language, and has suspend, restart and shut down buttons.

It runs on top of greetd. On Debian and Ubuntu, greetd only turns itself on when the machine has no other login screen; with GDM, SDDM or LightDM, nothing changes until you switch. Install `swaydesk-desktop` first ([how to install it](/en-us/install/)): it brings the Swaydesk session, and without it this screen preselects another session:

On Debian, Ubuntu and Mint:

```
sudo apt install swaydesk-desktop
```

On Arch:

```
sudo pacman -Syu swaydesk-desktop pipewire-jack pipewire-pulse
```

On Arch, leave out `pipewire-jack` if you use `jack2` (CachyOS comes with it), and `pipewire-pulse` if you use PulseAudio.

Then install the login screen (on Debian, Ubuntu and Mint; Arch's command is further down):

```
sudo apt install swaydesk-greeter
```

Then switch. With GDM on Debian and Ubuntu, use [the commands for GDM](#gdm). With SDDM or LightDM on Debian, Ubuntu or Mint, we haven't tested the switch or the way back, and going back with `systemctl` alone may leave the computer with only a text login: we recommend keeping the login screen you have. On Arch, with [the repository added](/en-us/install/#arch), these are the commands, which we haven't tested (with `sddm` or `lightdm` in place of `gdm`, if that's yours; without another login screen, leave out the `disable` line):

```
sudo pacman -Syu swaydesk-greeter &&
sudo systemctl disable gdm &&
sudo systemctl enable greetd
```

If one of them stops with an error, don't restart before enabling the old login screen again (`sudo systemctl enable gdm`, `sddm` or `lightdm`). On Arch, pacman doesn't enable services: after installing, run `sudo systemctl enable greetd`. On every distro, the sessions you open from this login screen use the package's own PAM service, `/etc/pam.d/swaydesk-greeter`, which also unlocks your keyring when you log in. If you customized `/etc/pam.d/greetd` (a fingerprint reader, a security key), make that change in `/etc/pam.d/swaydesk-greeter`.

To go back to the login screen you had: with GDM on Debian or Ubuntu, use [the commands for GDM](#gdm), not just `systemctl`. On Arch (not tested), run `sudo systemctl disable greetd`, enable the old one again (`sudo systemctl enable gdm`, `sddm` or `lightdm`) and restart. With SDDM or LightDM on Debian, Ubuntu or Mint, the way back isn't tested, and `systemctl` alone may leave only a text login. See also the [FAQ](/en-us/guide/faq/#how-do-i-go-back-to-the-login-screen-i-used-before).

#### GDM on Debian and Ubuntu {#gdm}

These commands were tested on Debian 13 and Ubuntu 26.04. With `systemctl` alone, an update of the `gdm3` package brings GDM back at the next restart. Before you remove `swaydesk-greeter`, go back to GDM with the commands below, or the computer may be left without a graphical login screen. The ways back need the `gdm3` package still installed. Install `swaydesk-desktop` first: it brings the Swaydesk session, and without it this screen preselects another session. To switch to Swaydesk's login screen, run these and restart. If one of them stops with an error, don't restart before going back to GDM with the commands further down:

```
sudo apt install swaydesk-greeter &&
sudo systemctl disable gdm3 &&
sudo systemctl enable greetd &&
echo /usr/sbin/greetd | sudo tee /etc/X11/default-display-manager
```

**To go back to GDM on Debian 13**, run these and restart. Don't use `systemctl enable gdm3` there: it does nothing, and the computer would start without a graphical login screen. The last command may print `gdm.service is not active, cannot reload`, which is harmless. It may also print `invoke-rc.d: initscript gdm3, action "reload" failed.`, just as harmless. If it shows any other error, run it again before restarting.

```
sudo systemctl disable greetd
echo /usr/sbin/gdm3 | sudo tee /etc/X11/default-display-manager
sudo dpkg-reconfigure gdm3
```

**To go back to GDM on Ubuntu**, run these and restart. If the last command shows an error, don't restart: run `sudo apt install gdm3`, then these again.

```
sudo systemctl disable greetd
echo /usr/sbin/gdm3 | sudo tee /etc/X11/default-display-manager
sudo systemctl enable gdm3
```

**Only a text login on Debian?** If, after switching between GDM and Swaydesk's login screen, the computer starts with just a text login, log in there with your user name and password, run these to get GDM back and then `sudo reboot`:

```
echo /usr/sbin/gdm3 | sudo tee /etc/X11/default-display-manager
sudo dpkg-reconfigure gdm3
```

## What you'll see

- **The bar at the top:** workspaces 1 to 9 on the left, the weather and the clock in the middle, and on the right the tray, clipboard, keyboard layout, system, brightness, caffeine, Bluetooth, network, volume and battery icons, plus the power button. Click any icon to open its popup.
- **The dock at the bottom:** your pinned apps, the open ones, and the app grid button. It slides away when a window needs its space and comes back when you push the pointer against the middle of the bottom edge.
- **The app grid:** press and release `Super` (the logo key) to show or hide every installed app, with search.

The shortcuts follow the Swaydesk scheme, inspired by KDE Plasma with Krohnkite, and you can switch them to the i3, Sway, Hyprland, niri or dwm keys. The full list, profile by profile, is on the [shortcuts](/en-us/shortcuts/) page, and there's a tour of each piece in [The desktop](/en-us/guide/desktop/).

## What the first login sets up

The first time you log in, the session copies into your home folder whatever files you don't have yet. It never overwrites anything, and what it copies is yours to edit:

- `~/.config/swaydesk/config.toml`, the desktop settings: language, theme, icons and accent color. If the default theme isn't installed, it starts with `Adwaita-dark`;
- `~/.config/sway/config.d/99-local.conf`, the settings for this machine, with commented examples (the system keyboard has its own file, `10-system-keyboard.conf`);
- the first set of apps pinned to the dock: the file manager and the terminal.

It also applies the theme and the accent color to GTK apps, the bar, the dock and the popups. See [Configuration](/en-us/guide/config/) for the details.

**The keyring on Debian 13:** on each user's first login, a notice ("First login: type your password once to turn on the keyring. From the next login on, it opens by itself.") is followed by the keyring password prompt (**Unlock Login Keyring**). Type your login password. It happens only once: from the next login on, the keyring opens by itself. This is a limitation of gnome-keyring 48 in Debian; Ubuntu 26.04 and Arch are not affected.

## First things to do

- **Theme and accent color:** open the **Desktop Theme** app from the app grid. Pick a theme family, a mode (Light, Mixed or Dark) and a color; **Apply** changes everything at once, and the window stays open so you can try another combination.
- **Displays:** open the **Displays** app from the app grid to set the position, resolution and scale of your screens. Each set of monitors keeps your choice, which comes back by itself when you plug in the same screens.
- **Keyboard:** Swaydesk starts with the system layout. To use two layouts, say US and US International, edit `99-local.conf` (see [Configuration](/en-us/guide/config/)). `Super`+`Space` switches between them, and the keyboard icon on the bar shows the current one.
- **Wi-Fi:** click the network icon on the bar, pick the network and type the password.
- **Bluetooth:** click the Bluetooth icon, turn it on and search to pair a new device.
- **Sound:** click the volume icon to choose the output and the microphone.
