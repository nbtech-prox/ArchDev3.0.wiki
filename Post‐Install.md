Depois da instalação, o primeiro passo recomendado é:
`sudo reboot`
## Helpers úteis
`archdev-bitwarden-setup`  
`sudo archdev-postgresql-setup`  
`archdev-backup-keys`  
`archdev-gpu-status`
## Checks rápidos
`docker run hello-world`  
`opencode`  
`laravel --version`  
`poetry --version`
## Tarefas recomendadas
- configurar Bitwarden
- inicializar PostgreSQL
- fazer backup de chaves SSH/GPG
- testar wallpaper sync
- confirmar que o `doctor` termina sem falhas
## Fluxo recomendado
1. reiniciar o sistema
2. correr helpers importantes
3. validar o desktop
4. validar a stack de desenvolvimento
5. criar snapshot manual antes de grandes alterações
## Exemplo
`sudo reboot`  
`sudo archdev-postgresql-setup`  
`archdev-bitwarden-setup`  
`archdev-backup-keys`  
`./scripts/archdev doctor`
## EN
After installation, the first recommended step is:
`sudo reboot`
## Useful helpers
`archdev-bitwarden-setup`  
`sudo archdev-postgresql-setup`  
`archdev-backup-keys`  
`archdev-gpu-status`
## Recommended follow-up
- configure Bitwarden
- initialize PostgreSQL
- back up SSH/GPG keys
- verify `doctor`
## Navegação
| Quero ir para... | Página |
|---|---|
| página inicial | [[Home]] |
| instalação | [[Installation]] |
| perfis | [[Profiles]] |
| arquitetura 4.0 | [[ArchDev-4.0]] |
| validação | [[Doctor]] |
| rollback | [[Rollback]] |
| tema dinâmico | [[Dynamic-Wallpaper-Theming]] |
| troubleshooting | [[Troubleshooting]] |