# debian12-arm64-vmware-mac

Passo a passo para instalar o **Debian 12 (Bookworm) ARM64** com GNOME numa
máquina virtual do **VMware Fusion**, num Mac com Apple Silicon. Testado do
início ao fim num MacBook Air M4.

📄 **Guia completo:** [instalacao_debian12_arm64_vmware.md](instalacao_debian12_arm64_vmware.md)

## Conteúdo

1. Pré-requisitos (VMware Fusion e ISO netinst arm64)
2. Criação da VM no Fusion (UEFI, disco NVMe, rede NAT)
3. Instalação do Debian, com um print de cada tela
4. Primeira inicialização com GNOME
5. Pós-instalação: rede/DNS, `sudo`, `open-vm-tools`, SSH a partir do Mac e
   troca de hostname
6. Diagnóstico de rede/DNS, caso a sua rede cause problemas
7. Resumo das configurações e validação final

As capturas de tela ficam em [`imagens/vmware/`](imagens/vmware/).

## Ambiente testado

| Item         | Versão/resultado                                   |
| ------------ | -------------------------------------------------- |
| Host         | MacBook Air M4 (Apple Silicon), 16 GB              |
| Hypervisor   | VMware Fusion Professional 26H1u1 (25689522)       |
| ISO          | `debian-12.10.0-arm64-netinst.iso`                 |
| Sistema      | Debian 12 (bookworm), kernel 6.1.0-58-arm64        |
| Hostname     | `debian`                                           |
| Situação     | ✅ Validado (instalação, GNOME, `open-vm-tools`, SSH) |

Legenda usada no guia: ✅ testado na instalação real · ⏳ ainda não testado.

## Veja também

- [debian12-arm64-virtualbox-mac](https://github.com/matzbar/debian12-arm64-virtualbox-mac):
  a mesma instalação no VirtualBox, incluindo a correção do problema de DNS
  `244.x.x.x` que não acontece no VMware Fusion.
