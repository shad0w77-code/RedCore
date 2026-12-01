# RedCore

Utilitário para placas **AMD Radeon** no Windows com controle de fans anti-reset, overlay in-game sem injeção, sincronização de LEDs e app Android para usar o celular como painel de sensores e controle remoto na rede local.

## Download e Instalação

Baixe os arquivos na página de [Releases](https://github.com/shad0w77-code/RedCore/releases):

- **Windows (`RedCore-Setup-vX.Y.Z.exe`):** instalador completo com configuração opcional do serviço em segundo plano (`RedCoreGuard`) e liberação de firewall para o app no celular.
- **Android (`RedCore-Mobile.apk`):** aplicativo para Android 8.0 ou superior.

O próprio aplicativo no Windows verifica e instala novas versões publicadas por aqui automaticamente.

## O que ele faz

- **Curvas de Fan & Guardião ADLX:** controle nativo, curva de software (Edge ou Hotspot), rotação fixa e Zero RPM, com reaplicação automática sempre que o driver Adrenalin resetar as configurações após TDR, Alt+Tab ou saída da suspensão. Também alterna perfis automaticamente ao abrir ou fechar jogos.
- **Overlay In-Game (sem injeção):** acompanha a janela do jogo em modo Janela, Borderless ou Tela Cheia, sem injetar DLL nos processos (seguro para anti-cheat). Traz 8 layouts personalizáveis, gravação de AVG / 1% Low / 0.1% Low e suporte a captura via ETW, RTSS ou PresentMon.
- **Telemetria de CPU, Discos e Rede:** leitura de temperatura do processador (Ryzen/Intel via PawnIO), uso por núcleo, atividade e saúde SMART dos discos, tráfego de rede e uptime sem depender de outros monitores abertos.
- **Controle RGB Híbrido:** suporte nativo USB HID para placas-mãe Gigabyte Fusion 2.0 e integração com OpenRGB para memórias RAM, com modos térmicos, reativo a áudio e ambilight de tela.
- **RedCore Mobile (Android):** descoberta automática na rede Wi-Fi local com pareamento por PIN, suporte a múltiplos PCs com nomes personalizados, controle de fans/LEDs/overlay e modo SensorPanel em tela cheia na horizontal.

## Requisitos

- Windows 10 ou Windows 11 (64-bit) com GPU AMD Radeon e driver Adrenalin instalado.
- Driver [PawnIO](https://pawnio.eu/) (opcional, necessário para leitura de temperatura de CPU e controle de LEDs da RAM).
- Celular Android 8.0+ conectado à mesma rede Wi-Fi local do PC para usar o app móvel.

## Créditos

- Módulos PawnIO incluídos para leitura de sensores sob licença LGPL-2.1 ([PawnIO.Modules](https://github.com/namazso/PawnIO.Modules)).
- Integração opcional com OpenRGB SDK e AMD ADLX.
