---
title: Swaydesk
facts:
  - {k: base, v: "Sway, compositor tiling Wayland"}
  - {k: stack, v: "Rust · GTK 4 · layer-shell"}
  - {k: distros, v: "Debian · Ubuntu · Mint · Arch"}
  - {k: idiomas, v: "Português · English · Español"}
hero:
  status: "estável · pacotes no OBS"
  title: ["Leve como um tiling WM.", "Completo como um desktop."]
  lead: "Barra, dock, grade de apps, notificações, login e bloqueio de tela, escritos em Rust e GTK 4. Leve, rápido e todo pelo teclado quando você quer."
  install: "Instalar"
  watch: "Ver em ação"
  distros: "Debian 13 · Ubuntu 26.04 · Linux Mint 27 · Arch Linux · CachyOS"
  independent: "Projeto independente, sem afiliação ou endosso do projeto Sway."
  alt: "Desktop do Swaydesk no Debian 13: terminal, gerenciador de arquivos e editor lado a lado, barra no topo e dock embaixo"
  caption_dark: "Debian 13 · Sway 1.10 · tema escuro"
  caption_light: "Debian 13 · Sway 1.10 · tema claro"
  badge: "# abre a grade de apps"
demo:
  kicker: "## veja em ação"
  title: "Um passeio pelo Swaydesk."
  play: "Reproduzir vídeo de demonstração"
  chapters: "Capítulos"
  all: "Ver todos os capítulos →"
components:
  kicker: "## componentes"
  title: "Programas próprios, escritos em Rust."
  lead: "Nada de colcha de retalhos. Cada peça do Swaydesk foi feita para conversar com as outras, com o mesmo tema e a mesma cor de destaque."
  items:
    - {icon: bar, name: "Barra", text: "Rede, Bluetooth, áudio, bateria, brilho e calendário, cada um com seu popup."}
    - {icon: dock, name: "Dock", text: "Apps fixados e abertos, sempre à mão."}
    - {icon: grid, name: "Grade de apps", text: "Todos os aplicativos numa tela, com busca."}
    - {icon: bell, name: "Central de notificações", text: "Histórico e modo Não perturbe."}
    - {icon: clip, name: "Área de transferência", text: "Histórico do que você copiou."}
    - {icon: lock, name: "Login e bloqueio", text: "Tela de login e tela de bloqueio próprias."}
    - {icon: switch, name: "Alt+Tab", text: "Troca de janelas como você já conhece."}
    - {icon: capture, name: "Screenshots e gravação", text: "Da tela inteira, de uma região ou de uma janela, e gravação de tela."}
    - {icon: theme, name: "Temas e destaque", text: "Um app para tema, ícones e cor de destaque."}
shortcuts:
  kicker: "## o que você encontra"
  title: "Seus atalhos. Seu jeito de trabalhar."
  lead: "Vem com o esquema Swaydesk. Prefere outro? Troque de perfil."
  profiles: "perfis de atalhos"
  default: "padrão"
  items:
    - {name: "Tiling sem esforço", text: "As janelas se organizam sozinhas. Quando precisar, flutue, ponha em tela cheia ou estacione de lado."}
    - {name: "Visual unificado", text: "Tema, ícones e cor de destaque valem para barra, dock, popups e apps GTK e libadwaita."}
    - {name: "Multilíngue", text: "Português, inglês e espanhol, no desktop e no instalador."}
    - {name: "Extras de sessão", text: "Agente de senha, chaveiro, portal de compartilhamento de tela e aviso de atualizações."}
install:
  kicker: "## instalar"
  title: "Escolha sua distro."
  lead: "Pacotes assinados no Open Build Service. O desktop que você já tem continua na tela de login."
  iso: "Prefere testar? Baixe a ISO"
  steps: "Ver instruções →"
  cards:
    - {tab: debian, name: "Debian", sub: "13 / testing", cmd: "sudo apt install swaydesk-desktop"}
    - {tab: ubuntu, name: "Ubuntu · Mint", sub: "26.04 / Mint 27", cmd: "sudo apt install swaydesk-desktop"}
    - {tab: arch, name: "Arch Linux", sub: "rolling", cmd: "sudo pacman -Syu swaydesk-desktop pipewire-jack pipewire-pulse"}
---
