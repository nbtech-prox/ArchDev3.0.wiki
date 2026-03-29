## Problemas comuns
### SDDM volta ao login
- normalmente é problema de arranque da sessão
- verificar a sessão `Hyprland`
- confirmar ambiente gráfico seguro em VM
### Hyprland crash em VM
- normalmente relacionado com renderer / EGL
- confirmar o modo seguro para `vmware`, `virtualbox` ou `kvm`
### UFW / iptables falha
- muitas vezes é mismatch entre kernel em execução e módulos instalados
- confirmar com:
`uname -r`  
`ls /lib/modules`
### Docker instalado mas não funciona sem sudo
- pode ser necessário fazer logout/login
### PHP com warnings de extensões
- verificar pacotes corretos
- verificar `php.ini`
- reexecutar perfil `dev` ou `full` se necessário
### Tema dinâmico não atualiza
Confirmar:
`command -v archdev-theme-sync`  
`command -v archdev-set-wallpaper`  
`command -v archdev-wallpaper-picker`  
`ls ~/.config/archdev/theme`
### Waybar não arranca
Arrancar manualmente para ver o erro:
`waybar`
### Doctor com avisos
- alguns avisos são esperados conforme perfil ou hardware
- distinguir sempre `[aviso]` de `[falha]`
## EN
## Common issues
- SDDM returns to login
- Hyprland crashes in VM
- UFW / iptables failures
- Docker requires logout/login
- PHP extension warnings
- dynamic theming does not update
- Waybar fails to start
- `doctor` warnings must be interpreted in context
## Useful checks
`uname -r`  
`ls /lib/modules`  
`waybar`  
`command -v archdev-theme-sync`  
`ls ~/.config/archdev/theme`  
`docker run hello-world`  
`./scripts/archdev doctor`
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
| atalhos de teclado | [[09-Keybindings]] |