# Dynamic-Wallpaper-Theming
## PT-PT
O desktop suporta tema dinâmico baseado no wallpaper atual.
### Como usar
Existem duas formas principais:
- `Super+Shift+W` abre o seletor gráfico de wallpapers
- no `Thunar`, botão direito numa imagem:
  - `Set as ArchDev wallpaper`
### O que acontece quando mudas wallpaper
O `ArchDev`:
1. aplica o wallpaper
2. extrai uma paleta de cores
3. escolhe a variante visual mais próxima
4. atualiza o tema do desktop automaticamente
### Componentes atualizados
- `waybar`
- `rofi`
- `kitty`
- `Hyprland`
- `gtk`
- `qt/kvantum`
### O que não muda dinamicamente
- `SDDM`
### Onde fica o tema gerado
```bash
~/.config/archdev/theme/
Exemplos de ficheiros gerados:
- theme.json
- kitty-theme.conf
- hypr-theme.conf
Notas
- o sistema guarda internamente o wallpaper atual
- a imagem escolhida pode vir de várias pastas do utilizador
- a paleta é gerada automaticamente
- o objetivo é manter coesão visual sem obrigar a ajustes manuais
EN
The desktop supports wallpaper-driven dynamic theming.
Entry points
- Super+Shift+W opens the wallpaper picker
- in Thunar, right click an image and choose:
  - Set as ArchDev wallpaper
Updated components
- waybar
- rofi
- kitty
- Hyprland
- gtk
- qt/kvantum
Not updated dynamically
- SDDM
Generated theme files
~/.config/archdev/theme/