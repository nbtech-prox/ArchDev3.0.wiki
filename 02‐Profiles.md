O `ArchDev` organiza a instalação em três perfis principais. O objetivo é permitir uma instalação progressiva, sem obrigar toda a stack em todas as máquinas.
## Visão rápida
| Perfil | Para quem | O que instala |
|---|---|---|
| `minimal` | desktop base | UI, browser, terminal, segurança, snapshots |
| `dev` | workstation de desenvolvimento | `minimal` + Docker, PHP, Python, PostgreSQL, Node, OpenCode |
| `full` | workstation completa | `dev` + ferramentas adicionais de produtividade e tooling |
## `minimal`
Inclui:
- desktop base
- browser
- terminal
- launcher
- notificações
- screenshots
- clipboard
- segurança base
- `Btrfs`, `Snapper`, `UFW`, `Fail2ban`
## `dev`
Inclui tudo do `minimal` e acrescenta:
- Docker
- Laravel / PHP / Composer
- Python / Poetry
- PostgreSQL
- Node / npm
- OpenCode
## `full`
Inclui tudo do `dev` e acrescenta:
- ferramentas extra de produtividade
- Bun, pnpm, yarn
- Redis
- DBeaver
- pgcli
- tmux
- just
- shellcheck
- ansible-lint
- tooling adicional
## Distinção importante
| Conceito | Significa |
|---|---|
| `profile` | o que instalar |
| `host_vars` | como adaptar a instalação ao hardware da máquina |
## EN
`ArchDev` currently uses three main profiles.
## Quick view
| Profile | Purpose |
|---|---|
| `minimal` | desktop base |
| `dev` | development workstation |
| `full` | complete workstation |
### `minimal`
- desktop base
- browser
- terminal
- launcher
- notifications
- screenshots
- clipboard
- security baseline
### `dev`
Everything in `minimal`, plus:
- Docker
- Laravel / PHP / Composer
- Python / Poetry
- PostgreSQL
- Node / npm
- OpenCode
### `full`
Everything in `dev`, plus:
- extra developer and productivity tooling
- Redis, DBeaver, pgcli, Bun, pnpm, yarn, tmux, just, shellcheck, ansible-lint, etc.
## Important distinction
- `profile` = what gets installed
- `host_vars` = how installation adapts to the machine
## Navegação
| Quero ir para... | Página |
|---|---|
| página inicial | [[Home]] |
| instalação | [[01-Installation]] |
| arquitetura 4.0 | [[03-ArchDev-4.0]] |
| validação | [[04-Doctor]] |
| rollback | [[05-Rollback]] |
| tema dinâmico | [[06-Dynamic-Wallpaper-Theming]] |
| pós-instalação | [[07-Post-Install]] |
| troubleshooting | [[08-Troubleshooting]] |
| atalhos de teclado | [[09-Keybindings]] |