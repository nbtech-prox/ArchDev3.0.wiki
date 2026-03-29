Esta página junta os atalhos e comandos mais importantes do ecossistema `ArchDev`.
Inclui:
- `Hyprland`
- interface desktop
- `Rofi`
- screenshots
- clipboard
- power / lock
- terminal / ZSH
- `Neovim`
- `bubble`
- launcher e utilitários
## Hyprland / Desktop
| Atalho | Ação |
|---|---|
| `Super + Enter` | abrir terminal (`kitty`) |
| `Super + B` | abrir browser (`firefox`) |
| `Super + E` | abrir explorador (`thunar`) |
| `Super + Space` | abrir launcher (`rofi`) |
| `Super + A` | abrir IDE / app principal |
| `Super + P` | abrir password manager (`rofi-rbw`) |
| `Super + V` | abrir clipboard manager |
| `Super + Shift + E` | abrir seletor de emojis |
| `Super + Shift + C` | abrir calculadora |
| `Super + Shift + N` | toggle night mode |
| `Super + Shift + W` | abrir wallpaper picker |
| `Super + Q` | fechar janela ativa |
| `Super + O` | menu de energia (`wlogout`) |
| `Super + Escape` | bloquear ecrã |
| `Super + X` | sair do `Hyprland` |
| `Super + F` | fullscreen |
| `Super + Shift + V` | toggle floating |
| `Super + Shift + P` | pseudo tiling |
| `Super + J` | toggle split |
## Foco e movimento de janelas
| Atalho | Ação |
|---|---|
| `Super + ←/→/↑/↓` | mover foco |
| `Super + Shift + ←/→/↑/↓` | mover janela |
| `Super + 1-9` | mudar workspace |
| `Super + Shift + 1-9` | mover janela para workspace |
| `Super + Tab` | workspace anterior |
| `Super + Ctrl + ←/→` | workspace seguinte/anterior |
| `Super + Ctrl + H/L` | workspace seguinte/anterior (vim-style) |
| `Super + Shift + H/L` | mover janela para workspace adjacente |
| `Super + S` | toggle special workspace |
| `Super + Shift + S` | mover janela para special workspace |
| `Super + Scroll` | mudar workspace com rato |
## Rato
| Ação | Resultado |
|---|---|
| `Super + botão esquerdo` | mover janela |
| `Super + botão direito` | redimensionar janela |
## Screenshots
| Atalho | Ação |
|---|---|
| `Print` | capturar região → editor |
| `Shift + Print` | capturar ecrã inteiro → editor |
| `Ctrl + Print` | capturar região → clipboard |
## Wallpaper / Tema dinâmico
| Entrada | Ação |
|---|---|
| `Super + Shift + W` | abrir seletor gráfico de wallpapers |
| `Thunar` → botão direito numa imagem | `Set as ArchDev wallpaper` |
## Rofi / Launchers
| Atalho | Ação |
|---|---|
| `Super + Space` | aplicações (`drun`) |
| `Super + Shift + E` | emoji |
| `Super + Shift + C` | calculadora |
| `Super + P` | passwords / Bitwarden |
| `Super + V` | histórico de clipboard |
## Terminal / ZSH
### Navegação e sistema
| Alias / Atalho | Ação |
|---|---|
| `ls` | `eza --icons --group-directories-first` |
| `ll` | listagem detalhada |
| `la` | listagem completa |
| `cat` | `bat` |
| `sys` | monitor de sistema |
| `nv` | `nvim` |
| `edit` | `nvim` |
| `lg` | `lazygit` |
| `ld` | `lazydocker` |
### Pacman / Yay
| Alias | Ação |
|---|---|
| `install` | instalar pacote |
| `update` | atualizar sistema |
| `search` | procurar pacote |
| `remove` | remover pacote |
### FZF / navegação
| Atalho | Ação |
|---|---|
| `Ctrl + T` | procurar ficheiros |
| `Ctrl + R` | procurar histórico |
| `Alt + C` | navegar diretórios com `zoxide` |
| `Alt + P` | procurar projetos Laravel |
| `Alt + G` | procurar repositórios Git |
| `Alt + D` | launcher dev interativo |
## Bubble
| Comando | Ação |
|---|---|
| `bubble p` | criar ambiente Python / Poetry |
| `bubble l` | criar ambiente Laravel / PHP |
## Laravel / PHP
| Alias | Ação |
|---|---|
| `artisan` | `php artisan` |
| `serve` | servidor local Laravel |
| `migrate` | correr migrations |
| `fresh` | reset de base de dados com seed |
| `tinker` | consola interativa |
| `laravel new nome` | criar novo projeto Laravel |
| `lar new nome` | alias curto para novo projeto |
## Python / Poetry
| Alias | Ação |
|---|---|
| `py` | `python` |
| `p` | `poetry` |
| `pr` | `poetry run` |
| `ps` | `poetry shell` |
| `pa` | `poetry add` |
| `flet-run` | correr app Flet |
| `flask-dev` | correr Flask em modo dev |
## Neovim
A tecla leader é `Space`.
| Atalho | Ação |
|---|---|
| `Space + ff` | procurar ficheiro |
| `Space + fg` | procurar texto |
| `Space + e` | árvore de ficheiros |
| `Space + lg` | abrir LazyGit |
| `Space + w` | guardar |
| `Space + q` | sair |
## Helpers úteis
| Comando | Ação |
|---|---|
| `archdev-bitwarden-setup` | configurar Bitwarden |
| `archdev-postgresql-setup` | configurar PostgreSQL |
| `archdev-backup-keys` | backup de chaves |
| `archdev-gpu-status` | mostrar estado de GPU |
| `archdev-rollback list` | listar snapshots |
| `archdev-rollback last` | rollback para último `pre-apply` |
## EN
This page is the reference sheet for the main `ArchDev` shortcuts and commands.
It includes:
- `Hyprland`
- desktop shortcuts
- `Rofi`
- screenshots
- clipboard
- power / lock
- terminal / ZSH
- `Neovim`
- `bubble`
- helper commands
Main examples:
- `Super + Enter` → terminal
- `Super + Space` → launcher
- `Super + Shift + W` → wallpaper picker
- `Print` / `Shift + Print` / `Ctrl + Print` → screenshots
- `Space + ff` / `Space + fg` in `Neovim`
- `bubble p` / `bubble l` for isolated environments
## Navegação
| Quero ir para... | Página |
|---|---|
| página inicial | [[Home]] |
| instalação | [[01-Installation]] |
| perfis | [[02-Profiles]] |
| arquitetura 4.0 | [[03-ArchDev-4.0]] |
| validação | [[04-Doctor]] |
| rollback | [[05-Rollback]] |
| tema dinâmico | [[06-Dynamic-Wallpaper-Theming]] |
| pós-instalação | [[07-Post-Install]] |
| troubleshooting | [[08-Troubleshooting]] |