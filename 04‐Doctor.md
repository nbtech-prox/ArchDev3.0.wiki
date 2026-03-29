O `doctor` serve para validar se o sistema está coerente com o perfil aplicado e com o hardware detetado.
## Comando
`./scripts/archdev doctor`
## O que valida
| Área | Exemplos |
|---|---|
| Base | `ansible`, `git`, `curl`, `sudo` |
| Sistema | `NetworkManager`, `sshd`, `ufw`, `snapper`, `limine.conf` |
| Desktop | `Hyprland`, `waybar`, `rofi`, `kitty`, `firefox` |
| Desenvolvimento | `php`, `composer`, `docker`, `psql`, `pg_isready`, `opencode` |
| Helpers | `archdev-postgresql-setup`, `archdev-backup-keys`, etc. |
## Interpretação
| Resultado | Significa |
|---|---|
| `[ok]` | tudo certo |
| `[aviso]` | não crítico ou esperado no contexto atual |
| `[falha]` | algo deve ser corrigido |
## Sensível a perfil
- `minimal` trata tooling de desenvolvimento como opcional
- `dev` e `full` tratam tooling de desenvolvimento como obrigatório
## Sensível a hardware
- uma VM não é validada como se fosse bare metal
- overrides de GPU só são exigidos quando fazem sentido
- alguns serviços podem ser tratados como opcionais conforme o ambiente
## Exemplos típicos
- em `minimal`, ausência de Docker ou PostgreSQL pode aparecer como aviso
- em VM, certos comportamentos de GPU não devem ser tratados como falha
- em `full`, `php`, `composer`, `docker`, `psql`, `pg_isready` e helpers devem aparecer como válidos
## EN
The `doctor` validates the system against:
- the active profile
- the detected hardware
## Run
`./scripts/archdev doctor`
## Output
- `[ok]` — working as expected
- `[aviso]` — warning or expected non-critical state
- `[falha]` — something should be fixed
It is:
- profile-aware
- hardware-aware
## Navegação
| Quero ir para... | Página |
|---|---|
| página inicial | [[Home]] |
| instalação | [[01-Installation]] |
| perfis | [[02-Profiles]] |
| arquitetura 4.0 | [[03-ArchDev-4.0]] |
| rollback | [[05-Rollback]] |
| tema dinâmico | [[06-Dynamic-Wallpaper-Theming]] |
| pós-instalação | [[07-Post-Install]] |
| troubleshooting | [[08-Troubleshooting]] |
| atalhos de teclado | [[09-Keybindings]] |