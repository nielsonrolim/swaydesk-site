---
title: Swaydesk
facts:
  - {k: base, v: "Sway, el compositor Wayland en mosaico"}
  - {k: stack, v: "Rust · GTK 4 · layer-shell"}
  - {k: distros, v: "Debian · Ubuntu · Mint · Arch"}
  - {k: idiomas, v: "Português · English · Español"}
hero:
  status: "estable · paquetes en OBS"
  title: ["Ligero como un tiling WM.", "Completo como un escritorio."]
  lead: "Barra, dock, cuadrícula de aplicaciones, notificaciones, inicio de sesión y pantalla de bloqueo, escritos en Rust y GTK 4. Ligero, rápido y todo con el teclado cuando quieras."
  install: "Instalar"
  watch: "Verlo en acción"
  distros: "Debian 13 · Ubuntu 26.04 · Linux Mint 27 · Arch Linux · CachyOS"
  independent: "Proyecto independiente, sin afiliación ni respaldo del proyecto Sway."
  alt: "Escritorio de Swaydesk en Debian 13: terminal, gestor de archivos y editor lado a lado, la barra arriba y la dock abajo"
  caption_dark: "Debian 13 · Sway 1.10 · tema oscuro"
  caption_light: "Debian 13 · Sway 1.10 · tema claro"
  badge: "# abre la cuadrícula de aplicaciones"
demo:
  kicker: "## míralo en acción"
  title: "Un recorrido por Swaydesk."
  play: "Reproducir el video de demostración"
  chapters: "Capítulos"
  all: "Ver todos los capítulos →"
components:
  kicker: "## componentes"
  title: "Programas propios, escritos en Rust."
  lead: "Nada de parches sueltos. Cada pieza de Swaydesk está hecha para hablar con las demás, con el mismo tema y el mismo color de acento."
  items:
    - {icon: bar, name: "Barra", text: "Red, Bluetooth, audio, batería, brillo y calendario, cada uno con su ventana emergente."}
    - {icon: dock, name: "Dock", text: "Aplicaciones fijadas y abiertas, siempre a mano."}
    - {icon: grid, name: "Cuadrícula de aplicaciones", text: "Todas las aplicaciones en una pantalla, con búsqueda."}
    - {icon: bell, name: "Centro de notificaciones", text: "Historial y modo No molestar."}
    - {icon: clip, name: "Portapapeles", text: "Historial de lo que copiaste."}
    - {icon: lock, name: "Inicio de sesión y bloqueo", text: "Pantalla de inicio de sesión y pantalla de bloqueo propias."}
    - {icon: switch, name: "Alt+Tab", text: "Cambio de ventanas como ya lo conoces."}
    - {icon: capture, name: "Captura y grabación", text: "Capturas y grabación de pantalla."}
    - {icon: theme, name: "Temas y acento", text: "Una aplicación para el tema, los iconos y el color de acento."}
shortcuts:
  kicker: "## lo que encuentras"
  title: "Tus atajos. Tu forma de trabajar."
  lead: "Viene con el esquema Swaydesk. ¿Prefieres otro? Cambia de perfil."
  profiles: "perfiles de atajos"
  default: "predeterminado"
  items:
    - {name: "Mosaico sin esfuerzo", text: "Las ventanas se organizan solas. Cuando lo necesites, haz flotar una, ponla en pantalla completa o apártala a un lado."}
    - {name: "Aspecto unificado", text: "El tema, los iconos y el color de acento valen para la barra, la dock, las ventanas emergentes y las aplicaciones GTK y libadwaita."}
    - {name: "Multilingüe", text: "Portugués, inglés y español, en el escritorio y en el instalador."}
    - {name: "Extras de sesión", text: "Agente de contraseñas, llavero, portal para compartir pantalla y avisos de actualizaciones."}
install:
  kicker: "## instalar"
  title: "Elige tu distribución."
  lead: "Paquetes firmados en Open Build Service. El escritorio que ya tienes sigue en la pantalla de inicio de sesión."
  iso: "¿Prefieres probarlo? Descarga la ISO"
  steps: "Ver instrucciones →"
  cards:
    - {tab: debian, name: "Debian", sub: "13 / testing", cmd: "sudo apt install swaydesk-desktop"}
    - {tab: ubuntu, name: "Ubuntu · Mint", sub: "26.04 / Mint 27", cmd: "sudo apt install swaydesk-desktop"}
    - {tab: arch, name: "Arch Linux", sub: "rolling", cmd: "sudo pacman -Syu swaydesk-desktop pipewire-jack pipewire-pulse"}
---
