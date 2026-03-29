O desktop suporta tema dinâmico baseado no wallpaper atual.
## Como usar
| Entrada | Ação |
|---|---|
| `Super+Shift+W` | abre o seletor gráfico de wallpapers |
| `Thunar` | botão direito numa imagem → `Set as ArchDev wallpaper` |
## O que acontece quando mudas wallpaper
O `ArchDev`:
1. aplica o wallpaper
2. extrai a paleta de cores
3. escolhe a variante visual mais próxima
4. atualiza o tema do desktop automaticamente
## Componentes atualizados
- `waybar`
- `rofi`
- `kitty`
- `Hyprland`
- `gtk`
- `qt/kvantum`
## O que não muda dinamicamente
- `SDDM`
## Onde fica o tema gerado
`~/.config/archdev/theme/`
Ficheiros típicos:
- `theme.json`
- `kitty-theme.conf`
- `hypr-theme.conf`
## Notas
- o sistema guarda internamente o wallpaper atual
- a imagem escolhida pode vir de várias pastas do utilizador
- a paleta é gerada automaticamente
- o objetivo é manter coesão visual sem obrigar a ajustes manuais
## EN
The desktop supports wallpaper-driven dynamic theming.
## Entry points
- `Super+Shift+W`
- `Thunar` context action: `Set as ArchDev wallpaper`
## Updated components
- `waybar`
- `rofi`
- `kitty`
- `Hyprland`
- `gtk`
- `qt/kvantum`
## Not updated dynamically
- `SDDM`
## Generated theme files
`~/.config/archdev/theme/`
## Navegação
| Quero ir para... | Página |
|---|---|
| página inicial | [[Home]] |
| instalação | [[01-Installation]] |
| perfis | [[02-Profiles]] |
| arquitetura 4.0 | [[03-ArchDev-4.0]] |
| validação | [[04-Doctor]] |
| rollback | [[05-Rollback]] |
| pós-instalação | [[07-Post-Install]] |
| troubleshooting | [[08-Troubleshooting]] |
| atalhos de teclado | [[09-Keybindings]] |