# Installation
## PT-PT
### Recomendado no archinstall
Para melhor compatibilidade com o `ArchDev`, recomenda-se:
- bootloader: `Limine`
- filesystem: `Btrfs`
- audio: `PipeWire`
- perfil base: `Minimal`
### Fluxo estável (3.0)
```bash
git clone https://github.com/nbtech-prox/ArchDev3.0.git
cd ArchDev3.0
chmod +x setup.sh
./setup.sh full
Também podes usar:
./setup.sh minimal
./setup.sh dev
./setup.sh full
Fluxo declarativo (4.0 preview)
scripts/archdev init
scripts/archdev apply minimal
scripts/archdev apply dev
scripts/archdev apply full
scripts/archdev status
scripts/archdev doctor
Depois da instalação
sudo reboot
Notas
- o 4.0 já cria snapshots pre/post quando o snapper está disponível
- o fluxo novo deteta hardware e grava inventories/host_vars/<hostname>.yml
- em VM, o desktop já foi validado para minimal e full
EN
Recommended Arch assumptions:
- Limine
- Btrfs
- PipeWire
- Minimal base profile
Stable install:
git clone https://github.com/nbtech-prox/ArchDev3.0.git
cd ArchDev3.0
chmod +x setup.sh
./setup.sh full
4.0 preview:
scripts/archdev apply full
After install:
sudo reboot