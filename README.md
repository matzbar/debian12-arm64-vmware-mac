# debian12-arm64-vmware-mac

Passo a passo para instalar o **Debian 12 (Bookworm) ARM64** em uma máquina
virtual no **VMware Fusion**, em um Mac com Apple Silicon (testado em um
MacBook Air M4).

📄 Guia completo: [instalacao_debian12_arm64_vmware.md](instalacao_debian12_arm64_vmware.md)

## Conteúdo

- Criação da VM no VMware Fusion (UEFI, disco NVMe, rede NAT)
- Instalação do Debian 12 pela ISO netinst arm64, com capturas de tela de cada etapa
- Primeira inicialização com GNOME
- Pós-instalação (`sudo`, `open-vm-tools`, SSH)
- Diagnóstico de rede/DNS

As capturas de tela ficam em [`imagens/vmware/`](imagens/vmware/).

## Ambiente testado

| Item       | Versão                                        |
| ---------- | --------------------------------------------- |
| Host       | MacBook Air M4 (Apple Silicon)                |
| Hypervisor | VMware Fusion Professional 26H1u1 (25689522)  |
| ISO        | `debian-12.10.0-arm64-netinst.iso`            |

Legenda usada no guia: ✅ testado na instalação real · ⏳ ainda não testado.
