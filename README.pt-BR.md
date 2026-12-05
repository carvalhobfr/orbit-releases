<div align="center">

# Orbit

**Um app. Muitas ferramentas. Você decide o foco.**

Uma central de comando para o seu Mac, PC Windows ou Linux, pensada para você não precisar abrir seis apps para dar conta de um dia. Escolha um workspace e o Orbit vira aquilo que você está fazendo agora: seus apps e pastas, suas tarefas, seu timer, a saúde do seu computador.

[![macOS](https://img.shields.io/github/v/release/carvalhobfr/orbit-releases?label=macOS&logo=apple)](https://github.com/carvalhobfr/orbit-releases/releases/latest) [![Windows · Linux · Steam Deck](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20Steam%20Deck-0.9.4%20beta-orange)](https://github.com/carvalhobfr/orbit-releases/releases/tag/desktop-v0.9.4) [![Downloads](https://img.shields.io/github/downloads/carvalhobfr/orbit-releases/total)](https://github.com/carvalhobfr/orbit-releases/releases)

**Baixar:** [**macOS**](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-0.9.4-macos.zip) · [**Windows**](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-windows-x64-setup.exe) · [**Linux .deb**](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.deb) · [**Linux .rpm**](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.rpm) · [**Linux / Steam Deck AppImage**](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.AppImage)

[Todos os downloads e notas](#downloads) · [Site](https://matheuscarvalho.me/orbit)

[English](README.md) · **Português (BR)**

</div>

## Downloads

| Edição | Situação | Download |
| --- | --- | --- |
| Orbit 0.9.4 para macOS | **Beta** — macOS 14 ou posterior (estável: [0.9.0](https://github.com/carvalhobfr/orbit-releases/releases/latest)) | [Baixar (.zip)](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-0.9.4-macos.zip) |
| Orbit Desktop 0.9.4 para Windows | **Beta** — Windows 10/11 x64 | [Instalador (.exe)](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-windows-x64-setup.exe) · [MSI](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-windows-x64.msi) |
| Orbit Desktop 0.9.4 para Linux | **Beta** — x86_64 | [DEB](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.deb) · [RPM](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.rpm) · [AppImage](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.AppImage) · [Flatpak 0.9.3](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.3/Orbit-Desktop-0.9.3-linux-x86_64.flatpak) |
| Orbit para Steam Deck 0.9.4 | **Beta** — AppImage ou Flatpak (Modo Desktop e Game Mode) e plugin Decky Loader | [AppImage](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.AppImage) · [Flatpak 0.9.3](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.3/Orbit-Desktop-0.9.3-linux-x86_64.flatpak) · [Plugin Decky](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-decky-x86_64.zip) |

Todos os sistemas estão na 0.9.4 e são **betas**: passaram nas checagens automáticas de build e instalação, mas ainda não foram testadas num PC Windows, numa sessão GNOME/KDE real ou num Steam Deck. O que há de novo e o que foi verificado está nas [notas da beta 0.9.4](https://github.com/carvalhobfr/orbit-releases/releases/tag/desktop-v0.9.4). Confira os downloads com [SHA256SUMS](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/SHA256SUMS). Nada tem assinatura digital, então o SmartScreen do Windows avisa na primeira execução (Mais informações → Executar assim mesmo).

## Orbit Desktop 0.9.1 Prévia

| Recurso | Situação na prévia | Escopo ou limitação |
| --- | --- | --- |
| Paleta como lançador | Disponível | Apps, jogos Steam, trocar janela, ferramentas rápidas, energia com confirmação, KDE Connect, Peek e régua |
| Paleta, calculadora, moedas, tarefas, notas e snippets | Disponível | Snippets colam no app da frente com Enter |
| Timers, pomodoro, relógios e Manter Acordado | Disponível | Contagem flutuante compartilhada e sons; Manter Acordado pode terminar dormindo |
| Quadro de favoritos e workspaces | Disponível | Widgets; arraste apps, pastas e links; cartões de pasta mostram o conteúdo |
| Arquivos: renomear em lote, conversor, ferramentas de imagem/PDF/vídeo/áudio | Disponível | Renomear tem Desfazer; mídia usa o FFmpeg do seu sistema |
| Ask: conversas de IA, voz e leitura em voz alta | Disponível | Suas próprias chaves; leitura da tela usa seu próprio Tesseract |
| Mapa de armazenamento e limpeza | Disponível | Catálogo de caches; o que sai vai para a Lixeira depois de confirmar |
| Histórico do clipboard | Parcial | Opcional; no Wayland precisa do data control do compositor (o KDE tem) |
| Posicionar janelas | Parcial | Pela paleta no X11 e no Windows |
| Steam Deck | Prévia | Modo Gaming em tela cheia pelo gamepad e painel de Acesso Rápido pelo Decky |
| Integração com dispositivos, widgets e sincronização com o Mac | Indisponível | Recursos nativos do Mac; as edições têm dados locais separados |

Dados ficam locais: `%APPDATA%\orbit-desktop\` no Windows, `~/.local/share/orbit-desktop/` no Linux (`~/.var/app/dev.orbit.desktop/` no Flatpak). Sem telemetria, conta ou sincronização automática. As capturas e descrições de recursos abaixo mostram a **edição nativa do Mac**.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/dashboard-dark.png">
  <img src="images/dashboard-light.png" alt="Janela principal do Orbit: favoritos do workspace atual">
</picture>

## Seu foco, a um clique

O Orbit não é um utilitário de uma função só. É um hub com muitos cômodos, e **você escolhe qual fica aberto**.

- **Workspaces montam o cenário.** "Trabalho", "Estúdio", "Projeto paralelo": cada um é um conjunto de apps, pastas e links. Troque de workspace e tudo de que você precisa fica a um clique. Trocar nunca abre nada sozinho.
- **O painel da barra de menu é seu para arrumar.** Arraste os blocos na ordem que quiser, remova os que não usa e adicione de volta depois. Ele pode ter o seletor de workspace, favoritos, um conversor de moedas, leituras do Mac Health, um timer em andamento e o estado da área de transferência.
- **Uma paleta de comandos para tudo.** Aperte **⌃⌥Espaço** e digite: vá para um workspace, converta `100 eur in brl`, ache uma nota, crie uma tarefa, pergunte ao assistente.

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/menubar-dark.png">
  <img src="images/menubar-light.png" alt="O painel da barra de menu com os blocos escolhidos">
</picture>
<br><sub><b>O painel da barra de menu</b>, do seu jeito</sub>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/palette-convert-dark.png">
  <img src="images/palette-convert-light.png" alt="A paleta de comandos convertendo uma moeda enquanto você digita">
</picture>
<br><sub><b>A paleta de comandos</b>: converter, buscar, pular</sub>
</td>
</tr>
</table>

## O que tem dentro

### Para dar conta do dia
- **Tarefas** com prazos escritos do jeito que você fala (português e inglês), **notas rápidas** e **snippets**, com exportação para o Obsidian e o Apple Notas.
- **Relógio**: timers de contagem regressiva (`25m`, `1h30`, `10:00`), um ciclo pomodoro com as durações que você quiser e relógios mundiais por cidade.
- **Moedas** com as taxas de referência diárias do BCE, guardadas para uso offline, e conta decimal exata (sem arredondamento de ponto flutuante).
- **Histórico da área de transferência**, opcional e local.
- **Widgets** de moeda, tarefas, favoritos, visão geral e relógio.

### Pergunte, por texto ou voz
- Um **assistente por regras** que entende comandos simples em português e inglês, digitados ou falados (segure **⌃⌥V**; o reconhecimento roda no aparelho).
- Um **painel de pesquisa com IA** opcional (**⌃⌥A**) que pode usar seu plano do **Claude** ou do **ChatGPT**, ou suas próprias chaves de API. A IA fica desligada até você ligar.
- Um companheiro opcional, o **[Conclave](https://github.com/carvalhobfr/conclave-ai)**, que abre o painel local de revisão dele para uma pasta que você autorizar.

### Cuide do seu Mac
- **Leituras ao vivo**: CPU, memória, armazenamento, bateria, rede, estado térmico.
- **Mapa do disco**: um treemap da sua pasta pessoal para você explorar, com progresso ao vivo durante a varredura e o último mapa guardado para abrir na hora.
- **Limpeza segura**: caches e pastas de build vão para o **Lixo**, nunca são apagados direto, e só depois de você revisar uma prévia e confirmar.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/health-map-dark.png">
  <img src="images/health-map-light.png" alt="O mapa do disco: um treemap da pasta pessoal com as maiores pastas em destaque">
</picture>

### Novo na 0.9

- **Dispositivos.** iPhone e iPad por cabo ou sincronização Wi-Fi: saúde da bateria (carga, ciclos, capacidade máxima), armazenamento, apps por tamanho com os dados de cada um, os backups do Finder neste Mac, histórico de bateria e armazenamento por hora, widget de bateria, bloco na barra de menu e avisos opcionais de carga baixa e completa. Só leitura por padrão: nada é instalado, copiado ou pareado.
- **Acessórios** (opcional): carga de AirPods, Magic Keyboard, Mouse e Trackpad, e controles de jogo.
- **Saúde do Mac, além:** checkup com explicações simples, varredura inteligente que diz onde olhar primeiro, tamanho e último uso dos apps, desinstalar e checar atualizações, itens de inicialização, duplicados e arquivos grandes antigos, e busca, filtros e discos externos no mapa.
- **Arquivos:** conversor com ações, ferramentas de PDF, vídeo e áudio, e renomear em lote com prévia e Desfazer.
- **Dia a dia:** escolher cor ou copiar texto da tela, mês e próxima reunião no painel, Manter Acordado, presets de pomodoro, um som por timer, e novos widgets e controles da Central de Controle.

## Princípios

- **Local primeiro.** Seus dados ficam no seu Mac. **Sem telemetria, sem contas, sem analytics.**
- **Primeiro ler, depois mudar.** As varreduras só medem. Tudo que remove algo é explícito, tem prévia e, quando possível, pode ser recuperado do Lixo.
- **Segredos ficam no Keychain**, nunca no banco de dados do app.
- **Nativo.** SwiftUI e AppKit, um design monocromático que respeita Reduzir Movimento e Aumentar Contraste, em inglês e português do Brasil.

## Instalação

1. Abra a [última versão](../../releases/latest) e baixe o `Orbit-<versão>.zip`.
2. Descompacte e mova o `Orbit.app` para a pasta **Aplicativos**.
3. Estes builds **não são notarizados pela Apple**, então na primeira vez que você abrir o Orbit o macOS vai recusar. Vá em **Ajustes do Sistema → Privacidade e Segurança** e escolha **Abrir Mesmo Assim**.

Requer **macOS 14 ou mais recente**.

## Bom saber

- **Atualizar:** o Orbit avisa quando sai uma versão mais nova (Ajustes → Atualizações) e abre a página da release. Baixe e substitua o app em Aplicativos. O Orbit nunca baixa nem instala nada sozinho.
- **As permissões são pedidas quando um recurso precisa delas**: notificações, microfone e Acesso Total ao Disco (só para mapear a pasta pessoal inteira sem avisos). O macOS pode pedir de novo depois de uma atualização.
- **Os widgets** mostram "Abra o Orbit para sincronizar" nestes builds, porque compartilhar dados com um widget exige um time de desenvolvedor da Apple na assinatura.

## Sobre este repositório

Este repositório guarda só os builds para download e esta página; o código-fonte é privado. A checagem de atualizações do Orbit lê a última release daqui. Cada release diz o que mudou e como instalar. As capturas de tela usam dados de exemplo.
