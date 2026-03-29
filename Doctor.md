# Doctor
## PT-PT
O `doctor` serve para validar se o sistema está coerente com o perfil aplicado e com o hardware detetado.
### Comando
```bash
scripts/archdev doctor
O que valida
- comandos base
- serviços do sistema
- desktop
- stack de desenvolvimento
- helpers instalados
Interpretação
- [ok] — tudo certo
- [aviso] — não crítico ou esperado no contexto atual
- [falha] — algo deve ser corrigido
Sensível a perfil
- minimal trata tooling de desenvolvimento como opcional
- dev e full tratam tooling de desenvolvimento como obrigatório
Sensível a hardware
- uma VM não é validada como se fosse bare metal
- overrides de GPU só são exigidos quando fazem sentido
- alguns serviços podem ser tratados como opcionais conforme o ambiente
Exemplos típicos
- em minimal, ausência de Docker ou PostgreSQL pode aparecer como aviso, não como falha
- numa VM, certos comportamentos de GPU não devem ser tratados como erro
- em full, php, composer, docker, psql, pg_isready e helpers devem aparecer como válidos
EN
The doctor validates the installed system against the active profile and detected hardware.
Run:
scripts/archdev doctor
It validates
- base commands
- system services
- desktop stack
- development stack
- installed helpers
Output
- [ok] — working as expected
- [aviso] — warning or expected non-critical state
- [falha] — something should be fixed
It is:
- profile-aware
- hardware-aware