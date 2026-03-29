O `ArchDev` usa `Btrfs + Snapper` para snapshots e rollback.
## Helper global
`archdev-rollback list`  
`archdev-rollback create pre-update-manual`  
`archdev-rollback last`  
`archdev-rollback 75`
## O que faz cada comando
| Comando | Função |
|---|---|
| `list` | lista snapshots existentes |
| `create` | cria snapshot manual |
| `last` | usa o último snapshot `pre-apply` conhecido |
| `<id>` | faz rollback para um snapshot específico |
## Quando usar
- antes de updates mais arriscados
- depois de uma instalação ou alteração falhada
- quando o sistema fica instável após mudanças recentes
## Notas importantes
- o helper não depende de manter `~/ArchDev3.0`
- o helper usa `snapper`
- após rollback, normalmente deves reiniciar
- `last` depende do ficheiro:
  - `~/.local/state/archdev/last-apply.env`
## Exemplo
`archdev-rollback list`  
`archdev-rollback last`  
`sudo reboot`
## EN
Rollback is based on `Btrfs + Snapper`.
## Useful commands
`archdev-rollback list`  
`archdev-rollback create pre-update-manual`  
`archdev-rollback last`  
`archdev-rollback 75`
## Notes
- the helper works independently from the repository folder
- it relies on `snapper`
- a reboot is usually required after rollback
## Navegação
| Quero ir para... | Página |
|---|---|
| página inicial | [[Home]] |
| instalação | [[01-Installation]] |
| perfis | [[02-Profiles]] |
| arquitetura 4.0 | [[03-ArchDev-4.0]] |
| validação | [[04-Doctor]] |
| tema dinâmico | [[06-Dynamic-Wallpaper-Theming]] |
| pós-instalação | [[07-Post-Install]] |
| troubleshooting | [[08-Troubleshooting]] |
| atalhos de teclado | [[09-Keybindings]] |