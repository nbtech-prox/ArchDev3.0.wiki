# ArchDev-4.0
## PT-PT
O `ArchDev 4.0` é a evolução declarativa do projeto.
### Princípios
- perfis declarativos
- separação por domínio funcional
- tuning por máquina fora do perfil
- snapshots antes e depois de alterações
- `doctor` no fim do `apply`
- defaults seguros para VM e hardware genérico
### O que já existe
- `playbooks/site-4.yml`
- `scripts/archdev`
- deteção assistida de hardware
- `inventories/host_vars/<hostname>.yml`
- adaptação a `vmware`, `virtualbox`, `kvm`
- validação real em VM para `minimal` e `full`
### Estrutura da 4.0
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
### O que isto significa na prática
O `4.0` tenta separar duas perguntas:
- **o que instalar?** → perfil
- **como adaptar à máquina real?** → `host_vars`
Isto permite manter o projeto mais reutilizável para:
- máquinas físicas AMD
- hardware genérico
- VMs
## EN
`ArchDev 4.0` is the declarative evolution of the project.
### Core ideas
- declarative profiles
- functional role separation
- machine-specific tuning outside the global profile
- snapshots before and after relevant changes
- post-apply validation with `doctor`
- safe defaults for VMs and generic hardware
### Already available
- `playbooks/site-4.yml`
- `scripts/archdev`
- assisted hardware detection
- host-specific vars in `inventories/host_vars/<hostname>.yml`
- VM-aware handling for `vmware`, `virtualbox`, and `kvm`
- validated VM runs for `minimal` and `full`