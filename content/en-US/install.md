---
title: Install
prompt: "sudo apt install swaydesk-desktop"
crumb: install
description: How to install Swaydesk from the packages, on Debian 13 and testing, Ubuntu 26.04, Linux Mint 27 and Arch Linux.
---
The packages come from a repository on the [Open Build Service](https://build.opensuse.org/), signed with the project's key. The desktop you already have stays on the login screen, and updates come with your usual `apt upgrade` or `pacman -Syu`.

You need Debian 13 or testing, Ubuntu 26.04, Linux Mint 27 or Arch Linux (CachyOS is tested too), 64-bit (x86_64), and an Intel, AMD or NVIDIA graphics card with a Wayland driver. Pick your distribution and run one step at a time:

{{< distros >}}
{{< distro id="debian" name="Debian 13" >}}
{{< steps >}}
{{< step text="Install `curl`, which downloads the repository package." >}}
sudo apt install curl
{{< /step >}}
{{< step text="Download the `swaydesk-archive-keyring` package: it adds the repository and the project's key." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Debian_13/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Check the downloaded file. The command must print `OK`; if it doesn't, stop here, delete the file and don't go on." >}}
echo "2527bebb378c926e631fb367f2ccb18120cea26617c3a90b859c633cb2845700  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c
{{< /step >}}
{{< step text="Install it. It puts the key in `/usr/share/keyrings/` and the repository in `/etc/apt/sources.list.d/swaydesk.sources`, and from then on keeps both up to date." >}}
sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Optional, before step 6: see the installed key's fingerprint (needs `gpg`: `sudo apt install gpg`)." fpr="installed" >}}
gpg --show-keys /usr/share/keyrings/swaydesk-archive-keyring.asc
{{< /step >}}
{{< step text="Update the package list and install Swaydesk." >}}
sudo apt update && sudo apt install swaydesk-desktop
{{< /step >}}
{{< /steps >}}
{{< oneline text="After step 1 (curl), the other steps chained: if the downloaded file isn't the expected one, nothing gets installed." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Debian_13/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
echo "2527bebb378c926e631fb367f2ccb18120cea26617c3a90b859c633cb2845700  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c && sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
sudo apt update && sudo apt install swaydesk-desktop
{{< /oneline >}}
<p class="distro__note">On Debian with GDM, switching to Swaydesk’s login screen with <code>systemctl</code> alone doesn’t last: see <a href="/en-us/guide/first-steps/#gdm">the commands for GDM</a>.</p>
{{< /distro >}}
{{< distro id="debian-testing" name="Debian testing" >}}
<p class="distro__note">Rolling release: Swaydesk is tested on it at every release, but updates to the distribution itself may need fixes afterwards.</p>
<p class="distro__note">There is no Swaydesk ISO for Debian testing: for a new install, install Debian testing first, then follow these steps.</p>
{{< steps >}}
{{< step text="Install `curl`, which downloads the repository package." >}}
sudo apt install curl
{{< /step >}}
{{< step text="Download the `swaydesk-archive-keyring` package: it adds the repository and the project's key." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Debian_Testing/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Check the downloaded file. The command must print `OK`; if it doesn't, stop here, delete the file and don't go on." >}}
echo "0fa0971606384baf62a634376006c5b01e52a095795f88c730dc8e07104cb664  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c
{{< /step >}}
{{< step text="Install it. It puts the key in `/usr/share/keyrings/` and the repository in `/etc/apt/sources.list.d/swaydesk.sources`, and from then on keeps both up to date." >}}
sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Optional, before step 6: see the installed key's fingerprint (needs `gpg`: `sudo apt install gpg`)." fpr="installed" >}}
gpg --show-keys /usr/share/keyrings/swaydesk-archive-keyring.asc
{{< /step >}}
{{< step text="Update the package list and install Swaydesk." >}}
sudo apt update && sudo apt install swaydesk-desktop
{{< /step >}}
{{< /steps >}}
{{< oneline text="After step 1 (curl), the other steps chained: if the downloaded file isn't the expected one, nothing gets installed." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Debian_Testing/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
echo "0fa0971606384baf62a634376006c5b01e52a095795f88c730dc8e07104cb664  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c && sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
sudo apt update && sudo apt install swaydesk-desktop
{{< /oneline >}}
<p class="distro__note">On Debian with GDM, switching to Swaydesk’s login screen with <code>systemctl</code> alone doesn’t last: see <a href="/en-us/guide/first-steps/#gdm">the commands for GDM</a> (tested on Debian 13, not on testing).</p>
{{< /distro >}}
{{< distro id="ubuntu" name="Ubuntu 26.04 / Mint 27" >}}
<p class="distro__note">There is no Swaydesk ISO for Ubuntu or Linux Mint: for a new install, install Ubuntu 26.04 or Linux Mint 27 first, then follow these steps.</p>
{{< steps >}}
{{< step text="Install `curl`, which downloads the repository package." >}}
sudo apt install curl
{{< /step >}}
{{< step text="Download the `swaydesk-archive-keyring` package: it adds the repository and the project's key." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/xUbuntu_26.04/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Check the downloaded file. The command must print `OK`; if it doesn't, stop here, delete the file and don't go on." >}}
echo "a34f455e495c69a2c5dd94ff8ce6dd0618ec569d6b010010c2360432f6029020  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c
{{< /step >}}
{{< step text="Install it. It puts the key in `/usr/share/keyrings/` and the repository in `/etc/apt/sources.list.d/swaydesk.sources`, and from then on keeps both up to date." >}}
sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Optional, before step 6: see the installed key's fingerprint (needs `gpg`: `sudo apt install gpg`)." fpr="installed" >}}
gpg --show-keys /usr/share/keyrings/swaydesk-archive-keyring.asc
{{< /step >}}
{{< step text="Update the package list and install Swaydesk." >}}
sudo apt update && sudo apt install swaydesk-desktop
{{< /step >}}
{{< /steps >}}
{{< oneline text="After step 1 (curl), the other steps chained: if the downloaded file isn't the expected one, nothing gets installed." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/xUbuntu_26.04/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
echo "a34f455e495c69a2c5dd94ff8ce6dd0618ec569d6b010010c2360432f6029020  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c && sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
sudo apt update && sudo apt install swaydesk-desktop
{{< /oneline >}}
<p class="distro__note">On Ubuntu and Mint, GTK’s own windows (such as the file chooser) need your language’s GNOME language pack. Swaydesk shows a one-time notice with the command; you can also install it now, for example for Portuguese: <code>sudo apt install language-pack-gnome-pt</code>.</p>

<p id="gdm-login"><strong>On Ubuntu 26.04, GDM can come back as the login screen.</strong> If you replaced GDM with Swaydesk's login screen, an update of the <code>gdm3</code> package puts GDM back at the next restart. You can still log in: choose "Sway Desktop" in GDM's session list. It isn't new in 0.2.4: 0.2.3 is affected too. To get Swaydesk's login screen back, run these three commands and restart; the last one keeps it there when <code>gdm3</code> is reinstalled or reconfigured:</p>
{{< cmd >}}
sudo systemctl disable gdm3
sudo systemctl enable greetd
echo /usr/sbin/greetd | sudo tee /etc/X11/default-display-manager
{{< /cmd >}}
<p>To go back to GDM later, run these and restart:</p>
{{< cmd >}}
sudo systemctl disable greetd
echo /usr/sbin/gdm3 | sudo tee /etc/X11/default-display-manager
sudo systemctl enable gdm3
{{< /cmd >}}

{{< /distro >}}
{{< distro id="arch" name="Arch Linux" >}}
<p class="distro__note">Rolling release: Swaydesk is tested on it at every release, but updates to the distribution itself may need fixes afterwards.</p>
<p class="distro__note">CachyOS is tested too, with these same steps. It comes with <code>jack2</code>: leave <code>pipewire-jack</code> out of the command, and your <code>jack2</code> stays; pacman asks nothing about it.</p>
{{< steps >}}
{{< step text="Add the repository to the end of `/etc/pacman.conf` (only once)." >}}
printf '\n[home_nielsonrolim_Arch]\nServer = https://download.opensuse.org/repositories/home:/nielsonrolim/Arch/$arch\n' | sudo tee -a /etc/pacman.conf >/dev/null
{{< /step >}}
{{< step text="Download the repository key." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Arch/x86_64/home_nielsonrolim_Arch.key -o ~/swaydesk.key
{{< /step >}}
{{< step text="Show the downloaded key's fingerprint." fpr="plain" >}}
gpg --show-keys ~/swaydesk.key
{{< /step >}}
{{< step text="Add the key to pacman's keyring and sign it locally, so pacman trusts it. The command checks the key again first and refuses any other, as in step 3." >}}
gpg --show-keys --with-colons ~/swaydesk.key | grep -E '^(pub|sub|fpr):' | cut -d: -f1,10 | tr '\n' ' ' | grep -qx 'pub: fpr:71A5E6CB39B9844E42CE42D35815F0B65BE1CFB9 ' &&
sudo pacman-key --add ~/swaydesk.key &&
sudo pacman-key --lsign-key 71A5E6CB39B9844E42CE42D35815F0B65BE1CFB9 &&
rm ~/swaydesk.key
{{< /step >}}
{{< step text="Install Swaydesk, together with two parts of PipeWire. `pipewire-jack`: the screen recorder needs a JACK library, and this one routes JACK through PipeWire; if you already use `jack2`, keep it and leave this out. `pipewire-pulse`: the audio popup, screen recording with sound and most apps speak PulseAudio, and this routes it through PipeWire; if you use PulseAudio itself, leave this out." >}}
sudo pacman -Syu swaydesk-desktop pipewire-jack pipewire-pulse
{{< /step >}}
{{< /steps >}}
{{< oneline text="The same steps, chained: if the downloaded key doesn't have the right fingerprint, nothing gets added or installed. In the last line, leave out `pipewire-jack` if you use `jack2`, and `pipewire-pulse` if you use PulseAudio." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Arch/x86_64/home_nielsonrolim_Arch.key -o ~/swaydesk.key &&
gpg --show-keys --with-colons ~/swaydesk.key | grep -E '^(pub|sub|fpr):' | cut -d: -f1,10 | tr '\n' ' ' | grep -qx 'pub: fpr:71A5E6CB39B9844E42CE42D35815F0B65BE1CFB9 ' &&
sudo pacman-key --add ~/swaydesk.key &&
sudo pacman-key --lsign-key 71A5E6CB39B9844E42CE42D35815F0B65BE1CFB9 &&
rm ~/swaydesk.key &&
printf '\n[home_nielsonrolim_Arch]\nServer = https://download.opensuse.org/repositories/home:/nielsonrolim/Arch/$arch\n' | sudo tee -a /etc/pacman.conf >/dev/null &&
sudo pacman -Syu swaydesk-desktop pipewire-jack pipewire-pulse
{{< /oneline >}}
<p class="distro__note">On Arch, the Swaydesk update notice covers the repositories, the AUR, Flatpak apps and firmware, so the store’s updates part comes turned off. <a href="/en-us/guide/config/#updates-on-arch">How to change that</a>.</p>
{{< /distro >}}
{{< /distros >}}

## After installing

Log out and pick **Sway Desktop** on the login screen you already use. The [first steps](/en-us/guide/first-steps/) cover the rest.

Swaydesk's own login screen is optional if you already have one (GDM, SDDM, LightDM). Without a display manager, as on a minimal or server install, the system starts in a text console, and `swaydesk-greeter` is what gives you a graphical login: see [how to install it and how to go back](/en-us/guide/first-steps/#the-swaydesk-login-screen).

## The packages

| Package | What it brings |
| --- | --- |
| `swaydesk-desktop` | The full session, "Sway Desktop" on the login screen, with every component |
| `swaydesk-greeter` | Swaydesk's login screen, on top of greetd: optional with another display manager, needed for a graphical login without one |
| `swaydesk-archive-keyring` | Debian, Ubuntu and Mint only: the key and the repository, kept up to date |

The packages are version 0.2.4, stable: see the [release notes](https://github.com/nielsonrolim/swaydesk/releases/tag/v0.2.4) and the [changelog](https://github.com/nielsonrolim/swaydesk/blob/main/CHANGELOG.md). New versions come as updates: on Debian and Ubuntu through `sudo apt upgrade`, `sudo apt full-upgrade` or the app store (GNOME Software), not `apt-get upgrade`, which holds back the packages a new version adds; on Arch through a full `sudo pacman -Syu`.

**If you are on 0.2.3 or older, update:** 0.2.4 fixes a problem where Swaydesk's menus and popups could receive what you typed on the lock screen, your password included. Log out and back in after updating.

The source code is on GitHub: [github.com/nielsonrolim/swaydesk](https://github.com/nielsonrolim/swaydesk).
