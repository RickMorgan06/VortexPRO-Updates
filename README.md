# VORTEX PRO OPTIMIZER v2.6.83

Desenvolvido por **RickMorgan**.

Utilitário completo de otimização de sistema, latência competitiva, áudio espacial, gerenciamento de jogos e tuning avançado para Windows 10/11.

---

## Principais Recursos Implementados

- **Motor de Otimizações com Cofres AES-256 & Reversão Total**: centenas de ajustes seguros para CPU, GPU, Memória RAM, Rede Competitiva, Energia (planos customizados) e Serviços do Windows, com Ponto de Restauração automático e reversão completa no desinstalador integrado.
- **Audio Intelligence Engine (15 Módulos + Equalizer APO Ao Vivo)**:
  - Radar Sonoro 360°, Identificação Acústica em tempo real, Estimativa de Proximidade, Confiança Direcional, Separação de Stems, Dynamic Audio Zoom com snippet em memória, Timeline Acústica, Noise & Stereo Phase Analyzer e DRC Limiter.
  - Presets dedicados por **Headset × Jogo** (*Fifine, HyperX, Logitech G, Razer, IEM, JBL/Padrão* × *Warzone, CS2, Valorant*) e **Equalizador de 8 Bandas aplicado ao vivo no headset selecionado via Equalizer APO** (`vortex_pro_eq.txt`), com detecção automática e instalação guiada em 1 clique.
- **Ponte DLSS 5 & OptiScaler_DLSSNR (NVIDIA / AMD / Intel)**:
  - Suporte integrado para NVIDIA DLSS / DLSS-G / DLSS NR (`nvngx_dlss.dll`, `nvngx_dlssg.dll`, `nvngx_dlssnr.dll`), **OptiScaler_DLSSNR v0.2.0** (AMD FidelityFX FSR 4.0.2 & Intel XeSS 2.1), ReShade Add-on 6.8.0 e RenoDX DLSS 5.
  - Verificação de anti-cheat em tempo real, backup e restauração limpa com 1 clique, e overlay in-game (`HOME` / `INSERT` / `Alt+X` / `F9`).
- **Game Launcher & Modo Big Picture**: biblioteca unificada, captura automática de mídia, trailers em 1x, perfis por jogo, Game Booster automático em segundo plano e Replay Buffer configurável por atalho.
- **Suite Gamer PRO & Ferramentas de Sistema**: Backup de Saves na Nuvem (Google Drive), limpeza de Shader Cache, Monitor de Hardware em tempo real, Testes de Estresse, Reparo de Registro/Terminal integrado e Assistente de Formatação / ISO Oficial do Windows.
- **Execução Silenciosa na Bandeja**: minimiza sem perda de funções (Game Booster, Áudio APO, Radar, Overlay, Mira e Hotkeys continuam ativos em segundo plano).

---

## Canal de Atualizações e Releases

- **Repositório público oficial (Releases, Manifesto e Votação ★)**: `https://github.com/RickMorgan06/VortexPRO-Updates`

As releases públicas disponibilizam exclusivamente:
- **`VortexPROSetup.exe`** — Instalador oficial completo (já inclui o `VORTEX_PRO_OPTIMIZER.exe` e o desinstalador integrado `VORTEX_PRO_UNINSTALL.exe` na pasta de instalação).
- **`latest.json`** — Manifesto automático de atualização com verificação SHA-256.
- **`vortex_dlss_pack.zip`** — Pacote modular DLSS 5 / OptiScaler / FSR 4 / XeSS para download sob demanda caso o usuário opte por baixar depois da instalação.

> Todas as instalações do aplicativo consultam `latest.json` automaticamente e oferecem atualização integrada para a versão mais recente publicada.

---

## Assinatura Digital (Code Signing)

Os scripts `COMPILAR_EXE.bat` e `.github/workflows/release.yml` assinam digitalmente via Authenticode SHA-256 todos os binários gerados (`VORTEX_PRO_OPTIMIZER.exe`, `VORTEX_PRO_UNINSTALL.exe` e `VortexPROSetup.exe`) antes de empacotar e gerar `latest.json`.
