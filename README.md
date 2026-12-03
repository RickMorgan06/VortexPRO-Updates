<div align="center">

<img src="./assets/logo.png" alt="VÓRTEX PRO OPTIMIZER Logo" width="170" />

# VÓRTEX PRO

**Gaming & System Performance Engine para Windows 10 / 11 (x64)**  
Por **RickMorgan**

[![Baixar Instalador](https://img.shields.io/badge/Download-VortexPROSetup.exe-E50914?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/RickMorgan06/VortexPRO-Updates/releases/latest/download/VortexPROSetup.exe)
[![Última Versão](https://img.shields.io/github/v/release/RickMorgan06/VortexPRO-Updates?style=for-the-badge&label=Vers%C3%A3o&color=111827)](https://github.com/RickMorgan06/VortexPRO-Updates/releases/latest)
[![Plataforma](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D6?style=for-the-badge&logo=windows11&logoColor=white)](https://github.com/RickMorgan06/VortexPRO-Updates/releases/latest)
[![Estrelas](https://img.shields.io/github/stars/RickMorgan06/VortexPRO-Updates?style=for-the-badge&label=Estrelas&color=F59E0B)](https://github.com/RickMorgan06/VortexPRO-Updates/stargazers)

<sub>Curtiu o projeto? Clique em **⭐ Star** no topo da página para acompanhar todas as novidades!</sub>

[Baixar VortexPROSetup.exe](https://github.com/RickMorgan06/VortexPRO-Updates/releases/latest/download/VortexPROSetup.exe) • [Todas as Releases](https://github.com/RickMorgan06/VortexPRO-Updates/releases) • [Guia de Instalação](#-instalação-e-atualização-automática)

</div>

---

## ⚡ Visão Geral

O **VÓRTEX PRO** é uma plataforma completa em **C# / WPF nativo** para otimização extrema do Windows, gerenciamento de jogos em modo console, áudio tático competitivo em tempo real com **Equalizer APO ao vivo**, upscaling multi-GPU (**AMD FSR 4** e **NVIDIA DLSS 5**), telemetria avançada e preparação limpa do sistema.

Principais diferenciais:
- **Zero Injeção Invasiva em Jogos Online**: Overlay OSD, Game Booster, Mira Central, Replay MP4 e Audio Intelligence funcionam externamente ou via captura passiva WASAPI.
- **Persistência Total em Segundo Plano**: todas as configurações ativas (Audio Intelligence, Equalizer APO ao vivo, Modo Passos, Radar, Overlay, Mira, Replay Buffer, Game Booster e atalhos `Home` / `F6`) continuam rodando em tempo real quando o aplicativo é minimizado para a bandeja, parando somente ao encerrar por completo.
- **Interface Personalizável**: múltiplos temas e skins visuais, **Busca Global (`Ctrl + K`)** e **Central de Notificações (Sino)** silenciosa no topo da janela.

---

## 🚀 Tudo o que o VÓRTEX PRO faz

### 1. Catálogo de Otimizações, Tweaks & Planos de Energia
- **+320 Tweaks Criptografados (`tweaks.vpx`)**: ajustes testados e organizados por categoria — **Windows & Sistema**, **CPU & Agendador**, **GPU & Gráficos** (HAGS, prioridades de renderização), **Memória RAM** (limpeza automática de Standby RAM / Working Set), **Disco/SSD** (TRIM e serviços pesados), **Input Lag** (mouse/teclado/USB) e **Debloater Windows**.
- **Planos Prontos em 1 Clique**: **PC Fraco**, **PC Leve**, **PC Mediano**, **PC Forte**, **E-sports** e **Trabalho**, além de **33 Planos de Energia** otimizados.
- **MSI Mode PCIe**: ativação de *Message Signaled Interrupts* diretamente para GPU, placas de rede e controladoras USB.

### 2. Diagnóstico de Saúde do PC & Monitoramento em Tempo Real
- **Painel Hardware Ao Vivo**: leitura contínua de CPU, GPU, RAM, temperatura, clocks e alertas automáticos de compatibilidade (ex.: plano de energia incompatível com a CPU ou notebook).
- **Verificações Reais do Sistema**: taxa de atualização real em **Hz** do monitor, status de **VBS/HVCI**, **XMP/EXPO** na memória RAM e saúde **SMART dos SSDs**.
- **Busca Global Unificada (`Ctrl + K`)**: encontre instantaneamente qualquer tweak, utilitário, plano de energia ou jogo instalado.

### 3. Rede Avançada, Benchmark de DNS & Ping BR
- **DNS Benchmark Automático**: mede latência real (Cloudflare, Google, Quad9, OpenDNS e mais) e aplica o DNS mais rápido com um clique.
- **Monitor de Ping BR**: testes em tempo real para servidores brasileiros (**Warzone**, **CS2**, **Valorant**, **LoL**, **Fortnite**).
- **Limpeza Automática na Bandeja**: flush de DNS e alívio de RAM sob pressão configuráveis.

### 4. Big Picture (Launcher em Tela Cheia Sem Borda Estilo Console)
- **Tela Cheia Exclusiva / Sem Borda**: cobre 100% do monitor (inclusive a barra de tarefas, sem bordas DWM) ao abrir pelo topo do aplicativo, com saída rápida pelo botão discreto superior ou tecla `Esc`.
- **Detecção Inteligente Multi-Loja**: varredura automática em **Steam**, **Epic Games**, **Riot Games**, **EA App**, pastas locais e `.exe` adicionados manualmente — filtrando utilitários/anti-cheats falsos e deduplicando títulos.
- **Capas, Banners & Trailers Automáticos**: download em segundo plano de artes e vídeos preview em velocidade 1x (com controle de som no player, pausa automática ao iniciar jogo e troca rápida de capa/vídeo).
- **4 Temas Console**: **PS5 Horizon**, **Steam Big Picture**, **Xbox Series** e **Vórtex Neon**.
- **Controle Nativo (XInput / DualSense)** + menu lateral retrátil (**Ações do Jogo**) com ícones vetoriais, atalho direto para **Upscale**, ocultar/remover jogo e acesso aos **Otimizadores Rápidos**.

### 5. Vórtex Upscale (AMD FSR 4 + NVIDIA DLSS 5)
Módulo dedicado para jogos **Offline / Single-Player** com suporte às APIs **DX11**, **DX12**, **Vulkan**, **DX9**, **DX8** e **OpenGL**:
- **Seleção por Marca de GPU**:
  - **AMD Radeon → FSR 4**: baseado em **OptiScaler_DLSSNR v0.2.0** (`ffx` / `UpscalerIndex=0` FSR 4.0.2, `Fsr4ForceModel=2` INT8 para RDNA 2/3, `FsrAgilitySDKUpgrade` e **FSR Frame Generation**).
  - **NVIDIA GeForce RTX → DLSS 5**: integração com **OptiScaler_DLSSNR v0.2.0 (`[DlssNr]`)** + **RenoDX DLSS 5** + runtimes `nvngx_dlss.dll`, `nvngx_dlssg.dll`, `nvngx_dlssnr.dll`, `sl.dlss_nr.dll` + **Feeder Universal**.
- **Download Flexível (~279 MB)**: você pode optar por instalar os módulos do DLSS 5 / Upscale diretamente no `VortexPROSetup.exe` ou baixar sob demanda dentro do próprio app quando clicar na aba Upscale.
- **Verificação Obrigatória de Placa de Vídeo**: valida automaticamente sua GPU antes de ativar (impedindo ativação incompatível e orientando o modo correto para sua placa).
- **Trava Obrigatória Anti-Cheat**: detecta **EasyAntiCheat**, **BattlEye**, **Riot Vanguard**, **EA AntiCheat / Javelin**, **Ricochet**, **FACEIT** e **VAC**, bloqueando alterações em jogos online competitivos.
- **Grade em Blocos + Card Expansível + Backup em 1 Clique**: backup transacional antes de modificar arquivos e restauração exata para o original com 1 clique.
- **Menu In-Game Personalizado do Vórtex + Atalhos**:
  - `Home` — Painel flutuante personalizado **Vórtex Upscale** (*Feather Control, Módulo Universal, NR Styler, Modo ON/OFF, Global Control, nitidez e resolução*)
  - `Insert` — Menu completo do **OptiScaler**
  - `F6` / `End` — Liga / desliga o Upscale em tempo real
  - `F5` — Comparativo visual **A/B Split**

### 6. Vórtex Audio Intelligence & Modo Passos Pro (WASAPI + Equalizer APO Ao Vivo)
Processamento passivo em tempo real sobre a saída de áudio do Windows **com equalização real aplicada ao vivo no headset**:
- **Equalizador 8 Bandas Ao Vivo no Headset (Equalizer APO)**: aplica sua curva paramétrica e presets diretamente no headset selecionado via `vortex_pro_eq.txt` (sem alterar arquivos do sistema), com detecção de status em tempo real, instalação em 1 clique e acesso rápido ao `Configurator.exe`.
- **Perfis Recomendados por Headset × Jogo (1 Clique)**: calibrações otimizadas para **Fifine**, **HyperX**, **Logitech G**, **Razer**, **IEM In-Ear** e **JBL/Padrão** com foco em **Call of Duty: Warzone**, **Counter-Strike 2 (CS2)** e **Valorant**.
- **Modo Passos Pro (Compressor DRC + Limiter)**: atenua picos altos de explosões e tiros enquanto preserva a nitidez máxima de passos, recargas e portas.
- **Radar Sonoro 360° & Radar Visual OSD**: leitura espacial em estéreo e surround **5.1 / 7.1** com indicador direcional sobre a tela.
- **Espectrograma / FFT, Classificação Acústica & Calibração**: analisador de fase/clipping, microfone, Dynamic Audio Zoom com snippet em memória e calibração de canais **L/R**.

### 7. Game Booster Ao Vivo, Overlay OSD, Mira Central, Replay & Benchmark
- **Game Booster Inteligente**: detecta o jogo em primeiro plano, aplica afinidade **P-Core / E-Core**, prioridade de CPU/GPU e limpa RAM automaticamente ao abrir o jogo.
- **Overlay OSD Pro (Sem Injeção)**: monitoramento discreto (`Ctrl + Shift + O`) em **5 estilos visuais** com **FPS**, **1% Low**, frametime e temperaturas.
- **Benchmark Center**: registra sessões reais com **FPS Médio** e **1% Low**, histórico das últimas 10 partidas e comparativo **Antes vs Depois**.
- **Clipe & Replay Instantâneo**: buffer contínuo em memória RAM com salvamento rápido em **MP4**.
- **Mira Central Estática & Treino FPS / Diário K/D**: retículo customizável, cronômetro (`Ctrl + Shift + T` / `Ctrl + Shift + R`) e registro de partidas (`Ctrl + Shift + K`).

### 8. Formatação Limpa Windows 10/11 & Pendrive Bootável
- **Criador de Pendrive Bootável & Modo Gamer Limpo (`autounattend.xml`)**: prepara a mídia com criação automática de conta local, remoção de bloatware na instalação e bypass de requisitos **TPM / RAM**.
- **Pacote Pós-Formatação (`VortexPostInstall`)**: reinstalação automatizada do ambiente pós-formatação.

### 9. Utilitários Pro, Notificações, Cloud Sync & `.vortexprofile`
- **Suíte de Utilitários**: Atualizador de Aplicativos, Drivers, Desinstalador Pro, Analisador de Disco & Duplicados, Gerenciador de Processos/Serviços, Diagnóstico BSOD, Destruidor Seguro e Reparo do Windows.
- **Central de Notificações (Sino)**: ícone discreto no topo (amarelo quando há alertas não lidos, cinza quando vazio) com painel lateral dedicado.
- **Conta Vórtex & Cloud Sync**: autenticação segura (OAuth / E-mail / 2FA com proteção **DPAPI**) com sincronização automática de **Audio Intelligence**, **Upscale**, perfis de jogos e preferências.
- **Backup Portátil (`.vortexprofile`)**: exporte e importe toda a sua configuração em um único arquivo após formatar ou trocar de PC.

---

## 📦 Instalação e Atualização Automática

1. Baixe o instalador oficial na página de releases:
   - 👉 [**Baixar VortexPROSetup.exe (Última Versão)**](https://github.com/RickMorgan06/VortexPRO-Updates/releases/latest/download/VortexPROSetup.exe)
2. Execute o `VortexPROSetup.exe` (ele já contém o aplicativo principal e o desinstalador oficial embutidos na pasta de instalação, além de opções para pacote pós-formatação e módulos extras do **Upscale**).
3. Sempre que houver uma nova compilação publicada, o **VÓRTEX PRO** verifica automaticamente em segundo plano e notifica no **Sino** / menu de atualização para baixar e atualizar direto pelo `VortexPROSetup.exe`.

| Arquivo na Release | Descrição |
| :--- | :--- |
| **`VortexPROSetup.exe`** | Instalador oficial completo (instala e atualiza o VÓRTEX PRO automaticamente) |

---

## 🔒 Segurança e Integridade

- **Backup & Reversão**: otimizações do Windows e arquivos modificados pelo Upscale contam com backup automático e restauração em 1 clique.
- **Transparência Anti-Cheat**: o Upscale bloqueia jogos protegidos por anti-cheat online; Overlay, Radar e Audio Intelligence atuam de forma passiva.
- **Verificação SHA-256**: toda atualização baixada pelo instalador ou pelo aplicativo valida integridade e assinatura antes de aplicar.

---

<div align="center">

**VÓRTEX PRO** • Por **RickMorgan**  
[Ir para Releases e Download](https://github.com/RickMorgan06/VortexPRO-Updates/releases/latest)

</div>
