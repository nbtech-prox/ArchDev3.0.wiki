O `ArchDev 4.0` é a evolução declarativa do projeto. A ideia é tornar a instalação mais previsível, mais reutilizável e mais adaptável ao hardware real.
## Princípios
- perfis declarativos
- separação por domínio funcional
- tuning por máquina fora do perfil
- snapshots antes e depois de alterações
- `doctor` no fim do `apply`
- defaults seguros para VM e hardware genérico
## O que já existe
| Área | Estado |
|---|---|
| `playbooks/site-4.yml` | já concluída |
| `scripts/archdev` | já concluída |
| deteção assistida de hardware | já concluída |
| `host_vars` por hostname | já concluída |
| adaptação a VMs | já concluída |
| validação real em VM (`minimal`, `full`) | já concluída |
## Estrutura da 4.0
- `base`
- `security`
- `aur`
- `workstation`
- `btrfs`
- `desktop`
- `dev_core`
- `docker`
- `laravel`
- `postgresql`
- `opencode`
## Ideia central
O `4.0` tenta separar duas perguntas:
- **o que instalar?** → perfil
- **como adaptar à máquina real?** → `host_vars`
Isto permite manter o projeto mais reutilizável para:
- máquinas físicas AMD
- hardware genérico
- VMs
## Estado atual da migração
- o fluxo `3.0` continua estável
- o `4.0` já suporta deteção assistida de hardware
- o `doctor` já valida por perfil e por hardware
- `Hyprland` e `SDDM` já têm tratamento específico para VMs
- `minimal` e `full` já foram validados em VM Arch Linux limpa
## EN
`ArchDev 4.0` is the declarative evolution of the project.
## Core ideas
- declarative profiles
- functional role separation
- host-aware tuning
- safer defaults for VMs and generic hardware
- post-apply validation
- predictable rollback paths
## Already available
- `playbooks/site-4.yml`
- `scripts/archdev`
- assisted hardware detection
- host-specific vars
- VM-aware handling
- validated VM runs for `minimal` and `full`
## Navegação
| Quero ir para... | Página |
|---|---|
| página inicial | [[Home]] |
| instalação | [[01-Installation]] |
| perfis | [[02-Profiles]] |
| validação | [[04-Doctor]] |
| rollback | [[05-Rollback]] |
| tema dinâmico | [[06-Dynamic-Wallpaper-Theming]] |
| pós-instalação | [[07-Post-Install]] |
| troubleshooting | [[08-Troubleshooting]] |
| atalhos de teclado | [[09-Keybindings]] |