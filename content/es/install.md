---
title: Instalar
prompt: "sudo apt install swaydesk-desktop"
crumb: install
description: Cómo instalar Swaydesk desde los paquetes, en Debian 13 y testing, Ubuntu 26.04, Linux Mint 27 y Arch Linux.
---
Los paquetes vienen de un repositorio en el [Open Build Service](https://build.opensuse.org/), firmado con la clave del proyecto. El escritorio que ya tienes sigue en la pantalla de inicio de sesión, y las actualizaciones llegan con el `apt upgrade` o el `pacman -Syu` de siempre.

Necesitas Debian 13 o testing, Ubuntu 26.04, Linux Mint 27 o Arch Linux (CachyOS también está probado), de 64 bits (x86_64), y una tarjeta gráfica Intel, AMD o NVIDIA con un controlador para Wayland. Elige tu distribución y ejecuta un paso a la vez:

{{< distros >}}
{{< distro id="debian" name="Debian 13" >}}
{{< steps >}}
{{< step text="Instala `curl`, que descarga el paquete del repositorio." >}}
sudo apt install curl
{{< /step >}}
{{< step text="Descarga el paquete `swaydesk-archive-keyring`: agrega el repositorio y la clave del proyecto." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Debian_13/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Verifica el archivo descargado. El comando debe mostrar `OK`; si no lo hace, detente aquí, borra el archivo y no sigas." >}}
echo "2527bebb378c926e631fb367f2ccb18120cea26617c3a90b859c633cb2845700  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c
{{< /step >}}
{{< step text="Instálalo. Pone la clave en `/usr/share/keyrings/` y el repositorio en `/etc/apt/sources.list.d/swaydesk.sources`, y desde entonces mantiene ambos al día." >}}
sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Opcional, antes del paso 6: mira la huella digital de la clave instalada (requiere `gpg`: `sudo apt install gpg`)." fpr="installed" >}}
gpg --show-keys /usr/share/keyrings/swaydesk-archive-keyring.asc
{{< /step >}}
{{< step text="Actualiza la lista de paquetes e instala Swaydesk." >}}
sudo apt update && sudo apt install swaydesk-desktop
{{< /step >}}
{{< /steps >}}
{{< oneline text="Después del paso 1 (curl), los demás pasos encadenados: si el archivo descargado no es el esperado, no se instala nada." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Debian_13/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
echo "2527bebb378c926e631fb367f2ccb18120cea26617c3a90b859c633cb2845700  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c && sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
sudo apt update && sudo apt install swaydesk-desktop
{{< /oneline >}}
<p class="distro__note">En Debian con GDM, cambiar a la pantalla de inicio de sesión de Swaydesk solo con <code>systemctl</code> no dura: mira <a href="/es/guide/first-steps/#gdm">los comandos para GDM</a>.</p>
{{< /distro >}}
{{< distro id="debian-testing" name="Debian testing" >}}
<p class="distro__note">Rolling release: Swaydesk se prueba en ella en cada versión, pero las actualizaciones de la propia distribución pueden requerir correcciones después.</p>
<p class="distro__note">No hay ISO de Swaydesk para Debian testing: en una instalación desde cero, instala primero Debian testing y luego sigue estos pasos.</p>
{{< steps >}}
{{< step text="Instala `curl`, que descarga el paquete del repositorio." >}}
sudo apt install curl
{{< /step >}}
{{< step text="Descarga el paquete `swaydesk-archive-keyring`: agrega el repositorio y la clave del proyecto." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Debian_Testing/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Verifica el archivo descargado. El comando debe mostrar `OK`; si no lo hace, detente aquí, borra el archivo y no sigas." >}}
echo "0fa0971606384baf62a634376006c5b01e52a095795f88c730dc8e07104cb664  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c
{{< /step >}}
{{< step text="Instálalo. Pone la clave en `/usr/share/keyrings/` y el repositorio en `/etc/apt/sources.list.d/swaydesk.sources`, y desde entonces mantiene ambos al día." >}}
sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Opcional, antes del paso 6: mira la huella digital de la clave instalada (requiere `gpg`: `sudo apt install gpg`)." fpr="installed" >}}
gpg --show-keys /usr/share/keyrings/swaydesk-archive-keyring.asc
{{< /step >}}
{{< step text="Actualiza la lista de paquetes e instala Swaydesk." >}}
sudo apt update && sudo apt install swaydesk-desktop
{{< /step >}}
{{< /steps >}}
{{< oneline text="Después del paso 1 (curl), los demás pasos encadenados: si el archivo descargado no es el esperado, no se instala nada." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Debian_Testing/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
echo "0fa0971606384baf62a634376006c5b01e52a095795f88c730dc8e07104cb664  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c && sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
sudo apt update && sudo apt install swaydesk-desktop
{{< /oneline >}}
<p class="distro__note">En Debian con GDM, cambiar a la pantalla de inicio de sesión de Swaydesk solo con <code>systemctl</code> no dura: mira <a href="/es/guide/first-steps/#gdm">los comandos para GDM</a> (probados en Debian 13, no en testing).</p>
{{< /distro >}}
{{< distro id="ubuntu" name="Ubuntu 26.04 / Mint 27" >}}
<p class="distro__note">No hay ISO de Swaydesk para Ubuntu ni para Linux Mint: en una instalación desde cero, instala primero Ubuntu 26.04 o Linux Mint 27 y luego sigue estos pasos.</p>
{{< steps >}}
{{< step text="Instala `curl`, que descarga el paquete del repositorio." >}}
sudo apt install curl
{{< /step >}}
{{< step text="Descarga el paquete `swaydesk-archive-keyring`: agrega el repositorio y la clave del proyecto." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/xUbuntu_26.04/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Verifica el archivo descargado. El comando debe mostrar `OK`; si no lo hace, detente aquí, borra el archivo y no sigas." >}}
echo "a34f455e495c69a2c5dd94ff8ce6dd0618ec569d6b010010c2360432f6029020  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c
{{< /step >}}
{{< step text="Instálalo. Pone la clave en `/usr/share/keyrings/` y el repositorio en `/etc/apt/sources.list.d/swaydesk.sources`, y desde entonces mantiene ambos al día." >}}
sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Opcional, antes del paso 6: mira la huella digital de la clave instalada (requiere `gpg`: `sudo apt install gpg`)." fpr="installed" >}}
gpg --show-keys /usr/share/keyrings/swaydesk-archive-keyring.asc
{{< /step >}}
{{< step text="Actualiza la lista de paquetes e instala Swaydesk." >}}
sudo apt update && sudo apt install swaydesk-desktop
{{< /step >}}
{{< /steps >}}
{{< oneline text="Después del paso 1 (curl), los demás pasos encadenados: si el archivo descargado no es el esperado, no se instala nada." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/xUbuntu_26.04/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
echo "a34f455e495c69a2c5dd94ff8ce6dd0618ec569d6b010010c2360432f6029020  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c && sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
sudo apt update && sudo apt install swaydesk-desktop
{{< /oneline >}}
<p class="distro__note">En Ubuntu y Mint, las ventanas propias de GTK (como el selector de archivos) necesitan el paquete de idioma de GNOME de tu idioma. Swaydesk muestra un aviso, una sola vez, con el comando; también puedes instalarlo ahora, por ejemplo para el español: <code>sudo apt install language-pack-gnome-es</code>.</p>

<p id="gdm-login"><strong>En Ubuntu 26.04, GDM puede volver a ser la pantalla de inicio de sesión.</strong> Si reemplazaste GDM por la pantalla de inicio de sesión de Swaydesk, una actualización del paquete <code>gdm3</code> vuelve a poner GDM en el siguiente reinicio. Aún puedes entrar: elige "Sway Desktop" en la lista de sesiones de GDM. No es nuevo en la 0.2.4: la 0.2.3 también está afectada. Para recuperar la pantalla de inicio de sesión de Swaydesk, ejecuta estos tres comandos y reinicia; el último la mantiene cuando <code>gdm3</code> se reinstala o se reconfigura:</p>
{{< cmd >}}
sudo systemctl disable gdm3
sudo systemctl enable greetd
echo /usr/sbin/greetd | sudo tee /etc/X11/default-display-manager
{{< /cmd >}}
<p>Para volver a GDM más adelante, ejecuta estos y reinicia:</p>
{{< cmd >}}
sudo systemctl disable greetd
echo /usr/sbin/gdm3 | sudo tee /etc/X11/default-display-manager
sudo systemctl enable gdm3
{{< /cmd >}}

{{< /distro >}}
{{< distro id="arch" name="Arch Linux" >}}
<p class="distro__note">Rolling release: Swaydesk se prueba en ella en cada versión, pero las actualizaciones de la propia distribución pueden requerir correcciones después.</p>
<p class="distro__note">CachyOS también está probado, con estos mismos pasos. Ya viene con <code>jack2</code>: quita <code>pipewire-jack</code> del comando, y <code>jack2</code> se queda; pacman no pregunta nada sobre él.</p>
{{< steps >}}
{{< step text="Agrega el repositorio al final de `/etc/pacman.conf` (solo una vez)." >}}
printf '\n[home_nielsonrolim_Arch]\nServer = https://download.opensuse.org/repositories/home:/nielsonrolim/Arch/$arch\n' | sudo tee -a /etc/pacman.conf >/dev/null
{{< /step >}}
{{< step text="Descarga la clave del repositorio." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Arch/x86_64/home_nielsonrolim_Arch.key -o ~/swaydesk.key
{{< /step >}}
{{< step text="Muestra la huella digital de la clave descargada." fpr="plain" >}}
gpg --show-keys ~/swaydesk.key
{{< /step >}}
{{< step text="Agrega la clave al llavero de pacman y fírmala localmente, para que pacman confíe en ella. El comando primero vuelve a verificar la clave y rechaza cualquier otra, como en el paso 3." >}}
gpg --show-keys --with-colons ~/swaydesk.key | grep -E '^(pub|sub|fpr):' | cut -d: -f1,10 | tr '\n' ' ' | grep -qx 'pub: fpr:71A5E6CB39B9844E42CE42D35815F0B65BE1CFB9 ' &&
sudo pacman-key --add ~/swaydesk.key &&
sudo pacman-key --lsign-key 71A5E6CB39B9844E42CE42D35815F0B65BE1CFB9 &&
rm ~/swaydesk.key
{{< /step >}}
{{< step text="Instala Swaydesk junto con dos partes de PipeWire. `pipewire-jack`: el grabador de pantalla necesita una biblioteca JACK, y esta lleva JACK por PipeWire; si ya usas `jack2`, consérvalo y quita este del comando. `pipewire-pulse`: la ventana de audio, la grabación de pantalla con sonido y la mayoría de las aplicaciones hablan PulseAudio, y este lo lleva por PipeWire; si usas el propio PulseAudio, quita este." >}}
sudo pacman -Syu swaydesk-desktop pipewire-jack pipewire-pulse
{{< /step >}}
{{< /steps >}}
{{< oneline text="Los mismos pasos, encadenados: si la clave descargada no tiene la huella digital correcta, no se agrega ni se instala nada. En la última línea, quita `pipewire-jack` si usas `jack2`, y `pipewire-pulse` si usas PulseAudio." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Arch/x86_64/home_nielsonrolim_Arch.key -o ~/swaydesk.key &&
gpg --show-keys --with-colons ~/swaydesk.key | grep -E '^(pub|sub|fpr):' | cut -d: -f1,10 | tr '\n' ' ' | grep -qx 'pub: fpr:71A5E6CB39B9844E42CE42D35815F0B65BE1CFB9 ' &&
sudo pacman-key --add ~/swaydesk.key &&
sudo pacman-key --lsign-key 71A5E6CB39B9844E42CE42D35815F0B65BE1CFB9 &&
rm ~/swaydesk.key &&
printf '\n[home_nielsonrolim_Arch]\nServer = https://download.opensuse.org/repositories/home:/nielsonrolim/Arch/$arch\n' | sudo tee -a /etc/pacman.conf >/dev/null &&
sudo pacman -Syu swaydesk-desktop pipewire-jack pipewire-pulse
{{< /oneline >}}
<p class="distro__note">En Arch, el aviso de actualizaciones de Swaydesk se encarga de los repositorios, el AUR, las aplicaciones Flatpak y el firmware, por eso la parte de actualizaciones de la tienda viene desactivada. <a href="/es/guide/config/#actualizaciones-en-arch">Cómo cambiarlo</a>.</p>
{{< /distro >}}
{{< /distros >}}

## Después de instalar

Cierra la sesión y elige **Sway Desktop** en la pantalla de inicio de sesión que ya usas. Los [primeros pasos](/es/guide/first-steps/) explican el resto.

La pantalla de inicio de sesión propia de Swaydesk es opcional si ya tienes una (GDM, SDDM, LightDM). Sin un gestor de inicio de sesión, como en una instalación mínima o de servidor, el sistema arranca en una consola de texto, y es `swaydesk-greeter` el que te da un inicio de sesión gráfico: mira [cómo instalarlo y cómo volver atrás](/es/guide/first-steps/#la-pantalla-de-inicio-de-sesión-de-swaydesk).

## Los paquetes

| Paquete | Qué trae |
| --- | --- |
| `swaydesk-desktop` | La sesión completa, "Sway Desktop" en la pantalla de inicio de sesión, con todos los componentes |
| `swaydesk-greeter` | La pantalla de inicio de sesión de Swaydesk, sobre greetd: opcional con otro gestor de inicio de sesión, necesaria para un inicio de sesión gráfico sin uno |
| `swaydesk-archive-keyring` | Solo Debian, Ubuntu y Mint: la clave y el repositorio, siempre al día |

Los paquetes son de la versión 0.2.4, estable: mira las [notas de la versión](https://github.com/nielsonrolim/swaydesk/releases/tag/v0.2.4) y el [registro de cambios](https://github.com/nielsonrolim/swaydesk/blob/main/CHANGELOG.md). Las versiones nuevas llegan como actualizaciones: en Debian y Ubuntu con `sudo apt upgrade`, `sudo apt full-upgrade` o la tienda de aplicaciones (GNOME Software), no con `apt-get upgrade`, que retiene los paquetes que añade una versión nueva; en Arch con un `sudo pacman -Syu` completo.

**Si estás en la 0.2.3 o en una versión anterior, actualiza:** la 0.2.4 corrige un problema por el que los menús y las ventanas emergentes de Swaydesk podían recibir lo que escribías en la pantalla de bloqueo, incluida la contraseña. Cierra la sesión y vuelve a entrar después de actualizar.

El código fuente está en GitHub: [github.com/nielsonrolim/swaydesk](https://github.com/nielsonrolim/swaydesk).
