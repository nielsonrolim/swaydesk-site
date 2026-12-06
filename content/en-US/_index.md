---
title: Swaydesk
facts:
  - {k: base, v: "Sway, the tiling Wayland compositor"}
  - {k: stack, v: "Rust · GTK 4 · layer-shell"}
  - {k: distros, v: "Debian · Ubuntu · Mint · Arch"}
  - {k: languages, v: "Português · English · Español"}
hero:
  status: "stable · packages on OBS"
  title: ["Light as a tiling WM.", "Complete as a desktop."]
  lead: "Bar, dock, app grid, notifications, login and lock screen, written in Rust and GTK 4. Light, fast and all from the keyboard when you want."
  install: "Install"
  watch: "See it in action"
  distros: "Debian 13 · Ubuntu 26.04 · Linux Mint 27 · Arch Linux · CachyOS"
  independent: "An independent project, not affiliated with, or endorsed by, the Sway project."
  alt: "The Swaydesk desktop on Debian 13: terminal, file manager and editor side by side, the bar on top and the dock at the bottom"
  caption_dark: "Debian 13 · Sway 1.10 · dark theme"
  caption_light: "Debian 13 · Sway 1.10 · light theme"
  badge: "# opens the app grid"
demo:
  kicker: "## see it in action"
  title: "A tour of Swaydesk."
  play: "Play the demo video"
  chapters: "Chapters"
  all: "See all chapters →"
components:
  kicker: "## components"
  title: "Its own programs, written in Rust."
  lead: "No patchwork. Every piece of Swaydesk is made to talk to the others, with the same theme and the same accent color."
  items:
    - {icon: bar, name: "Bar", text: "Network, Bluetooth, audio, battery, brightness and calendar, each with its own popup."}
    - {icon: dock, name: "Dock", text: "Pinned and open apps, always at hand."}
    - {icon: grid, name: "App grid", text: "All your apps on one screen, with search."}
    - {icon: bell, name: "Notification center", text: "History and Do not disturb."}
    - {icon: clip, name: "Clipboard", text: "A history of what you copied."}
    - {icon: lock, name: "Login and lock", text: "Its own login screen and lock screen."}
    - {icon: switch, name: "Alt+Tab", text: "Window switching the way you already know it."}
    - {icon: capture, name: "Capture and recording", text: "Screenshots and screen recording."}
    - {icon: theme, name: "Themes and accent", text: "One app for the theme, the icons and the accent color."}
shortcuts:
  kicker: "## what you get"
  title: "Your shortcuts. Your way of working."
  lead: "It comes with the Swaydesk scheme. Prefer another? Switch profiles."
  profiles: "shortcut profiles"
  default: "default"
  items:
    - {name: "Effortless tiling", text: "Windows arrange themselves. When you need to, float one, make it fullscreen or park it aside."}
    - {name: "One look", text: "Theme, icons and accent color apply to the bar, the dock, the popups and GTK and libadwaita apps."}
    - {name: "Multilingual", text: "Portuguese, English and Spanish, in the desktop and in the installer."}
    - {name: "Session extras", text: "Password agent, keyring, screen-sharing portal and update notices."}
install:
  kicker: "## install"
  title: "Pick your distro."
  lead: "Signed packages on the Open Build Service. The desktop you already have stays on the login screen."
  iso: "Prefer to try it? Download the ISO"
  steps: "See the steps →"
  cards:
    - {tab: debian, name: "Debian", sub: "13 / testing", cmd: "sudo apt install swaydesk-desktop"}
    - {tab: ubuntu, name: "Ubuntu · Mint", sub: "26.04 / Mint 27", cmd: "sudo apt install swaydesk-desktop"}
    - {tab: arch, name: "Arch Linux", sub: "rolling", cmd: "sudo pacman -Syu swaydesk-desktop pipewire-jack pipewire-pulse"}
---
