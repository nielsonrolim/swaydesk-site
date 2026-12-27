---
title: Instalar
prompt: "sudo apt install swaydesk-desktop"
crumb: install
description: Como instalar o Swaydesk pelos pacotes, no Debian 13 e testing, no Ubuntu 26.04, no Linux Mint 27 e no Arch Linux.
---
Os pacotes vêm de um repositório no [Open Build Service](https://build.opensuse.org/), assinado com a chave do projeto. O desktop que você já tem continua na tela de login, e as atualizações chegam com o `apt upgrade` ou o `pacman -Syu` de sempre.

Precisa de Debian 13 ou testing, Ubuntu 26.04, Linux Mint 27 ou Arch Linux (o CachyOS também é testado), de 64 bits (x86_64), e de uma placa de vídeo Intel, AMD ou NVIDIA com driver para Wayland. Escolha a sua distro e rode um passo por vez:

{{< distros >}}
{{< distro id="debian" name="Debian 13" >}}
{{< steps >}}
{{< step text="Instale o `curl`, que baixa o pacote do repositório." >}}
sudo apt install curl
{{< /step >}}
{{< step text="Baixe o pacote `swaydesk-archive-keyring`: ele adiciona o repositório e a chave do projeto." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Debian_13/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Confira o arquivo baixado. O comando tem de mostrar `OK`; se não mostrar, pare aqui, apague o arquivo e não continue." >}}
echo "2527bebb378c926e631fb367f2ccb18120cea26617c3a90b859c633cb2845700  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c
{{< /step >}}
{{< step text="Instale-o. Ele põe a chave em `/usr/share/keyrings/` e o repositório em `/etc/apt/sources.list.d/swaydesk.sources`, e daí em diante mantém os dois atualizados." >}}
sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Opcional, antes do passo 6: veja a impressão digital da chave instalada (precisa do `gpg`: `sudo apt install gpg`)." fpr="installed" >}}
gpg --show-keys /usr/share/keyrings/swaydesk-archive-keyring.asc
{{< /step >}}
{{< step text="Atualize a lista de pacotes e instale o Swaydesk." >}}
sudo apt update && sudo apt install swaydesk-desktop
{{< /step >}}
{{< /steps >}}
{{< oneline text="Depois do passo 1 (curl), os outros passos encadeados: se o arquivo baixado não for o esperado, nada é instalado." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Debian_13/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
echo "2527bebb378c926e631fb367f2ccb18120cea26617c3a90b859c633cb2845700  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c && sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
sudo apt update && sudo apt install swaydesk-desktop
{{< /oneline >}}
<p class="distro__note">No Debian com o GDM, trocar para a tela de login do Swaydesk só com o <code>systemctl</code> não dura: veja <a href="/pt-br/guide/first-steps/#gdm">os comandos para o GDM</a>.</p>
{{< /distro >}}
{{< distro id="debian-testing" name="Debian testing" >}}
<p class="distro__note">Distribuição contínua: o Swaydesk é testado nela a cada lançamento, mas atualizações da própria distribuição podem exigir correções depois.</p>
<p class="distro__note">Não há ISO do Swaydesk para o Debian testing: numa instalação do zero, instale o Debian testing primeiro e depois siga estes passos.</p>
{{< steps >}}
{{< step text="Instale o `curl`, que baixa o pacote do repositório." >}}
sudo apt install curl
{{< /step >}}
{{< step text="Baixe o pacote `swaydesk-archive-keyring`: ele adiciona o repositório e a chave do projeto." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Debian_Testing/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Confira o arquivo baixado. O comando tem de mostrar `OK`; se não mostrar, pare aqui, apague o arquivo e não continue." >}}
echo "0fa0971606384baf62a634376006c5b01e52a095795f88c730dc8e07104cb664  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c
{{< /step >}}
{{< step text="Instale-o. Ele põe a chave em `/usr/share/keyrings/` e o repositório em `/etc/apt/sources.list.d/swaydesk.sources`, e daí em diante mantém os dois atualizados." >}}
sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Opcional, antes do passo 6: veja a impressão digital da chave instalada (precisa do `gpg`: `sudo apt install gpg`)." fpr="installed" >}}
gpg --show-keys /usr/share/keyrings/swaydesk-archive-keyring.asc
{{< /step >}}
{{< step text="Atualize a lista de pacotes e instale o Swaydesk." >}}
sudo apt update && sudo apt install swaydesk-desktop
{{< /step >}}
{{< /steps >}}
{{< oneline text="Depois do passo 1 (curl), os outros passos encadeados: se o arquivo baixado não for o esperado, nada é instalado." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Debian_Testing/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
echo "0fa0971606384baf62a634376006c5b01e52a095795f88c730dc8e07104cb664  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c && sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
sudo apt update && sudo apt install swaydesk-desktop
{{< /oneline >}}
<p class="distro__note">No Debian com o GDM, trocar para a tela de login do Swaydesk só com o <code>systemctl</code> não dura: veja <a href="/pt-br/guide/first-steps/#gdm">os comandos para o GDM</a> (testados no Debian 13, não no testing).</p>
{{< /distro >}}
{{< distro id="ubuntu" name="Ubuntu 26.04 / Mint 27" >}}
<p class="distro__note">Não há ISO do Swaydesk para o Ubuntu nem para o Linux Mint: numa instalação do zero, instale o Ubuntu 26.04 ou o Linux Mint 27 primeiro e depois siga estes passos.</p>
{{< steps >}}
{{< step text="Instale o `curl`, que baixa o pacote do repositório." >}}
sudo apt install curl
{{< /step >}}
{{< step text="Baixe o pacote `swaydesk-archive-keyring`: ele adiciona o repositório e a chave do projeto." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/xUbuntu_26.04/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Confira o arquivo baixado. O comando tem de mostrar `OK`; se não mostrar, pare aqui, apague o arquivo e não continue." >}}
echo "a34f455e495c69a2c5dd94ff8ce6dd0618ec569d6b010010c2360432f6029020  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c
{{< /step >}}
{{< step text="Instale-o. Ele põe a chave em `/usr/share/keyrings/` e o repositório em `/etc/apt/sources.list.d/swaydesk.sources`, e daí em diante mantém os dois atualizados." >}}
sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb
{{< /step >}}
{{< step text="Opcional, antes do passo 6: veja a impressão digital da chave instalada (precisa do `gpg`: `sudo apt install gpg`)." fpr="installed" >}}
gpg --show-keys /usr/share/keyrings/swaydesk-archive-keyring.asc
{{< /step >}}
{{< step text="Atualize a lista de pacotes e instale o Swaydesk." >}}
sudo apt update && sudo apt install swaydesk-desktop
{{< /step >}}
{{< /steps >}}
{{< oneline text="Depois do passo 1 (curl), os outros passos encadeados: se o arquivo baixado não for o esperado, nada é instalado." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/xUbuntu_26.04/all/swaydesk-archive-keyring_2026.11.20_all.deb -o ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
echo "a34f455e495c69a2c5dd94ff8ce6dd0618ec569d6b010010c2360432f6029020  $HOME/swaydesk-archive-keyring_2026.11.20_all.deb" | sha256sum -c && sudo dpkg -i ~/swaydesk-archive-keyring_2026.11.20_all.deb && rm ~/swaydesk-archive-keyring_2026.11.20_all.deb &&
sudo apt update && sudo apt install swaydesk-desktop
{{< /oneline >}}
<p class="distro__note">No Ubuntu e no Mint, as janelas do próprio GTK (como o seletor de arquivos) precisam do pacote de idioma do GNOME da sua língua. O Swaydesk mostra um aviso, uma vez, com o comando; você também pode instalá-lo já, por exemplo para o português: <code>sudo apt install language-pack-gnome-pt</code>.</p>

<p id="gdm-login"><strong>No Ubuntu 26.04, o GDM pode voltar a ser a tela de login.</strong> Se você trocou o GDM pela tela de login do Swaydesk, uma atualização do pacote <code>gdm3</code> traz o GDM de volta na próxima reinicialização. Ainda dá para entrar: escolha "Sway Desktop" na lista de sessões do GDM. Não é novidade da 0.2.4: a 0.2.3 também é afetada. Para ter de volta a tela de login do Swaydesk, rode estes três comandos e reinicie; o último a mantém quando o <code>gdm3</code> é reinstalado ou reconfigurado:</p>
{{< cmd >}}
sudo systemctl disable gdm3
sudo systemctl enable greetd
echo /usr/sbin/greetd | sudo tee /etc/X11/default-display-manager
{{< /cmd >}}
<p>Para voltar ao GDM depois, rode estes e reinicie:</p>
{{< cmd >}}
sudo systemctl disable greetd
echo /usr/sbin/gdm3 | sudo tee /etc/X11/default-display-manager
sudo systemctl enable gdm3
{{< /cmd >}}

{{< /distro >}}
{{< distro id="arch" name="Arch Linux" >}}
<p class="distro__note">Distribuição contínua: o Swaydesk é testado nela a cada lançamento, mas atualizações da própria distribuição podem exigir correções depois.</p>
<p class="distro__note">O CachyOS também é testado, com estes mesmos passos. Ele já vem com o <code>jack2</code>: tire o <code>pipewire-jack</code> do comando, e o <code>jack2</code> fica; o pacman não pergunta nada sobre ele.</p>
{{< steps >}}
{{< step text="Adicione o repositório ao fim do `/etc/pacman.conf` (uma vez só)." >}}
printf '\n[home_nielsonrolim_Arch]\nServer = https://download.opensuse.org/repositories/home:/nielsonrolim/Arch/$arch\n' | sudo tee -a /etc/pacman.conf >/dev/null
{{< /step >}}
{{< step text="Baixe a chave do repositório." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Arch/x86_64/home_nielsonrolim_Arch.key -o ~/swaydesk.key
{{< /step >}}
{{< step text="Mostre a impressão digital da chave baixada." fpr="plain" >}}
gpg --show-keys ~/swaydesk.key
{{< /step >}}
{{< step text="Adicione a chave ao chaveiro do pacman e assine-a localmente, para o pacman confiar nela. Antes, o comando confere a chave de novo e recusa qualquer outra, como no passo 3." >}}
gpg --show-keys --with-colons ~/swaydesk.key | grep -E '^(pub|sub|fpr):' | cut -d: -f1,10 | tr '\n' ' ' | grep -qx 'pub: fpr:71A5E6CB39B9844E42CE42D35815F0B65BE1CFB9 ' &&
sudo pacman-key --add ~/swaydesk.key &&
sudo pacman-key --lsign-key 71A5E6CB39B9844E42CE42D35815F0B65BE1CFB9 &&
rm ~/swaydesk.key
{{< /step >}}
{{< step text="Instale o Swaydesk junto com duas partes do PipeWire. `pipewire-jack`: o gravador de tela precisa de uma biblioteca JACK, e esta leva o JACK pelo PipeWire; se você já usa o `jack2`, fique com ele e tire este do comando. `pipewire-pulse`: o popup de áudio, a gravação de tela com som e a maioria dos apps falam PulseAudio, e este leva isso pelo PipeWire; se você usa o PulseAudio de verdade, tire este." >}}
sudo pacman -Syu swaydesk-desktop pipewire-jack pipewire-pulse
{{< /step >}}
{{< /steps >}}
{{< oneline text="Os mesmos passos, encadeados: se a chave baixada não tiver a impressão digital certa, nada é adicionado nem instalado. Na última linha, tire o `pipewire-jack` se você usa o `jack2`, e o `pipewire-pulse` se usa o PulseAudio." >}}
curl -fsSL https://download.opensuse.org/repositories/home:/nielsonrolim/Arch/x86_64/home_nielsonrolim_Arch.key -o ~/swaydesk.key &&
gpg --show-keys --with-colons ~/swaydesk.key | grep -E '^(pub|sub|fpr):' | cut -d: -f1,10 | tr '\n' ' ' | grep -qx 'pub: fpr:71A5E6CB39B9844E42CE42D35815F0B65BE1CFB9 ' &&
sudo pacman-key --add ~/swaydesk.key &&
sudo pacman-key --lsign-key 71A5E6CB39B9844E42CE42D35815F0B65BE1CFB9 &&
rm ~/swaydesk.key &&
printf '\n[home_nielsonrolim_Arch]\nServer = https://download.opensuse.org/repositories/home:/nielsonrolim/Arch/$arch\n' | sudo tee -a /etc/pacman.conf >/dev/null &&
sudo pacman -Syu swaydesk-desktop pipewire-jack pipewire-pulse
{{< /oneline >}}
<p class="distro__note">No Arch, o aviso de atualizações do Swaydesk cuida dos repositórios, do AUR, dos apps Flatpak e do firmware, e por isso a parte de atualizações da loja vem desativada. <a href="/pt-br/guide/config/#atualizações-no-arch">Como mudar isso</a>.</p>
{{< /distro >}}
{{< /distros >}}

## Depois de instalar

Saia da sessão e, na tela de login de sempre, escolha **Sway Desktop**. Os [primeiros passos](/pt-br/guide/first-steps/) explicam o resto.

A tela de login do Swaydesk é opcional se você já tem uma (GDM, SDDM, LightDM). Sem um gerenciador de login, como numa instalação mínima ou de servidor, o sistema abre num console de texto, e é o `swaydesk-greeter` que dá o login gráfico: veja [como instalar e como voltar](/pt-br/guide/first-steps/#a-tela-de-login-do-swaydesk).

## Os pacotes

| Pacote | O que traz |
| --- | --- |
| `swaydesk-desktop` | A sessão completa, "Sway Desktop" na tela de login, com todos os componentes |
| `swaydesk-greeter` | A tela de login do Swaydesk, sobre o greetd: opcional com outro gerenciador de login, necessária para entrar no modo gráfico sem um |
| `swaydesk-archive-keyring` | Só Debian, Ubuntu e Mint: a chave e o repositório, sempre em dia |

Os pacotes estão na versão 0.2.4, estável: veja as [notas do lançamento](https://github.com/nielsonrolim/swaydesk/releases/tag/v0.2.4) e o [histórico de mudanças](https://github.com/nielsonrolim/swaydesk/blob/main/CHANGELOG.md). As versões novas chegam como atualizações: no Debian e no Ubuntu pelo `sudo apt upgrade`, pelo `sudo apt full-upgrade` ou pela loja de apps (GNOME Software), não pelo `apt-get upgrade`, que segura os pacotes que uma versão nova acrescenta; no Arch por um `sudo pacman -Syu` completo.

**Se você está na 0.2.3 ou numa versão anterior, atualize:** a 0.2.4 corrige um problema em que menus e popups do Swaydesk podiam receber o que você digitava na tela de bloqueio, inclusive a senha. Saia e entre de novo depois de atualizar.

O código-fonte está no GitHub: [github.com/nielsonrolim/swaydesk](https://github.com/nielsonrolim/swaydesk).
