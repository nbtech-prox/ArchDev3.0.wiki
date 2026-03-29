# Profiles
## PT-PT
O `ArchDev` organiza a instalação em três perfis principais.
### `minimal`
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
### `dev`
Inclui tudo do `minimal` e acrescenta:
- Docker
- Laravel / PHP / Composer
- Python / Poetry
- PostgreSQL
- Node / npm
- OpenCode
### `full`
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
### Distinção importante
- `profile` = o que instalar
- `host_vars` = como adaptar ao hardware da máquina
## EN
Profiles:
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
### Important distinction
- `profile` = what gets installed
- `host_vars` = how installation adapts to the machine