O `ArchDev` é uma workstation Arch Linux baseada em Ansible, pensada para criar um ambiente reproduzível, modular e fácil de recuperar.
O projeto tem hoje dois fluxos:
- `3.0` — fluxo estável com `setup.sh`
- `4.0` — fluxo declarativo em evolução com `scripts/archdev`
## Navegação
| Quero... | Página |
|---|---|
| instalar o sistema | [[Installation]] |
| perceber os perfis | [[Profiles]] |
| entender a nova arquitetura | [[ArchDev-4.0]] |
| validar o sistema | [[Doctor]] |
| recuperar o sistema | [[Rollback]] |
| perceber o tema dinâmico | [[Dynamic-Wallpaper-Theming]] |
| fazer tarefas pós-instalação | [[Post-Install]] |
| resolver problemas | [[Troubleshooting]] |
## Estado atual
- o fluxo `3.0` continua estável
- o fluxo `4.0` já suporta:
  - deteção assistida de hardware
  - `host_vars` por máquina
  - `doctor` sensível a perfil e hardware
  - suporte validado em VM para `minimal` e `full`
## EN
`ArchDev` is an Ansible-based Arch Linux workstation bootstrap focused on reproducibility, modular profiles, host-aware setup, and safer rollback/recovery.
## Navigation
| I want to... | Page |
|---|---|
| install the system | [[Installation]] |
| understand the profiles | [[Profiles]] |
| understand the new architecture | [[ArchDev-4.0]] |
| validate the system | [[Doctor]] |
| recover the system | [[Rollback]] |
| understand dynamic theming | [[Dynamic-Wallpaper-Theming]] |
| follow post-install steps | [[Post-Install]] |
| troubleshoot issues | [[Troubleshooting]] |
E em cada página da Wiki, no fim, acrescenta isto:
---
## Navegação
| Quero ir para... | Página |
|---|---|
| página inicial | [[Home]] |
| perfis | [[Profiles]] |
| arquitetura 4.0 | [[ArchDev-4.0]] |
| validação | [[Doctor]] |
| rollback | [[Rollback]] |
| tema dinâmico | [[Dynamic-Wallpaper-Theming]] |
| pós-instalação | [[Post-Install]] |
| troubleshooting | [[Troubleshooting]] |
