Esta página mostra a forma recomendada de instalar o `ArchDev`, tanto no fluxo estável (`3.0`) como no fluxo declarativo em evolução (`4.0`).
## Pré-requisitos recomendados
Para melhor compatibilidade com o `ArchDev`, recomenda-se:
| Opção | Valor recomendado |
|---|---|
| Bootloader | `Limine` |
| Filesystem | `Btrfs` |
| Audio | `PipeWire` |
| Perfil base | `Minimal` |
## Fluxo estável (3.0)
Este continua a ser o caminho principal e mais seguro.
`git clone https://github.com/nbtech-prox/ArchDev3.0.git`  
`cd ArchDev3.0`  
`chmod +x setup.sh`  
`./setup.sh full`
Também podes escolher:
- `./setup.sh minimal`
- `./setup.sh dev`
- `./setup.sh full`
## Fluxo declarativo (4.0 preview)
O fluxo 4.0 já é utilizável para testes e validação real.
- `scripts/archdev init`
- `scripts/archdev apply minimal`
- `scripts/archdev apply dev`
- `scripts/archdev apply full`
- `scripts/archdev status`
- `scripts/archdev doctor`
## Depois da instalação
- `sudo reboot`
## Notas práticas
- o `4.0` já cria snapshots `pre/post` quando o `snapper` está disponível
- o fluxo novo deteta hardware e grava `inventories/host_vars/<hostname>.yml`
- em VM, o desktop já foi validado para `minimal` e `full`
## EN
This page documents the recommended installation flow for both:
- stable `3.0` via `setup.sh`
- evolving `4.0` via `scripts/archdev`
### Recommended Arch assumptions
- `Limine`
- `Btrfs`
- `PipeWire`
- `Minimal` base profile
### Stable install
`git clone https://github.com/nbtech-prox/ArchDev3.0.git`  
`cd ArchDev3.0`  
`chmod +x setup.sh`  
`./setup.sh full`
### 4.0 preview
- `scripts/archdev apply full`
### After install
- `sudo reboot`
## Navegação
| Quero ir para... | Página |
|---|---|
| página inicial | [[Home]] |
| perfis | [[02-Profiles]] |
| arquitetura 4.0 | [[03-ArchDev-4.0]] |
| validação | [[04-Doctor]] |
| rollback | [[05-Rollback]] |
| tema dinâmico | [[06-Dynamic-Wallpaper-Theming]] |
| pós-instalação | [[07-Post-Install]] |
| troubleshooting | [[08-Troubleshooting]] |
| atalhos de teclado | [[09-Keybindings]] |