# RedCore

Utilitário para placas **AMD Radeon** no Windows com controle de fans anti-reset, overlay in-game sem injeção, controle RGB híbrido e app Android para usar o celular como segunda tela de sensores e controle remoto na rede local.

## Download e Instalação

Baixe os instaladores na página de [Releases](https://github.com/shad0w77-code/RedCore/releases):

- **Windows (`RedCore-Setup-vX.Y.Z.exe`):** instalador completo com configuração opcional do serviço em segundo plano (`RedCoreGuard`) e liberação de firewall para o app no celular.
- **Android (`RedCore-Mobile.apk`):** aplicativo para Android 8.0 ou superior.

<p align="center">
  <img src="docs/screenshots/pc_installer.png" alt="Instalador do RedCore no Windows" width="620" />
</p>

## Como cada função funciona no PC

### 1. Controle de Fans & Curvas ADLX
Gerencia a rotação das ventoinhas diretamente pelo driver **AMD ADLX**, sem depender do painel Adrenalin aberto.

- **Curva Nativa:** grava os 5 pontos de temperatura/rotação direto no driver da placa (incluindo suporte a **Zero RPM** em repouso, respeitando o piso mínimo da VBIOS).
- **Curva Software:** permite escolher o sensor de referência (**Edge** ou **Hotspot**), histerese em °C e tempo de rampa para evitar oscilações bruscas de RPM.
- **Velocidade Fixa e Perfis Salvos:** salve múltiplos perfis (*Silencioso*, *Jogos*, *Turbo 100%* ou personalizados) e alterne com um clique.
- **Histórico Térmico:** gráfico dos últimos 60 segundos mostrando Edge, Hotspot e porcentagem de fan em tempo real.

![Controle de Fans](docs/screenshots/pc_fans.png)

---

### 2. Overlay In-Game (Estilo RTSS, sem injeção)
Exibe FPS, frametime e métricas do sistema sem injetar DLL nos executáveis dos jogos (compatível com jogos protegidos por anti-cheat e com **OptiScaler / FSR / AFMF2**).

- **Prender na janela do jogo (Estilo RTSS):** detecta a área interna do jogo em modo **Janela**, **Borderless** ou **Tela Cheia**, acompanha movimentação da janela automaticamente e fica oculto atrás de outros programas ou quando o jogo é minimizado.
- **9 layouts e presets prontos:** *Cyber Grid*, *Torre Radeon* (com opcionais de FAN, Temp. VRAM, unidade em GB e mini gráfico de frametime), *Barra Horizontal*, *MangoHud*, *Cards Gamer*, *AMD Adrenalin*, *PresentMon*, *Minimalista* e *Só FPS*, salvando a posição independente de cada layout e com alerta visual térmico configurável.
- **Modo Click-Through:** cliques do mouse atravessam o overlay normalmente durante a partida (desative apenas se quiser arrastar livremente na tela).
- **Captura para OBS Studio:** Fonte de Navegador transparente (`http://127.0.0.1:47821/obs`, sem consumo de CPU em idle) e opção de Captura de Janela, sem precisar injetar DLL no jogo.
- **Limite de FPS (Motor RTSS Invisível) & Coexistência com [Solaris](https://github.com/shad0w77-code/solaris):** trava de FPS (`60 / 90 / 120 / 160` ou customizado, `Front edge sync / Async / Back edge sync` e perfis por jogo aplicados sempre no `Profiles\Global` com OSD do RTSS 100% desligado), pausando automaticamente durante sessões de streaming no **[Solaris](https://github.com/shad0w77-code/solaris)**.

![Overlay In-Game](docs/screenshots/pc_overlay.png)

---

### 3. Atalhos Globais (Teclado e Controle)
Controle tudo sem dar Alt+Tab usando teclado ou controle Xbox/XInput.

- **Atalhos de teclado:** clique para gravar combinações personalizadas para ligar/desligar o Overlay, iniciar/pausar o benchmark (**0.1% / 1% / AVG**), zerar estatísticas, ciclar layouts, trocar perfil de fan ou acionar **Emergência 100%**. Caso outro aplicativo (como o AMD Adrenalin) já esteja usando a tecla, o RedCore alterna automaticamente para leitura direta sem travar.
- **Combos no Controle:** suporte a combinações como `Select + D-Pad` ou `LB + RB + Select` com tempo de segurar configurável e aviso discreto na tela.
- **Exportação CSV:** salva amostras de FPS e frametime em arquivo CSV ao pausar ou clicar em *Exportar CSV*.

![Atalhos de Teclado e Controle](docs/screenshots/pc_shortcuts.png)

---

### 4. Guardião, Serviço Windows, Conexão Mobile & Auto-Updater
Mantém suas configurações ativas mesmo após TDR do driver, saída de suspensão ou troca de sessão.

- **Serviço `RedCoreGuard`:** roda em segundo plano no Windows protegendo contra resets de fábrica da GPU, lendo temperatura da CPU via **PawnIO** e saúde SMART dos discos sem pedir UAC toda hora, além de subir o motor OpenRGB automaticamente quando ativado.
- **Automação por Jogo & Proteção Térmica:** troca o perfil de fan sozinho quando você abre/fecha um jogo (com opção de vincular um perfil específico para um executável) e força fans em **100%** caso a temperatura atinja o limite de segurança.
- **Controle Mobile (LAN):** mostra o IP local e um PIN de 6 dígitos para parear o app Android com segurança (com atalho para liberar as portas no Firewall).
- **Backup & Atualizações Automáticas:** exporta/importa todas as configurações em JSON e verifica automaticamente novas versões publicadas aqui no GitHub para baixar e instalar sem perder suas preferências.

![Guardião e Serviço](docs/screenshots/pc_guard.png)

---

### 5. LEDs / RGB Híbrido
Centraliza a iluminação de placas-mãe Gigabyte (USB HID `IT5702`) e memórias RAM (via OpenRGB SDK + driver PawnIO).

- **14 efeitos:** Cor Fixa, Sincronizar Tema do app, Modo Térmico (cor muda pela temperatura), Barra Térmica na RAM, Onda Arco-Íris, Ciclo RGB, Degradê 2 Cores, Cometa/Scanner, Respiração, Batimento Duplo, Estrelado, Reativo ao Áudio, Ambilight (cores da tela) e Modo Noite (*Apagar Tudo*).
- **Controle individual:** permite atribuir efeitos diferentes ou desativar dispositivos específicos, além de piscar em vermelho caso a proteção térmica de emergência seja disparada.

![Controle RGB Híbrido](docs/screenshots/pc_rgb.png)

---

## RedCore Mobile (Android)

O aplicativo conecta pela mesma rede Wi-Fi local (auto-descoberta UDP na porta `47822` + API TCP `47821` protegida por PIN).

- **Múltiplos PCs e Apelidos:** salve vários PCs vinculados sem precisar digitar o PIN toda vez que trocar de máquina, veja quais estão **Online**, renomeie como preferir (*ex: PC Quarto*, *PC Sala*) ou despareie individualmente.
- **Painel Completo & Controle Remoto:** acompanhe FPS/frametime, uso/temperaturas/clocks da GPU, CPU, RAM, discos e rede; acione **Emergência**, mude perfis de fan ou rotação manual, controle os LEDs e ligue/configure o Overlay do PC pelo celular.
- **Tela Acesa:** opção na barra superior para manter o visor do celular ligado enquanto monitora.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/mobile_pcs.png" width="210" alt="PCs Vinculados" /><br /><sub><b>Meus PCs Pareados</b></sub></td>
    <td align="center"><img src="docs/screenshots/mobile_panel.png" width="210" alt="Painel Principal" /><br /><sub><b>Painel de Sensores</b></sub></td>
    <td align="center"><img src="docs/screenshots/mobile_fans.png" width="210" alt="Controle de Fans" /><br /><sub><b>Perfis e Fan Manual</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/mobile_leds.png" width="210" alt="Controle de LEDs" /><br /><sub><b>LEDs e Efeitos RGB</b></sub></td>
    <td align="center"><img src="docs/screenshots/mobile_overlay.png" width="210" alt="Ajustes do Overlay" /><br /><sub><b>Overlay PC e Conexão</b></sub></td>
    <td align="center"></td>
  </tr>
</table>

### Modo 2ª Tela Paisagem (SensorPanel)
Ao virar o celular na horizontal (ou tocar em **2ª Tela Paisagem**), o app entra em tela cheia ocultando a barra do sistema e transforma o aparelho em um SensorPanel dedicado na mesa — com uso por núcleo da CPU, gráfico de rede, saúde/espaço dos discos, temperaturas da GPU e botões rápidos (*Emergência*, *Religar LED*, *HUD PC*) além de 3 estilos visuais selecionáveis (*Cockpit*, *Cyber FPS* e *Monitor Térmico*).

![SensorPanel Paisagem no Celular](docs/screenshots/mobile_landscape.png)

---

## Requisitos

- Windows 10 ou Windows 11 (64-bit) com GPU AMD Radeon e driver Adrenalin instalado.
- Driver [PawnIO](https://pawnio.eu/) (opcional, necessário para leitura de temperatura de CPU e controle de LEDs da RAM).
- RivaTuner Statistics Server — RTSS (opcional, necessário apenas para o controle de Limite de FPS invisível).
- Celular Android 8.0+ na mesma rede Wi-Fi local do PC para usar o app móvel.

## Créditos

- Módulos PawnIO incluídos para leitura de sensores sob licença LGPL-2.1 ([PawnIO.Modules](https://github.com/namazso/PawnIO.Modules)).
- Integração opcional com OpenRGB SDK e AMD ADLX.
- Coexistência nativa com o **[Solaris](https://github.com/shad0w77-code/solaris)** (servidor de streaming de jogos de baixa latência).
