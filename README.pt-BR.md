 <div align="center">

<img src="docs/assets/wacos-logo.jpg" alt="Logo do WacOS" width="140" height="140">

# WacOS

**macOS sobre o Windows 11: barra de menus, Dock, Finder, Spotlight, Central de Controle e Liquid Glass, em C++ nativo.**

> [!IMPORTANT]
> **Código-fonte e Releases em [`the-anonymous-vigilante/WacOS_2.0`](https://github.com/the-anonymous-vigilante/WacOS_2.0)**  
> Todo o código-fonte (`src/`), scripts de compilação (`build.cmd`), ferramentas (`tools/`), instalador (`instalador/`) e pacotes de ícones (`icones/`) estão em [**`https://github.com/the-anonymous-vigilante/WacOS_2.0`**](https://github.com/the-anonymous-vigilante/WacOS_2.0) (vinculados aqui via submódulo [`WacOS_2.0`](./WacOS_2.0)).
>
> - **Ver / Baixar o código:** https://github.com/the-anonymous-vigilante/WacOS_2.0
> - **Clonar com o código incluído:** `git clone --recurse-submodules https://github.com/smartworldarafath/WacOS.git`

<p align="center">
  <a href="#instalação"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-windows.svg"><img src="docs/badges/light/pill-windows.svg" alt="Windows 11" height="44"></picture></a>
  <a href="#compilação"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-cpp.svg"><img src="docs/badges/light/pill-cpp.svg" alt="Native C++20" height="44"></picture></a>
  <a href="#capturas-de-tela"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-glass.svg"><img src="docs/badges/light/pill-glass.svg" alt="Liquid Glass" height="44"></picture></a>
  <a href="#capturas-de-tela"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-themes.svg"><img src="docs/badges/light/pill-themes.svg" alt="4 macOS Themes" height="44"></picture></a>
  <a href="#recursos"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-apps.svg"><img src="docs/badges/light/pill-apps.svg" alt="19+ Native Apps" height="44"></picture></a>
  <a href="#siri-com-ia"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-siri.svg"><img src="docs/badges/light/pill-siri.svg" alt="Siri with AI" height="44"></picture></a>
  <a href="#recursos"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-lang.svg"><img src="docs/badges/light/pill-lang.svg" alt="15 Languages" height="44"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/the-anonymous-vigilante/WacOS_2.0"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-source.svg"><img src="docs/badges/light/btn-source.svg" alt="Código-fonte WacOS 2.0" height="48"></picture></a>
  <a href="https://codeberg.org/smartworldarafath/WacOS"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-codeberg.svg"><img src="docs/badges/light/btn-codeberg.svg" alt="Espelho Codeberg smartworldarafath/WacOS" height="48"></picture></a>
  <a href="https://bitbucket.org/smartworldarafath/wacos"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-bitbucket.svg"><img src="docs/badges/light/btn-bitbucket.svg" alt="Espelho Bitbucket smartworldarafath/wacos" height="48"></picture></a>
  <a href="https://github.com/the-anonymous-vigilante/WacOS_2.0/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-download.svg"><img src="docs/badges/light/btn-download.svg" alt="Baixar WacOS para Windows 11" height="48"></picture></a>
  <a href="https://discord.gg/bDVydgSKPv"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-discord.svg"><img src="docs/badges/light/btn-discord.svg" alt="Discord do WacOS" height="48"></picture></a>
  <a href="https://www.supportkori.com/arafathrahman"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-supportkori.svg"><img src="docs/badges/light/btn-supportkori.svg" alt="Apoiar via SupportKori" height="48"></picture></a>
  <a href="#apoie-o-projeto"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-redotpay.svg"><img src="docs/badges/light/btn-redotpay.svg" alt="Apoiar via RedotPay 1965421414" height="48"></picture></a>
</p>

</div>

O WacOS funciona sobre o Windows (com o mesmo kernel, drivers e aplicativos) e substitui os elementos com os quais você interage visualmente: a barra de menus, o Dock, o Finder, o Spotlight, a Central de Controle, a Central de Notificações, o Mission Control, o Launchpad, as barras de título das janelas e um conjunto de aplicativos integrados. Escolha o novo visual do macOS 27 **Golden Gate**, o visual do macOS Tahoe com Liquid Glass, o visual do macOS Sequoia ou o clássico visual Aqua do **Mac OS X Leopard** (2007).

Tudo é desenvolvido em C++ nativo (Win32, Direct2D, DirectComposition). Sem Electron e sem visualizações da Web. Utiliza cerca de 750 MB de RAM e menos de 1% de CPU em uma área de trabalho de 3440×1440.

https://github.com/user-attachments/assets/02e58b90-9ccb-4b63-852a-8c0ebd2c3375

**Conteúdo:** [Capturas de tela](#capturas-de-tela) · [Recursos](#recursos) · [Siri com IA](#siri-com-ia) · [Instalação](#instalação) · [É seguro?](#é-seguro) · [Roteiro](#roteiro) · [Apoie o projeto](#apoie-o-projeto) · [Compilação](#compilação) · [Licença](#licença)

## Capturas de tela

Quatro temas disponíveis em Ajustes do Sistema > Aparência > Tema. A troca de temas nunca altera seu papel de parede.

### 1. macOS 27 Golden Gate (novo)

O visual mais recente, inspirado nas capturas de tela do macOS 27 da Apple: Liquid Glass fosco nas janelas, menus e no Dock, barras de ferramentas unificadas, ícones do macOS 27 e o papel de parede Golden Gate.

[![Área de trabalho do WacOS no tema macOS 27 Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-desktop.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-desktop.png)

| | |
|---|---|
| [![Quick Look, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-quick-look.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-quick-look.png) **Quick Look** reproduz vídeos e músicas, com cabeçalho fosco e animação de abertura e fechamento | [![Photos, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-photos.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-photos.png) **Fotos** com pesquisa |
| [![Finder, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-finder.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-finder.png) **Finder** | [![System Settings, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-system-settings.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-system-settings.png) **Ajustes do Sistema** > Aparência, para todos os temas |
| [![Notes, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-notes.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-notes.png) **Notas** | [![Calendar, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-calendar.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-calendar.png) **Calendário** |
| [![Reminders, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-reminders.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-reminders.png) **Lembretes** | [![Music, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-music.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-music.png) **Música** com pesquisa |
| [![Clock, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-clock.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-clock.png) **Relógio** com horários do nascer e do pôr do sol | [![Weather, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-weather.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-weather.png) **Clima** |
| [![Activity Monitor, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-activity-monitor.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-activity-monitor.png) **Monitor de Atividade** | [![Preview, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-preview.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-preview.png) **Pré-Visualização** |
| [![Calculator, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-calculator.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-calculator.png) **Calculadora** | [![Terminal, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-terminal.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-terminal.png) **Terminal** |
| [![TextEdit, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-textedit.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-textedit.png) **TextEdit** | |

Também são novidades deste tema: QuickTime Player com uma barra de título fosca sobre o vídeo, opção para ocultar os ícones da área de trabalho, **Editar Widgets…** no menu da área de trabalho, possibilidade de clicar na faixa vazia ao lado do Dock para mostrar a área de trabalho, tratamento de Win+D pelo shell, notificações agrupadas que abrem ao serem clicadas e efeito de vidro mais suave sobre papéis de parede animados.

### Liquid Glass em movimento

Vidro real sobre o que estiver atrás dele, em tempo real: refração, aberração cromática e o efeito fosco de cada tema.

[![Uma janela passando atrás do Dock](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/liquid-glass-dock.gif)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/liquid-glass-dock.gif)

| | |
|---|---|
| [![Seletor de aplicativos sobre conteúdo em movimento](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/liquid-glass-alt-tab.gif)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/liquid-glass-alt-tab.gif) **Seletor de aplicativos** (Alt+Tab) | [![Central de Controle sobre conteúdo em movimento](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/liquid-glass-control-center.gif)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/liquid-glass-control-center.gif) **Central de Controle** |

### 2. macOS Tahoe (Liquid Glass)

O visual do macOS 26: Liquid Glass transparente com refração real e aberração cromática.

[![Área de trabalho do WacOS no tema Tahoe](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/desktop.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/desktop.png)

| | |
|---|---|
| [![Central de Controle em Liquid Glass](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/control-center.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/control-center.png) **Central de Controle** em Liquid Glass, com refração real e aberração cromática | [![Central de Notificações](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/notification-center.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/notification-center.png) **Central de Notificações** com widgets |
| [![Spotlight](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/spotlight.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/spotlight.png) **Spotlight** | [![Modo Aplicativos do Spotlight](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/spotlight-apps.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/spotlight-apps.png) **Aplicativos** (modo Apps do Spotlight, com categorias) |
| [![Finder](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/finder.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/finder.png) **Finder** | [![Ajustes do Sistema](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/system-settings.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/system-settings.png) **Ajustes do Sistema** |
| [![Monitor de Atividade](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/activity-monitor.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/activity-monitor.png) **Monitor de Atividade** | [![Forçar Encerramento de Aplicativos](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/force-quit.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/force-quit.png) **Forçar Encerramento de Aplicativos** (Ctrl+Alt+Esc) |
| [![Alerta do macOS](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/alert.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/alert.png) As caixas de mensagem do Windows se transformam em **alertas do macOS** | [![Estilos dos ícones do Dock](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/dock-icon-styles.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/dock-icon-styles.png) **Estilos dos ícones do Dock**: Padrão, Escuro, Transparente e Colorido |

### 3. macOS Sequoia

O mesmo shell com o visual do macOS 15 (Ajustes do Sistema > Aparência > Tema).

[![Área de trabalho do WacOS no tema Sequoia](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-desktop.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/sequoia-desktop.png)

| | |
|---|---|
| [![Central de Controle, Sequoia](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-control-center.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/sequoia-control-center.png) **Central de Controle** | [![Central de Notificações, Sequoia](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-notification-center.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/sequoia-notification-center.png) **Central de Notificações** |
| [![Launchpad](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-launchpad.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/sequoia-launchpad.png) **Launchpad** | [![Spotlight, Sequoia](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-spotlight.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/sequoia-spotlight.png) **Spotlight** |
| [![Finder, Sequoia](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-finder.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/sequoia-finder.png) **Finder** | [![Ajustes do Sistema, Sequoia](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-system-settings.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/sequoia-system-settings.png) **Ajustes do Sistema** com os papéis de parede do Sequoia |

### 4. Mac OS X Leopard (novo)

O visual Aqua de 2007, desenhado do zero (sem reutilizar elementos dos temas modernos): prateleira 3D brilhante do Dock com reflexos, barra de menus translúcida, botões em gel, janelas de metal escovado, Cover Flow no Finder, Preferências do Sistema organizadas como no 10.5, Quick Look como um HUD escuro, Dashboard, Spaces, Time Machine e o cursor do Leopard (seu cursor anterior é restaurado quando você troca de tema).

[![Dock, Leopard](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-dock.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/leopard-dock.png)

| | |
|---|---|
| [![Finder com Cover Flow, Leopard](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-finder.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/leopard-finder.png) **Finder** com Cover Flow | [![Preferências do Sistema, Leopard](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-system-preferences.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/leopard-system-preferences.png) **Preferências do Sistema** |
| [![Quick Look, Leopard](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-quick-look.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/leopard-quick-look.png) HUD do **Quick Look** | [![Sobre Este Mac, Leopard](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-about.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/leopard-about.png) **Sobre Este Mac** com as especificações reais do seu PC |

## Recursos

- **Barra de menus** com os menus reais do aplicativo ativo, menu Apple, ícones de status e bandeja do sistema. Os ícones ocultos da bandeja são exibidos em uma lista que mostra o ícone e o nome de cada aplicativo. Novidade: você pode mover a barra de menus para a **parte inferior, ao lado do Dock** (Ajustes do Sistema > Central de Controle).
- **Dock** com ampliação dos ícones, indicadores de aplicativos em execução, pilhas (Downloads), janelas minimizadas e Lixeira. Posicione-o na **parte inferior, à esquerda ou à direita**, oculte-o permanentemente ou apenas quando uma janela encostar nele (**ocultação inteligente**) e personalize o espaçamento, a distância da borda, o arredondamento dos cantos, a cor e a opacidade do vidro, os rótulos, os indicadores e o divisor.
- **Alterar Ícone…**: clique com o botão direito em um aplicativo no Dock ou no Launchpad para usar seu próprio arquivo PNG/ICO (e restaurar o ícone original).
- Animação de minimização **Genie**, desenhada pelo compositor, com bordas suaves durante todo o percurso até o Dock.
- **Finder** (gerenciador de arquivos), **Spotlight**, **Central de Controle**, **Central de Notificações**, **Mission Control**, **Launchpad / Aplicativos**, **Quick Look**, **Stage Manager** e **Cantos Ativos**.
- **Spotlight** pesquisa aplicativos, arquivos, pastas e conteúdo na Web, realiza cálculos e completa a melhor correspondência enquanto você digita, com os modos Aplicativos, Arquivos, Ações e Área de Transferência. Novidade: também encontra **configurações e ferramentas do Windows** ("gerenciador de dispositivos", "adicionar ou remover programas", serviços, tela, Wi-Fi e cerca de 200 tarefas do Painel de Controle), cada uma com seu próprio ícone.
- **Barras de título do Mac** (botões de fechar, minimizar e maximizar, cantos arredondados e sombras) nas janelas de outros aplicativos, incluindo aplicativos GTK como o GIMP 3. Chrome, Discord, Spotify e outros aplicativos Chromium/Electron mantêm sua própria barra, mas recebem cantos arredondados e uma borda no estilo Mac que combina com a aparência clara ou escura do próprio aplicativo.
- **Botões do Mac no Chrome, Discord e outros aplicativos Electron** (novidade, **experimental**, desativado por padrão): os botões coloridos são colocados na própria barra de título do aplicativo, substituindo os botões do Windows. Ative em Ajustes do Sistema > Mesa e Dock > "Botões do Mac em aplicativos com barra de título própria". Comentários são bem-vindos nas issues.
- **Alertas do macOS** no lugar das caixas de mensagem do Windows e painel Abrir/Salvar do Mac por meio do Finder.
- **Aplicativos integrados**: Ajustes do Sistema, Monitor de Atividade (com pressão de memória), Terminal, Calculadora, Notas, Lembretes, Calendário, TextEdit, Pré-Visualização, Fotos, Música, QuickTime Player, Relógio, Clima, Contatos, Time Machine, Captura de Tela e Forçar Encerramento.
- **Siri com IA** (novo): faça perguntas digitando ou por voz, pelo Spotlight, pela barra de menus ou usando Win+S. Utiliza o serviço de IA que você escolher com sua própria chave, um modelo executado no seu PC ou um aplicativo de IA que você já possui. Consulte [Siri com IA](#siri-com-ia).
- **Gerenciamento de memória como no macOS**: pressão de memória, App Nap e memória recuperável.
- **Temas**: macOS 27 Golden Gate, macOS Tahoe, macOS Sequoia e Mac OS X Leopard.
- **Dynamic Island** (opcional, Ajustes do Sistema > Central de Controle): música, temporizadores, notificações e volume em uma cápsula ou em um **recorte** na parte superior da tela, além de um **histórico da área de transferência** com suas últimas 20 cópias (textos e arquivos), mantido entre reinicializações e criptografado para seu usuário do Windows.
- **Modo de Jogo** como no macOS: quando um jogo fica em primeiro plano, o WacOS desativa os recursos que mais consomem recursos (vidro real, efeitos do mouse, Cantos Ativos e indexação de arquivos) até que o jogo seja encerrado. Inicializadores de jogos (Riot Client, EA app, Ubisoft Connect, Battle.net e outros) não são considerados jogos. Ajustes do Sistema > Energia.
- **Launchpad**: oculte qualquer aplicativo (clique com o botão direito > Ocultar do Launchpad) ou todas as ferramentas de sistema do Windows de uma só vez.
- **Estilos de ícones** (Padrão, Escuro, Transparente e Colorido), cores de destaque e aparência clara e escura.
- **Personalização da área de trabalho** (tamanho dos ícones, espaçamento da grade, tamanho do texto e widgets), **notificações** (duração dos banners e widgets da Central de Notificações) e **barra de menus** (exibi-la em todos os monitores ou somente no principal).
- **Calendário** com feriados do seu país e início da semana na segunda-feira ou no domingo, **Clima** com qualquer cidade como localização e **Relógio** com cidades personalizadas e alarmes.
- **15 idiomas**: inglês (padrão), português, espanhol, francês, alemão, italiano, japonês, chinês simplificado, chinês tradicional (Taiwan), coreano, russo, polonês, turco, vietnamita e árabe (Ajustes do Sistema > Geral > Idioma). As datas também seguem o idioma selecionado.

## Siri com IA

Novidade no WacOS: **Siri** que realmente responde, com tecnologia de IA escolhida por você. A resposta aparece em um painel de vidro na parte superior da tela, palavra por palavra, enquanto o brilho do Apple Intelligence percorre sua borda durante o processamento.

<p align="center"><a href="https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/siri-demo.gif"><img src="https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/siri-demo.gif" alt="Siri respondendo a uma pergunta no WacOS" width="600"></a></p>

- **Pergunte de qualquer lugar:** pressione **Win+S**, clique no ícone da Siri na barra de menus ou digite uma pergunta no Spotlight e selecione **Perguntar à Siri**. Comece a digitar depois de uma resposta para fazer a próxima pergunta.
- **Converse com ela:** clique no microfone e fale. A transcrição utiliza o próprio reconhecimento de fala do Windows, no idioma do WacOS.
- **Sua IA, sua chave:** Google Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, Mistral, DeepSeek ou xAI Grok com sua própria chave de API. A lista de modelos vem do serviço, portanto novos modelos aparecem ao selecionar **Atualizar**.
- **Totalmente local, se preferir:** Ollama ou LM Studio executando um modelo no seu PC, sem que nada saia dele.
- **Sem precisar de chave:** utilize o aplicativo Codex ou Claude Code no qual você já está conectado no seu PC.
- **Pesquise na Web** com o Gemini para perguntas sobre acontecimentos atuais.
- **Ferramentas de Escrita no Notas** utilizam a mesma IA para revisar, reescrever ou resumir seu texto, extrair pontos importantes ou transformá-lo em uma lista ou tabela.

**Privacidade:** o WacOS não possui servidor próprio. Sua pergunta vai diretamente do seu PC para o serviço escolhido (ou permanece no seu PC ao utilizar um modelo local). Sua chave é criptografada pelo Windows (DPAPI), exclusivamente para seu usuário, e nunca é gravada no arquivo de configurações ou no log.

Ative em **Ajustes do Sistema > Apple Intelligence e Siri**: escolha um serviço, cole sua chave e selecione um modelo. Gemini e Groq possuem planos gratuitos suficientes para começar.

## Instalação

1. Baixe o arquivo `WacOS-<date>.zip` na [versão mais recente](https://github.com/the-anonymous-vigilante/WacOS_2.0/releases/latest).
2. Extraia-o em qualquer local e abra **`WacOSSetup.exe`**: um único aplicativo que instala, atualiza, modifica e desinstala o WacOS, no estilo do Instalador do macOS.

O arquivo ZIP da versão inclui estas fontes, sons e cursores (eles não estão no repositório, e o `WacOSSetup.exe` não os baixa). Eles pertencem aos seus respectivos proprietários e não estão cobertos pela licença do WacOS (consulte [Licença](#licença)):

- **SF Pro e SF Mono**, fontes da Apple (pasta `fontes`; aplica-se a [licença da Apple](https://developer.apple.com/fonts/)). A instalação é opcional.
- **Sons de alerta e interface do macOS**, da Apple (pasta `sons`). Eles são copiados junto com o WacOS.
- **Cursor do macOS Tahoe**, de [jimmyxd2 no DeviantArt](https://www.deviantart.com/jimmyxd2/art/1208233550) (pasta `cursor`). Opcional e oferecido somente com a versão completa do WacOS.
- **Cursor do Mac OS X**, de um pacote de RaZcaL inSIDe que atribui à Apple a provável autoria original (pasta `cursor-leopard`). Ele é copiado junto com o WacOS e utilizado pelo tema Leopard.

Se as fontes, os sons de alerta ou o cursor Tahoe estiverem ausentes (por exemplo, em um pacote compilado por você), o antigo `instalar.cmd` poderá oferecer a opção de obtê-los: as fontes da Apple (extraídas com 7-Zip e instaladas pelo `winget`, se necessário), 14 sons de alerta de [extratone/macOSsystemsounds](https://github.com/extratone/macOSsystemsounds) e o cursor em sua página do DeviantArt, que você deverá baixar manualmente.

O WacOS é instalado somente para seu usuário (sem exigir privilégios de administrador) em `%LOCALAPPDATA%\Programs\WacOS`. Tudo o que ele modifica é registrado em `instalacao.log` nesse diretório. Para desinstalar, utilize **Configurações > Aplicativos > Aplicativos instalados > WacOS > Desinstalar** (ou abra `WacOSSetup.exe` novamente). Os antigos scripts `instalar.cmd` / `desinstalar.cmd` continuam no pacote para uso avançado.

- Encerrar o WacOS: `Ctrl+Alt+Shift+F12`. Saída de emergência (restaura o Explorer): `Ctrl+Alt+Shift+F11`.

### Utilize somente os aplicativos ou somente as barras de título

Já possui sua própria configuração? O `WacOSSetup.exe` pergunta o que você deseja instalar:

1. **WacOS completo** (barra de menus, Dock, Finder...).
2. **Somente os aplicativos escolhidos por você** (Finder, Notas, Calculadora, Música, Pré-Visualização...): os atalhos são adicionados a uma pasta **WacOS** no menu Iniciar. Cada aplicativo desenha sua própria barra de título do Mac, com ou sem o shell em execução.
3. **Somente as barras de título do Mac** nos seus outros aplicativos: `WacOSTitleBars.exe`, com opção de inicialização junto com o login. Desative com `WacOSTitleBars.exe --sair` (ele também é encerrado quando o shell completo é iniciado e assume o controle).
4. **Aplicativos + barras de título**.

As opções 2 a 4 mantêm a barra de tarefas do Windows, o Explorer e suas pastas como estão, sem adicionar a tarefa de inicialização do shell. Os temas e o idioma são lidos dos Ajustes do Sistema (instale-o como um dos aplicativos para poder alterá-los).

Os aplicativos que nunca devem receber a barra de título do Mac devem ser adicionados, um por linha, em `%APPDATA%\Shell\janelas-excluidas.txt`.

Os aplicativos integrados mantêm os cantos das janelas desenhados pelo Windows, portanto modificações que alteram o raio dos cantos (como os cantos arredondados do Windhawk) não devem mais deixar uma moldura quadrada ao redor deles.

## Atualizações

Novas versões são publicadas como lançamentos numerados (`build-N`). Em **Ajustes do Sistema > Geral > Atualização de Software**, o WacOS verifica o GitHub automaticamente, mostra a versão instalada, a versão mais recente e os commits que ainda não estão presentes na sua instalação. A opção **Atualizar Agora** abre o `WacOSSetup.exe`, que baixa o novo pacote, verifica seu SHA-256 com o valor publicado pelo GitHub e o instala (somente programas, ícones e sons são substituídos; suas configurações são mantidas).

O GitHub Actions verifica se cada commit enviado para `main` é compilado corretamente.

## É seguro?

Uma pergunta justa para qualquer programa que substitui sua barra de tarefas. Você não precisa simplesmente confiar no autor:

- **Código disponível.** Todos os arquivos estão neste repositório: leia-os e compile o projeto você mesmo (consulte [Compilação](#compilação)).
- **Rede.** Sem telemetria e sem contas. Estes são os endereços acessados pelo próprio código do WacOS:
  - `api.open-meteo.com`: previsão do tempo. Recebe as coordenadas das cidades escolhidas por você (até que uma seja selecionada, utiliza uma cidade estimada a partir do fuso horário do Windows). O shell consulta no início e a cada 15 minutos, mesmo com o widget oculto (exceto no modo "Somente Dock e barra de menus"); o aplicativo Clima faz o mesmo enquanto estiver aberto.
  - `geocoding-api.open-meteo.com`: pesquisa de cidades no Clima e no Relógio. Recebe o nome pesquisado e seu idioma.
  - `date.nager.at`: feriados nacionais no Calendário (ativado por padrão; desmarque esse calendário para interromper as consultas). Recebe o ano e o código do país definidos pela região do Windows.
  - `suggestqueries.google.com`: sugestões do Spotlight. Recebe o que você digita no Spotlight e seu idioma, conforme você digita. Ativado por padrão; `spotlight_google=0` em `%APPDATA%\Shell\ajustes.txt` desativa esse recurso.
  - `api.github.com`, com `github.com` como alternativa: atualizações. O shell verifica 90 segundos após sua inicialização e a cada 6 horas (desativar a notificação de atualização não interrompe a verificação). A página Atualização de Software e o `WacOSSetup.exe` também realizam verificações durante a atualização. A verificação também envia o ID do commit instalado para listar as alterações.
  - `github.com` e `release-assets.githubusercontent.com`: download do pacote quando você escolhe atualizar.
  - Somente no antigo `instalar.cmd`, para arquivos ausentes do pacote e apenas se você autorizar: `devimages-cdn.apple.com` (fontes), `raw.githubusercontent.com` (sons) e `winget`, que utiliza seus próprios endereços (7-Zip, para extrair as fontes).

  Links, pesquisas na Web e a página do cursor no DeviantArt são abertos no seu navegador. Execute o WacOS com um firewall, como simplewall ou GlassWire, e monitore as conexões por conta própria (a verificação de atualização aparece como `powershell.exe`).
- **O que ele instala.** Uma tarefa agendada para iniciar junto com o login, com permissões normais de usuário. Nenhum serviço, driver ou privilégio de administrador. A desinstalação (Aplicativos instalados > WacOS) remove tudo.
- **Os jogos são preservados.** A DLL da barra de título nunca é carregada em jogos, inicializadores ou programas com sistemas antitrapaça: ela verifica a pasta do programa, os arquivos do mecanismo e do sistema antitrapaça próximos a ele, as classes das janelas do mecanismo e a tela cheia exclusiva. Mesmo que seja carregada, ela se recusa a iniciar dentro de um jogo. Adicione suas próprias exceções em `%APPDATA%\Shell\janelas-excluidas.txt`.
- **Antivírus.** Um shell precisa realizar operações que podem parecer suspeitas para sistemas heurísticos: iniciar junto com o login, utilizar hooks de teclado e mouse para atalhos como a tecla Win e os Cantos Ativos e carregar sua DLL de barra de título em outros aplicativos. O pacote `build-12` apresenta [1/66 no VirusTotal](https://www.virustotal.com/gui/file/310ab4f16824500a8d77225fef66a62e499c32d6d5484a8752b119b7f24e67f3), uma única detecção heurística baseada em IA. Os scripts de instalação são PowerShell puro e podem ser lidos: sem C# embutido, sem janelas ocultas, e o atualizador verifica o SHA-256 do pacote com o valor publicado pelo GitHub. Se o Microsoft Defender sinalizar o programa no seu PC, trata-se de um falso positivo que já foi reportado à Microsoft; por favor, [abra uma issue](https://github.com/the-anonymous-vigilante/WacOS_2.0/issues) informando o nome da ameaça.

## Testes e estabilidade

O WacOS é testado no PC do autor após cada alteração, e o [registro de alterações](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/registro-mudancas.txt) ([Bitbucket](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/registro-mudancas.txt)) (em português) documenta o que foi modificado, como foi verificado e o que ainda não foi testado. Alguns dos testes:

- **Teste de estresse** (15 a 30 minutos): programas de teste abrem, minimizam e fecham janelas continuamente enquanto o Mission Control e o Launchpad são abertos e fechados. A memória, os handles e os objetos GDI/USER do shell são monitorados. Eles aumentam e diminuem com o Mission Control, em vez de crescer continuamente; os aplicativos de teste com a DLL da barra de título mantêm o consumo estável após mais de 60 ciclos.
- **Watchdog:** o shell reinicia automaticamente se realmente travar. Um falso alarme durante animações intensas (que reiniciava um shell ainda funcional) foi identificado no teste de estresse e corrigido: nenhum reinício nos testes seguintes.
- **Animações quadro a quadro:** a animação Genie e outras animações do compositor são gravadas com Desktop Duplication (uma captura de tela comum não consegue registrá-las) e verificadas quadro a quadro. Foi assim que a animação Genie "pixelada" foi rastreada até as fatias em degraus e corrigida com fatias trapezoidais.
- **Barras de título entre atualizações:** as barras de título são carregadas por meio de um pequeno carregador fixo (`WacOSGancho.dll`), portanto atualizar ou reiniciar o WacOS não consome mais os slots limitados de hooks do Windows; testado substituindo a DLL da barra de título três vezes durante uma única sessão de login.
- **Investigação de travamentos:** uma thread de monitoramento grava a pilha de qualquer bloqueio da interface de 1 segundo ou mais em `shell.log`, e o shell e a DLL da barra de título nunca aguardam o disco, o Registro ou outro processo na thread de uma janela. Em um disco ocupado, isso reduziu congelamentos de vários segundos no shell e em aplicativos como Discord e Chrome para apenas alguns milissegundos.
- **Bugs reportados** no Reddit, GitHub e Discord são reproduzidos sempre que possível (vídeos ajudam bastante!).

Limitações conhecidas: aplicativos executados como administrador não conseguem receber a barra de título do Mac a partir de um shell que não esteja elevado, e a primeira instalação da `build-18` ou posterior exige sair da sessão uma vez para que o novo carregador da barra de título assuma o controle.

## Roteiro

- **Dynamic Island**: mais atividades (inspiradas no [Atoll](https://github.com/Ebullioscopic/Atoll); nenhum código foi copiado).
- **Versões assinadas**, para que as heurísticas de antivírus deixem de sinalizar os scripts do instalador.
- Tem alguma ideia? [Abra uma issue](https://github.com/the-anonymous-vigilante/WacOS_2.0/issues).

## Apoie o projeto

O WacOS é gratuito e mantido por **Arafath**. Se você gosta do projeto, apoiar via **SupportKori** ou **RedotPay** ajuda a manter as atualizações:

<p>
  <a href="https://www.supportkori.com/arafathrahman" target="_blank" rel="noopener noreferrer"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-supportkori.svg"><img src="docs/badges/light/btn-supportkori.svg" alt="Apoiar via SupportKori" height="50"></picture></a>
  <a href="#apoie-o-projeto"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-redotpay.svg"><img src="docs/badges/light/btn-redotpay.svg" alt="Apoiar via RedotPay 1965421414" height="50"></picture></a>
</p>

Adicionar uma estrela ao repositório e compartilhar o projeto também ajuda.

## Compilação

Requer Visual Studio 2022 (ou Build Tools 2022) com a carga de trabalho de C++.

```
build.cmd            tudo
build.cmd shell      somente o shell (WacOSShell.exe: barra de menus, Dock, Spotlight...)
build.cmd finder     somente o Finder
build.cmd janelas    barras de título do Mac para outros aplicativos (WacOSWindow.dll e seu carregador fixo WacOSGancho.dll,
                     32 e 64 bits, e WacOSTitleBars.exe)
build.cmd titulos    somente WacOSTitleBars.exe (as barras de título sem o shell)
tools\empacotar.ps1  pacote do instalador (dist\WacOS-<date>.zip)
```

## Estrutura

O código-fonte, ferramentas, instalador, ícones e mídias estão hospedados no [**Codeberg**](https://codeberg.org/smartworldarafath/WacOS), [**Bitbucket**](https://bitbucket.org/smartworldarafath/wacos) e no submódulo [`WacOS_2.0`](./WacOS_2.0) ([`the-anonymous-vigilante/WacOS_2.0`](https://github.com/the-anonymous-vigilante/WacOS_2.0)):

- `src/shell` — [Codeberg](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/src/shell) · [Bitbucket](https://bitbucket.org/smartworldarafath/wacos/src/main/src/shell/): o shell (barra de menus, Dock, Spotlight, Central de Controle, Mission Control, Liquid Glass...).
- `src/finder`, `src/ajustes`, `src/monitor` e os outros aplicativos em `src/*` — [Codeberg](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/src) · [Bitbucket](https://bitbucket.org/smartworldarafath/wacos/src/main/src/).
- `src/janelas` & `src/titulos` — [Codeberg](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/src/janelas) · [Bitbucket](https://bitbucket.org/smartworldarafath/wacos/src/main/src/janelas/): barras de título do Mac injetadas em outros aplicativos.
- `src/menu` & `src/comum` — [Codeberg](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/src/comum) · [Bitbucket](https://bitbucket.org/smartworldarafath/wacos/src/main/src/comum/): menus de contexto e código compartilhado.
- `instalador` & `tools` — [Codeberg](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/instalador) · [Bitbucket](https://bitbucket.org/smartworldarafath/wacos/src/main/instalador/): scripts de instalação, atualização, desinstalação e empacotamento.
- `icones` & `docs/screenshots` — [Codeberg](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/icones) · [Bitbucket](https://bitbucket.org/smartworldarafath/wacos/src/main/icones/): pacotes de ícones (Sequoia, Tahoe) e mídias.

## Desempenho

Medido no PC do autor (i9-14900K, RTX 3070 Ti, 3440×1440 a 174 Hz). Em repouso, o shell utiliza cerca de 1% de um núcleo da CPU e nenhum tempo de GPU; com um jogo em primeiro plano (Modo de Jogo ativado), cerca de 2% de um núcleo e nenhum tempo de GPU. Memória: cerca de 350 a 500 MB para o shell (a maior parte corresponde ao índice de arquivos do Spotlight), além de aproximadamente 100 MB para o Finder oculto, que permite abrir janelas do Finder instantaneamente. As animações são executadas de acordo com o ciclo de atualização do monitor, não por temporizadores, e nada fica sendo consultado enquanto o sistema está ocioso. Minimizar uma janela exige cerca de 55 ms de preparação (captura da janela, níveis de detalhe e aproximadamente 400 fatias animadas) antes do início da animação Genie; o restante é executado pela GPU no compositor do Windows.

Em notebooks com duas GPUs, configure `WacOSShell.exe` como **Alto desempenho** em Configurações do Windows > Sistema > Tela > Gráficos. Se as animações ainda apresentarem travamentos, Ajustes do Sistema > Aparência > Transparência e Efeitos > **Reduzir transparência** desativa o desfoque do Liquid Glass, o efeito mais pesado.

## Contribuindo

Pull requests são bem-vindos, mas a lista de contribuidores é para quem realmente constrói o WacOS: você aparece como
contribuidor a partir de **pelo menos 10 commits aceitos com alterações significativas** (recursos, correções de bugs,
portes). Mudanças pequenas e pontuais (erro de digitação, um texto, um ajuste no README) podem entrar num commit meu,
sem crédito de coautor. Veja o [CONTRIBUTING.md](CONTRIBUTING.md).

## Licença

**Tela de bloqueio do Mac (experimental, `tools\authux`):** feita sobre o [AuthUX](https://github.com/world-windows-federation/AuthUX),
da World Windows Federation e seus contribuidores (wiktorwiktor12, Amrsatrio, rounk-ctrl, AM_Erizur, aubymori,
CatmanFan, LuisYeah1234-hub, Isabella Lulamoon, __haeppy), que por sua vez se baseia na decompilação do
[ConsoleLogon](https://github.com/world-windows-federation/ConsoleLogon). É um programa à parte, sob **GPL-3.0**, fora
da licença do WacOS; o código-fonte dele (com as mudanças no estilo do Mac) vai anexado a cada versão que o inclui.
Obrigado a todos que tornaram isso possível.

**O WacOS disponibiliza seu código-fonte, mas não é um projeto de código aberto.** Copyright (c) 2026 Arafath, todos os direitos reservados.

Consulte [LICENSE](LICENSE) para conhecer os termos completos.

- ✅ Você pode ler o código, compilá-lo e executar o WacOS nos seus próprios PCs para uso pessoal, além de enviar pull requests.
- ❌ Você não pode copiar o código (ou partes dele) para outro projeto, redistribuir o WacOS (reuploads, espelhos, repacotamentos ou versões modificadas) nem utilizá-lo comercialmente sem autorização por escrito.

Deseja utilizar algo do WacOS em seu próprio projeto ou fazer uma adaptação? Abra uma issue e peça autorização primeiro.

Os ícones, fontes, sons e papéis de parede da Apple, assim como os pacotes de ícones e cursores de terceiros incluídos no pacote de lançamento, não estão cobertos pela licença: eles pertencem aos seus respectivos proprietários e são incluídos somente para uso pessoal. Um mod do Windhawk em [`docs/windhawk/bloqueio-sequoia/`](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/windhawk/bloqueio-sequoia) ([Bitbucket](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/windhawk/bloqueio-sequoia/)) é derivado de código GPL-3.0 e mantém essa licença.

## Observação

Apple, macOS, Finder e nomes e ícones relacionados pertencem à Apple Inc. Este é um projeto pessoal e não comercial, sem afiliação com a Apple. Os ícones, fontes e sons incluídos são destinados somente ao uso pessoal.
