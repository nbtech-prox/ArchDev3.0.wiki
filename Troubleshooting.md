# Troubleshooting
## PT-PT
### SDDM volta ao login
Se o `SDDM` voltar ao ecrã de login depois de introduzires a password:
- verificar a sessão `Hyprland`
- confirmar se o arranque da sessão está a usar o wrapper correto
- em VM, verificar o ambiente gráfico seguro
### Hyprland crash em VM
Se o `Hyprland` crashar numa VM:
- normalmente é um problema de renderer / EGL
- confirmar o modo seguro para `vmware`, `virtualbox` ou `kvm`
- verificar se a sessão arranca corretamente via `SDDM`
### UFW / iptables falha
Se o `UFW` falhar com erros de `iptables`:
- verificar se houve update de kernel sem reboot
- confirmar:
```bash
uname -r
ls /lib/modules
Um mismatch entre kernel em execução e módulos instalados pode quebrar o UFW.
Docker instalado mas não funciona sem sudo
Se o Docker estiver instalado mas não funcionar no utilizador atual:
- pode ser necessário fazer logout/login
- depois testar:
docker run hello-world
PHP com warnings de extensões
Se o PHP mostrar warnings sobre extensões ausentes:
- confirmar se os pacotes certos estão instalados
- verificar se o php.ini não tem entradas inválidas para módulos built-in
- voltar a correr o perfil dev ou full se necessário
Tema dinâmico não atualiza
Se o tema por wallpaper não atualizar:
- confirmar se existem os comandos:
command -v archdev-theme-sync
command -v archdev-set-wallpaper
command -v archdev-wallpaper-picker
- confirmar se existem ficheiros em:
~/.config/archdev/theme/
Waybar não arranca
Se a waybar desaparecer após trocar wallpaper:
- verificar o CSS gerado
- arrancar manualmente para ver o erro:
waybar
Doctor com avisos
Nem todos os avisos são falhas reais:
- em minimal, muita tooling de desenvolvimento é opcional
- em VM, alguns comportamentos esperados não devem ser tratados como falha
- o importante é distinguir [aviso] de [falha]
EN
Common issues
- SDDM returns to login
- Hyprland crashes in VM
- UFW / iptables fails
- Docker needs logout/login
- PHP extension warnings
- dynamic theming does not update
- Waybar fails to start
- doctor warnings must be interpreted in context
Useful checks
uname -r
ls /lib/modules
waybar
command -v archdev-theme-sync
ls ~/.config/archdev/theme
docker run hello-world
scripts/archdev doctor