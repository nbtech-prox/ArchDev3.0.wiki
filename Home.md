# Home
## PT-PT
O `ArchDev` é uma workstation Arch Linux baseada em Ansible, pensada para criar um ambiente reproduzível, modular e fácil de recuperar.
O projeto tem hoje dois fluxos:
- `3.0` — fluxo estável com `setup.sh`
- `4.0` — fluxo declarativo em evolução com `scripts/archdev`
### Objetivos principais
- desktop reproduzível com `Hyprland`, `Waybar`, `Rofi`, `Kitty` e `Neovim`
- perfis de instalação claros: `minimal`, `dev`, `full`
- adaptação ao hardware da máquina
- snapshots, rollback e validação pós-instalação
### Começar por aqui
- `[[Installation]]`
- `[[Profiles]]`
- `[[Doctor]]`
- `[[Rollback]]`
- `[[Troubleshooting]]`
### Estado atual
- o fluxo `3.0` continua estável
- o fluxo `4.0` já suporta:
  - deteção assistida de hardware
  - `host_vars` por máquina
  - `doctor` sensível a perfil e hardware
  - suporte validado em VM para `minimal` e `full`
## EN
`ArchDev` is an Ansible-based Arch Linux workstation bootstrap focused on reproducibility, modular profiles, host-aware setup, and safer rollback/recovery.
Current flows:
- `3.0` — stable via `setup.sh`
- `4.0` — declarative flow via `scripts/archdev`
Start with:
- `[[Installation]]`
- `[[Profiles]]`
- `[[Doctor]]`
- `[[Rollback]]`
- `[[Troubleshooting]]`
