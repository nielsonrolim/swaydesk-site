---
title: Primeros pasos
prompt: "swaydesk-desktop-config setup"
crumb: guide/first-steps
weight: 1
description: Cómo iniciar sesión en Swaydesk y qué hacer la primera vez.
---
Con los paquetes instalados, Swaydesk aparece como una sesión más en la pantalla de inicio de sesión. El escritorio que ya tenías sigue ahí, y los dos mantienen su configuración por separado.

## Iniciar sesión

Si ya usas una pantalla de inicio de sesión, como la de GNOME (GDM), la de KDE (SDDM) o la de Mint y Xfce (LightDM), **no hay nada que hacer más que elegir la sesión**. Swaydesk aparece ahí como una opción más, y el escritorio que ya tenías se queda:

- **GDM:** haz clic en tu nombre y, antes de escribir la contraseña, en el icono del engranaje de la esquina inferior derecha;
- **SDDM:** usa el menú de sesión de la esquina inferior izquierda;
- **LightDM:** usa el icono o el menú de sesión (en Mint, junto a tu nombre; en otros temas, en el panel superior).

Elige **Sway Desktop** y escribe tu contraseña. La pantalla de inicio de sesión recuerda la elección para la próxima vez. Si también ves una sesión llamada solo **Sway**, esa viene del paquete de Sway y no tiene nada de Swaydesk: usa **Sway Desktop**.

### La pantalla de inicio de sesión de Swaydesk

Swaydesk también tiene una pantalla de inicio de sesión propia, el paquete `swaydesk-greeter`, con el mismo aspecto que la pantalla de bloqueo. Con GDM, SDDM o LightDM es opcional. Sin un gestor de inicio de sesión, como en una instalación mínima o de servidor, el sistema arranca en una consola de texto, y es la que te da un inicio de sesión gráfico. Lo que hace:

- lista las cuentas de la computadora con sus imágenes, además de **Otro usuario…** para escribir un nombre;
- recuerda la última cuenta y la sesión de cada persona, con **Sway Desktop** al principio de la lista;
- después de la contraseña, pide lo que el sistema necesite, como un código o una contraseña nueva cuando la anterior venció;
- usa la distribución del teclado y el idioma del sistema, y tiene botones para suspender, reiniciar y apagar.

Funciona sobre greetd. En Debian y Ubuntu, greetd se activa por sí mismo solo cuando la computadora no tiene otra pantalla de inicio de sesión; con GDM, SDDM o LightDM, nada cambia hasta que hagas el cambio. Antes, ten instalado el paquete `swaydesk-desktop` ([cómo instalarlo](/es/install/)): trae la sesión de Swaydesk, y sin él esta pantalla preselecciona otra sesión:

En Debian, Ubuntu y Mint:

```
sudo apt install swaydesk-desktop
```

En Arch:

```
sudo pacman -Syu swaydesk-desktop pipewire-jack pipewire-pulse
```

En Arch, omite `pipewire-jack` si usas `jack2` (CachyOS ya lo trae), y `pipewire-pulse` si usas PulseAudio.

Después, instala la pantalla de inicio de sesión (en Debian, Ubuntu y Mint; el comando de Arch está más abajo):

```
sudo apt install swaydesk-greeter
```

Después, haz el cambio. Con GDM en Debian y Ubuntu, usa [los comandos para GDM](#gdm). Con SDDM o LightDM en Debian, Ubuntu o Mint, no probamos el cambio ni la vuelta, y volver solo con `systemctl` puede dejar la computadora solo con el inicio de sesión en texto: recomendamos conservar la pantalla de inicio de sesión que tienes. En Arch, con [el repositorio agregado](/es/install/#arch), los comandos son estos, que no probamos (con `sddm` o `lightdm` en lugar de `gdm`, si es el tuyo; sin otra pantalla de inicio de sesión, omite la línea del `disable`):

```
sudo pacman -Syu swaydesk-greeter &&
sudo systemctl disable gdm &&
sudo systemctl enable greetd
```

Si alguno se detiene con un error, no reinicies antes de activar de nuevo la pantalla de inicio de sesión anterior (`sudo systemctl enable gdm`, `sddm` o `lightdm`). En Arch, pacman no activa servicios: después de instalar, ejecuta `sudo systemctl enable greetd`. En todas las distribuciones, las sesiones que abres desde esta pantalla de inicio de sesión usan el servicio PAM propio del paquete, `/etc/pam.d/swaydesk-greeter`, que también desbloquea tu llavero cuando inicias sesión. Si personalizaste `/etc/pam.d/greetd` (un lector de huellas, una llave de seguridad), haz ese cambio en `/etc/pam.d/swaydesk-greeter`.

Para volver a la pantalla de inicio de sesión que tenías: con GDM en Debian o Ubuntu, usa [los comandos para GDM](#gdm), no solo `systemctl`. En Arch (no probado), ejecuta `sudo systemctl disable greetd`, activa de nuevo la anterior (`sudo systemctl enable gdm`, `sddm` o `lightdm`) y reinicia. Con SDDM o LightDM en Debian, Ubuntu o Mint, la vuelta no está probada, y solo con `systemctl` puede quedar únicamente el inicio de sesión en texto. Mira también las [preguntas frecuentes](/es/guide/faq/#cómo-vuelvo-a-la-pantalla-de-inicio-de-sesión-que-usaba-antes).

#### GDM en Debian y Ubuntu {#gdm}

Estos comandos se probaron en Debian 13 y Ubuntu 26.04. Solo con `systemctl`, una actualización del paquete `gdm3` vuelve a poner GDM en el siguiente reinicio. Antes de quitar `swaydesk-greeter`, vuelve a GDM con los comandos de abajo, o la computadora puede quedarse sin pantalla de inicio de sesión gráfica. Para volver, el paquete `gdm3` debe seguir instalado. Antes, ten instalado el paquete `swaydesk-desktop`: trae la sesión de Swaydesk, y sin él esta pantalla preselecciona otra sesión. Para cambiar a la pantalla de inicio de sesión de Swaydesk, ejecuta estos y reinicia. Si alguno se detiene con un error, no reinicies antes de volver a GDM con los comandos de más abajo:

```
sudo apt install swaydesk-greeter &&
sudo systemctl disable gdm3 &&
sudo systemctl enable greetd &&
echo /usr/sbin/greetd | sudo tee /etc/X11/default-display-manager
```

**Para volver a GDM en Debian 13**, ejecuta estos y reinicia. Ahí no uses `systemctl enable gdm3`: no hace nada, y la computadora arrancaría sin pantalla de inicio de sesión gráfica. El último comando puede mostrar `gdm.service is not active, cannot reload`, que no es un problema. También puede mostrar `invoke-rc.d: initscript gdm3, action "reload" failed.`, que tampoco es un problema. Si muestra cualquier otro error, ejecútalo de nuevo antes de reiniciar.

```
sudo systemctl disable greetd
echo /usr/sbin/gdm3 | sudo tee /etc/X11/default-display-manager
sudo dpkg-reconfigure gdm3
```

**Para volver a GDM en Ubuntu**, ejecuta estos y reinicia. Si el último comando muestra un error, no reinicies: ejecuta `sudo apt install gdm3` y después estos de nuevo.

```
sudo systemctl disable greetd
echo /usr/sbin/gdm3 | sudo tee /etc/X11/default-display-manager
sudo systemctl enable gdm3
```

**¿Solo aparece el inicio de sesión en texto en Debian?** Si, después de cambiar entre GDM y la pantalla de inicio de sesión de Swaydesk, la computadora arranca solo con el inicio de sesión en texto, entra ahí con tu usuario y contraseña, ejecuta estos para recuperar GDM y luego `sudo reboot`:

```
echo /usr/sbin/gdm3 | sudo tee /etc/X11/default-display-manager
sudo dpkg-reconfigure gdm3
```

## Lo que verás

- **La barra de arriba:** los espacios de trabajo del 1 al 9 a la izquierda, el clima y el reloj en el centro, y a la derecha los iconos de la bandeja, el portapapeles, la distribución del teclado, el sistema, el brillo, la cafeína, el Bluetooth, la red, el volumen y la batería, además del botón de apagado. Haz clic en cualquier icono para abrir su ventana emergente.
- **La dock de abajo:** tus aplicaciones fijadas, las abiertas y el botón de la cuadrícula de aplicaciones. Se aparta cuando una ventana necesita su espacio y vuelve cuando empujas el puntero contra el centro del borde inferior.
- **La cuadrícula de aplicaciones:** presiona y suelta `Super` (la tecla del logotipo) para mostrar u ocultar todas las aplicaciones instaladas, con búsqueda.

Los atajos siguen el esquema Swaydesk, inspirado en KDE Plasma con Krohnkite, y puedes cambiarlos por las teclas de i3, Sway, Hyprland, niri o dwm. La lista completa, perfil por perfil, está en la página de [atajos](/es/shortcuts/), y hay un recorrido por cada pieza en [El escritorio](/es/guide/desktop/).

## Lo que prepara el primer inicio de sesión

La primera vez que inicias sesión, la sesión copia a tu carpeta personal los archivos que todavía no tienes. Nunca sobrescribe nada, y lo que copia es tuyo para editar:

- `~/.config/swaydesk/config.toml`, la configuración del escritorio: idioma, tema, iconos y color de acento. Si el tema predeterminado no está instalado, empieza con `Adwaita-dark`;
- `~/.config/sway/config.d/99-local.conf`, la configuración de esta computadora, con ejemplos comentados (el teclado del sistema tiene su propio archivo, `10-system-keyboard.conf`);
- el primer conjunto de aplicaciones fijadas en la dock: el administrador de archivos y la terminal.

También aplica el tema y el color de acento a las aplicaciones GTK, la barra, la dock y las ventanas emergentes. Mira [Configuración](/es/guide/config/) para los detalles.

**El llavero en Debian 13:** en el primer inicio de sesión de cada usuario, un aviso ("Primer inicio de sesión: escribe tu contraseña una vez para activar el llavero. A partir del próximo inicio de sesión, se abre solo.") va seguido de la petición de contraseña del llavero (**Desbloquear el depósito de claves de inicio**). Escribe tu contraseña de inicio de sesión. Pasa solo una vez: a partir del próximo inicio de sesión, el llavero se abre solo. Es una limitación de gnome-keyring 48 en Debian; Ubuntu 26.04 y Arch no están afectados.

## Lo primero que hacer

- **Tema y color de acento:** abre la aplicación **Tema del escritorio** desde la cuadrícula de aplicaciones. Elige una familia de temas, un modo (Claro, Mixto u Oscuro) y un color; **Aplicar** cambia todo de una vez, y la ventana sigue abierta para que pruebes otra combinación.
- **Pantallas:** abre la aplicación **Pantallas** desde la cuadrícula de aplicaciones para ajustar la posición, la resolución y la escala de tus pantallas. Cada conjunto de monitores guarda tu elección, que vuelve sola cuando conectas las mismas pantallas.
- **Teclado:** Swaydesk empieza con la distribución del sistema. Para usar dos distribuciones, por ejemplo US y US International, edita `99-local.conf` (mira [Configuración](/es/guide/config/)). `Super`+`Space` cambia entre ellas, y el icono del teclado de la barra muestra la actual.
- **Wi-Fi:** haz clic en el icono de red de la barra, elige la red y escribe la contraseña.
- **Bluetooth:** haz clic en el icono de Bluetooth, actívalo y busca para vincular un dispositivo nuevo.
- **Sonido:** haz clic en el icono del volumen para elegir la salida y el micrófono.
