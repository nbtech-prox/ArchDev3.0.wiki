Esta página mostra a forma recomendada de instalar o `ArchDev`, tanto no fluxo estável (`3.0`) como no fluxo declarativo em evolução (`4.0`).
## Pré-requisitos recomendados
Para melhor compatibilidade com o `ArchDev`, recomenda-se:
| Opção | Valor recomendado |
|---|---|
| Bootloader | `Limine` |
| Filesystem | `Btrfs` |
| Audio | `PipeWire` |
| Perfil base | `Minimal` |
## Fluxo estável (3.0)
Este continua a ser o caminho principal e mais seguro.
```bash
git clone https://github.com/nbtech-prox/ArchDev3.0.git
cd ArchDev3.0
chmod +x setup.sh
./setup.sh full
```
## Também podes escolher:
```bash
./setup.sh minimal
./setup.sh dev
./setup.sh full
```
## Fluxo declarativo (4.0 preview)
O fluxo 4.0 já é utilizável para testes e validação real.
```bash
scripts/archdev init
scripts/archdev apply minimal
scripts/archdev apply dev
scripts/archdev apply full
scripts/archdev status
scripts/archdev doctor
```
## Depois da instalação
```bash
sudo reboot
```
## Notas práticas
- o 4.0 já cria snapshots pre/post quando o snapper está disponível
- o fluxo novo deteta hardware e grava inventories/host_vars/<hostname>.yml
- em VM, o desktop já foi validado para minimal e full

# EN
This page documents the recommended installation flow for both:
- stable 3.0 via setup.sh
- evolving 4.0 via scripts/archdev
Recommended Arch assumptions
- Limine
- Btrfs
- PipeWire
- Minimal base profile
## Stable install
```Bash
git clone https://github.com/nbtech-prox/ArchDev3.0.git
cd ArchDev3.0
chmod +x setup.sh
./setup.sh full
```
## 4.0 preview
```bash
scripts/archdev apply full
```
## After install
```bash
sudo reboot
```
---
Navegação
- [Home]
- [Installation]
- [Profiles]
- [ArchDev-4.0]
- [Doctor]
- [Rollback]
- [Dynamic-Wallpaper-Theming]
- [Post-Install]
- [Troubleshooting]