# Instalação do Debian 12 ARM64 no VMware Fusion (Mac com Apple Silicon M4)

## 1. Objetivo

Criar uma máquina virtual chamada **Cliente-interno-ARM64**, com Debian 12
(Bookworm) ARM64 e ambiente gráfico GNOME, no VMware Fusion de um MacBook
Air M4.

Este roteiro é a versão para VMware do
[roteiro do VirtualBox](https://github.com/matzbar/debian12-arm64-virtualbox-mac/blob/main/instalacao_debian12_arm64_virtualbox.md). Ele foi
escrito a partir de uma instalação real, passo a passo, e os prints mostram
cada tela.

> **Nomes usados:** VM `Cliente-interno-ARM64`, hostname **`debian`** e
> usuário `usuario` (troque o usuário pelo seu). Use `debian` como hostname
> já na instalação. Nos prints, a instalação usou o hostname
> `Cliente-interno` e o usuário `analista`; o hostname foi trocado depois
> para `debian` (seção 7.7).

> **Legenda de validação:**
> ✅ testado na instalação real · ⏳ ainda não testado

> **Diferença principal em relação ao VirtualBox:** o NAT do VMware
> (**Share with my Mac**) tem um servidor DNS próprio no gateway da rede
> virtual. Ele encaminha as consultas para o resolvedor do Mac. Por isso o
> problema do DNS `244.x.x.x`, que travou a instalação no VirtualBox, não
> aconteceu aqui: o instalador acessou `deb.debian.org` sem nenhum erro e sem
> nenhum ajuste. ✅

---

## 2. Pré-requisitos

- Mac com Apple Silicon (M1–M4).
- VMware Fusion (gratuito). Nesta instalação: **VMware Fusion Professional
  26H1u1 (25689522)**. ✅
- Conexão do Mac à internet (neste caso, por Wi-Fi).
- ISO **netinst ARM64** do Debian 12:

```text
~/VirtualMachines/debian-12.10.0-arm64-netinst.iso
```

Ela está na área de arquivo do Debian:
<https://cdimage.debian.org/cdimage/archive/12.10.0/arm64/iso-cd/>

> **Atenção à arquitetura:** use a ISO `arm64`. A ISO `amd64` não funciona
> no VMware Fusion de Macs com Apple Silicon.

> **Observação:** hoje o Debian 12 é `oldstable`, e a versão estável atual é
> o Debian 13 (trixie). O Debian 12 continua recebendo suporte. Se a VM não
> precisa ser especificamente Debian 12, considere instalar o 13 com a ISO
> `debian-13.x.y-arm64-netinst.iso`. Os passos são praticamente os mesmos.

> **Idioma do Fusion:** a interface do VMware Fusion não tem tradução para
> português. Os nomes de menus e botões aparecem aqui em inglês, como na tela.

### 2.1. Conferir a integridade da ISO (opcional)

Baixe também o arquivo `SHA256SUMS` da mesma pasta da ISO e compare:

```bash
shasum -a 256 ~/VirtualMachines/debian-12.10.0-arm64-netinst.iso
```

O valor deve ser igual ao da linha `debian-12.10.0-arm64-netinst.iso` no
`SHA256SUMS`.

### 2.2. Instalar o VMware Fusion

1. Baixe o `.dmg` pelo portal da Broadcom (<https://support.broadcom.com>),
   em **My Downloads → VMware Fusion**. É preciso ter uma conta gratuita.
2. Abra o `.dmg` e arraste o **VMware Fusion** para **Aplicativos**.
3. Abra o Fusion e conceda as permissões que o macOS pedir em **Ajustes do
   Sistema → Privacidade e Segurança** (por exemplo, **Acessibilidade**).
4. Se for pedida uma licença, escolha o uso gratuito (**Personal Use**).

### 2.3. Disponibilizar o `vmrun` no Terminal (opcional)

O `vmrun` é a ferramenta de linha de comando do Fusion, o equivalente ao
`VBoxManage`. Ele não é obrigatório neste roteiro, mas ajuda no diagnóstico.

```bash
"/Applications/VMware Fusion.app/Contents/Library/vmrun" list
```

Para usar só `vmrun`, adicione um alias ao `~/.zshrc`:

```bash
echo 'alias vmrun="/Applications/VMware Fusion.app/Contents/Library/vmrun"' >> ~/.zshrc
```

---

## 3. Criar a máquina virtual

1. No Fusion, clique em **File → New** (ou no botão **+** da janela
   **Virtual Machine Library**). ✅
2. Em **Select the Installation Method**, escolha **Install from disc or
   image** e clique em **Continue**. ✅

   ![Select the Installation Method](imagens/vmware/01-fusion-metodo-instalacao.png)

3. Clique em **Use another disc or disc image...** (ou arraste a ISO para a
   janela) e selecione `~/VirtualMachines/debian-12.10.0-arm64-netinst.iso`. ✅

   ![Escolher a ISO](imagens/vmware/02-fusion-escolher-iso.png)

   O Fusion reconhece o sistema sozinho e mostra **Debian 12.x 64-bit Arm**
   abaixo do nome da ISO. Não há tela separada para escolher o sistema.
   Clique em **Continue**.

   ![ISO reconhecida como Debian 12.x 64-bit Arm](imagens/vmware/03-fusion-iso-reconhecida.png)

4. A tela **Finish** mostra o resumo padrão: **Debian 12.x 64-bit Arm**,
   disco de 20 GB, 2 GB de memória, **Share with my Mac (NAT)** e 2 CPUs.
   Clique em **Customize Settings**, não em **Finish**. ✅

   ![Resumo da VM na tela Finish](imagens/vmware/04-fusion-resumo-finish.png)

5. Salve a VM com o nome `Cliente-interno-ARM64` na pasta
   `~/VirtualMachines`. O Fusion cria o pacote
   `~/VirtualMachines/Cliente-interno-ARM64.vmwarevm`. ✅
6. Abre a janela **Settings** da VM. Ajuste nela os itens das seções 3.1,
   3.2 e 4. **Ainda não inicie a VM.** ✅

   ![Janela Settings da VM](imagens/vmware/05-fusion-settings.png)

> No Apple Silicon, o Fusion sempre usa firmware **UEFI**. Não há opção de
> BIOS para ajustar. O disco é **NVMe** e o CD/DVD é **SATA**.

### 3.1. Hardware virtual

Em **Settings → Processors & Memory**:

| Recurso    | Padrão do Fusion | Recomendado com GNOME |
| ---------- | ---------------- | --------------------- |
| Processors | 2 núcleos        | 2 a 4 núcleos         |
| Memory     | 2048 MB          | **4096 MB**           |

![Processors & Memory](imagens/vmware/06-fusion-processadores-memoria.png)

> Na instalação real a VM ficou com os 2048 MB padrão e funcionou, mas com
> pouca folga: com o GNOME aberto, sobraram cerca de 890 MB livres (seção 11).
> Para uso no dia a dia, aumente para 4096 MB com a VM desligada.
>
> O Fusion mostra quanto sobra de memória para o Mac. Num Mac de 16 GB, com
> 4096 MB na VM, sobram cerca de 12 GB para o macOS.

### 3.2. Disco virtual

Em **Settings → Hard Disk (NVMe)**:

| Campo                   | Valor                                            |
| ----------------------- | ------------------------------------------------ |
| Disk size               | 20 GB (padrão); **25–30 GB** recomendado com GNOME |
| Pre-allocate disk space | Desmarcado (em **Advanced options**)             |

Depois de mudar o tamanho, clique em **Apply**. O botão só fica ativo
quando o valor muda.

![Hard Disk (NVMe)](imagens/vmware/07-fusion-disco-nvme.png)

> Nesta instalação o disco ficou com os 20 GB padrão. Funciona com GNOME,
> mas fica apertado se você for instalar muita coisa. Aumentar agora é bem
> mais fácil do que depois da instalação. O arquivo `.vmdk` só ocupa no Mac
> o espaço realmente usado.

---

## 4. Conferir a rede e o CD/DVD antes de instalar

Em **Settings → Network Adapter**: ✅

| Campo                   | Valor                       |
| ----------------------- | --------------------------- |
| Connect Network Adapter | Marcado                     |
| Internet Sharing        | **Share with my Mac** (NAT) |

![Network Adapter em Share with my Mac](imagens/vmware/08-fusion-rede-nat.png)

> **Se o DNS falhar** (por exemplo, por causa de VPN ou software de
> segurança no Mac), as alternativas estão na seção 9: definir um DNS
> público dentro da VM ou trocar para **Bridged Networking → Wi-Fi**.

Em **Settings → CD/DVD (SATA)**, confirme que **Connect CD/DVD Drive** está
marcado e apontando para `debian-12.10.0-arm64-netinst.iso`. ✅

![CD/DVD (SATA) com a ISO conectada](imagens/vmware/09-fusion-cd-dvd.png)

Volte em **Show All**, feche a janela **Settings** e clique no **▶** grande
no meio da tela da VM para ligá-la.

![VM pronta para ligar](imagens/vmware/10-fusion-vm-desligada.png)

---

## 5. Instalação do Debian

A VM dá boot pela ISO e mostra o menu do instalador (GNU GRUB). Clique
dentro da janela da VM, aperte **↓** para selecionar **Graphical install** e
aperte **Enter**. ✅ Abriu normalmente, sem tela preta.

![Menu GRUB do instalador](imagens/vmware/11-grub-instalador.webp)

> Se a tela ficar preta depois de escolher **Graphical install**, reinicie a
> VM (**Virtual Machine → Restart**) e escolha **Install** (modo texto). As
> perguntas são as mesmas.

> Para devolver o mouse e o teclado ao Mac, pressione **⌃ Control + ⌘
> Command**.

### 5.1. Idioma, localidade e teclado ✅

| Tela                   | Escolha                                      |
| ---------------------- | -------------------------------------------- |
| Select a language      | **Portuguese (Brazil) - Português do Brasil** |
| Selecionar sua localidade | **Brasil**                                |
| Configure o teclado    | O layout do teclado do seu Mac (por exemplo **Português Brasileiro** ou **Inglês Americano**) |

![Idioma](imagens/vmware/12-idioma.webp)

![Localidade](imagens/vmware/13-localidade.webp)

![Teclado](imagens/vmware/14-teclado.webp)

> O layout do teclado pode ser trocado depois com
> `sudo dpkg-reconfigure keyboard-configuration`.

### 5.2. Rede ✅

O instalador configurou a rede sozinho por DHCP, sem nenhum erro. Ele só
pergunta o nome da máquina e o domínio.

| Campo           | Valor        |
| --------------- | ------------ |
| Nome da máquina | **`debian`** |
| Nome de domínio | (em branco)  |

![Nome da máquina](imagens/vmware/15-nome-maquina.webp)

![Nome de domínio](imagens/vmware/16-dominio.webp)

> **Use `debian` como nome da máquina.** O print acima mostra
> `Cliente-interno`, nome usado no primeiro teste e trocado depois para
> `debian` (seção 7.7). Já digitando `debian` aqui, essa troca não é
> necessária. Use sempre letras minúsculas no nome da máquina.

### 5.3. Usuários e senhas ✅

| Campo                   | Valor                       |
| ----------------------- | --------------------------- |
| Senha de root           | **em branco** (recomendado) |
| Nome completo           | `Usuario`                   |
| Nome de usuário         | `usuario`                   |
| Senha do usuário        | uma senha forte, digitada duas vezes |

![Senha do root em branco](imagens/vmware/17-senha-root.webp)

![Nome completo do usuário](imagens/vmware/18-nome-completo.webp)

![Nome de usuário](imagens/vmware/19-nome-usuario.webp)

![Senha do usuário](imagens/vmware/20-senha-usuario.webp)

> **Importante:** com a senha de root em branco, a conta root fica
> desabilitada, o instalador instala o `sudo` e coloca o primeiro usuário no
> grupo `sudo`. Se você definir uma senha de root, o `sudo` não é instalado
> (foi o que aconteceu na instalação do VirtualBox). Nesse caso, siga a
> seção 7.2.

### 5.4. Fuso horário ✅

Em **Configurar o relógio**, selecione o seu estado (neste caso,
**São Paulo**).

![Fuso horário](imagens/vmware/21-fuso-horario.webp)

### 5.5. Particionamento ✅

1. Método: **Assistido – usar o disco inteiro**.

   ![Método de particionamento](imagens/vmware/22-particionamento-metodo.webp)

2. Disco: **`/dev/nvme0n1` – VMware Virtual NVMe Disk**. No Fusion ARM o
   disco é NVMe, e não `sda` como no VirtualBox. O instalador mostra 21.5 GB
   para um disco de 20 GB do Fusion (GB decimais).

   ![Disco a particionar](imagens/vmware/23-particionamento-disco.webp)

3. Esquema: **Todos os arquivos em uma partição (para iniciantes)**.

   ![Esquema de particionamento](imagens/vmware/24-particionamento-esquema.webp)

4. O instalador propôs:

   | Partição | Tamanho  | Uso                         |
   | -------- | -------- | --------------------------- |
   | `#1`     | 536.9 MB | ESP (partição de sistema EFI) |
   | `#2`     | 19.9 GB  | `/` em ext4                 |
   | `#3`     | 1.0 GB   | swap                        |

   Escolha **Finalizar o particionamento e escrever as mudanças no disco**.

   ![Resumo das partições](imagens/vmware/25-particionamento-resumo.webp)

5. Em **Escrever as mudanças nos discos?**, marque **Sim** e clique em
   **Continuar**.

   ![Confirmar a gravação no disco](imagens/vmware/26-particionamento-confirmar.webp)

> Essa confirmação apaga o disco selecionado. Aqui ele é o disco virtual
> recém-criado.

Depois disso o instalador instala o sistema base, o que leva alguns minutos.

### 5.6. Mídia adicional ✅

O instalador identifica a mídia
(`Debian GNU/Linux 12.10.0 "Bookworm" - Official arm64 NETINST`) e pergunta
**"Ler mídia de instalação adicional?"** → **Não**.

![Mídia adicional](imagens/vmware/27-midia-adicional.webp)

### 5.7. Espelho do repositório ✅

| Campo   | Valor                                                          |
| ------- | -------------------------------------------------------------- |
| País    | Brasil                                                         |
| Espelho | `deb.debian.org` (já vem selecionado; outras opções: `ftp.br.debian.org`, `debian.c3sl.ufpr.br`, `mirror.uepg.br`) |
| Proxy   | Em branco, a menos que a sua rede exija proxy                  |

![Espelho do repositório](imagens/vmware/28-espelho.webp)

![Proxy em branco](imagens/vmware/29-proxy.webp)

> Foi nesta etapa que a instalação no VirtualBox travou, por causa do DNS.
> Se aparecer **"Problemas no repositório do espelho de rede"**, siga a
> seção 9.1 sem sair do instalador.

### 5.8. Configurando o apt ✅

A tela **"Configurando o apt"** passou rapidamente, sem erro de espelho. O
DNS do NAT do Fusion funcionou sem nenhum ajuste. Se ela ficar mais de 15
minutos parada no mesmo ponto, veja a seção 9.1.

### 5.9. Popularity-contest ✅

"Participar do concurso de utilização de pacotes?" → **Não** (já vem
marcado).

![Popularity-contest](imagens/vmware/30-popularity-contest.webp)

### 5.10. Seleção de software ✅

Marque:

- [x] ambiente de área de trabalho no Debian
- [x] GNOME
- [x] servidor SSH (para acessar a VM pelo Terminal do Mac)
- [x] utilitários de sistema padrão

Deixe os demais (Xfce, KDE Plasma, servidor web etc.) desmarcados.

![Seleção de software](imagens/vmware/31-selecao-software.webp)

A instalação do GNOME baixa de 1 a 2 GB e pode levar de 10 a 30 minutos. A
barra às vezes parece parada em alguns pacotes, mas é normal.

### 5.11. Carregador de inicialização (EFI) ✅

Na instalação real esta pergunta **não apareceu**: o instalador configurou o
boot UEFI sozinho. Se ela aparecer (**"Forçar instalação extra para o
caminho removível EFI?"**), responda **Sim**.

> A cópia no caminho removível (`\EFI\BOOT\BOOTAA64.EFI`) garante o boot
> mesmo que a entrada de boot não fique guardada na NVRAM da VM. No VirtualBox
> isso foi necessário. No Fusion é só uma precaução.

### 5.12. Fim da instalação ✅

Em **"Instalação completada"**, clique em **Continuar**. A VM reinicia. Se
ela voltar ao menu do instalador, desligue-a e desconecte a ISO em
**Settings → CD/DVD (SATA)** (desmarque **Connect CD/DVD Drive**).

Na instalação real a VM reiniciou direto no sistema instalado, sem voltar
ao instalador.

![Instalação completada](imagens/vmware/32-instalacao-completa.webp)

---

## 6. Primeira inicialização ✅

A tela de login do GNOME deve aparecer. Entre com o usuário `usuario`. ✅

![Tela de login do GNOME](imagens/vmware/33-login-gnome.webp)

Para conferir a versão e o kernel, abra o **Terminal** do GNOME:

```bash
cat /etc/debian_version
```

```bash
uname -r -m
```

O resultado esperado é `12.x` e algo como `6.1.0-xx-arm64 aarch64`. ✅
Na instalação real o kernel foi o `6.1.0-58-arm64` (o `hostnamectl` também
mostra essas informações; veja o print da seção 7.7).

---

## 7. Pós-instalação ✅

### 7.1. Conferir a rede, o DNS e os repositórios ✅

```bash
ip -4 addr
```

```bash
cat /etc/resolv.conf
```

| Resultado                        | Significado                    |
| -------------------------------- | ------------------------------ |
| `nameserver` terminado em `.2`   | OK. É o DNS do NAT do Fusion. ✅ (`172.16.150.2`) |
| `nameserver 244.x.x.x` ou nenhum | Problema. Veja a seção 9.2.    |

Atualize a lista de pacotes:

```bash
sudo apt update
```

O resultado deve ser `Atingido`/`Obter` nas três fontes, **sem** `Falha
temporária resolvendo`. ✅ Funcionou na primeira tentativa, terminando com
`All packages are up to date.`. O `sudo` também funcionou para o usuário,
porque a senha de root ficou em branco na instalação.

O arquivo `/etc/apt/sources.list` deve conter:

```text
deb http://deb.debian.org/debian bookworm main non-free-firmware
deb http://deb.debian.org/debian bookworm-updates main non-free-firmware
deb http://security.debian.org/debian-security bookworm-security main non-free-firmware
```

Se ainda houver uma linha `deb cdrom:...`, comente-a com `#`.

### 7.2. Instalar o `sudo` (só se você definiu senha de root)

> Não foi necessário na instalação real: com a senha de root em branco, o
> usuário já veio com `sudo`. ✅

Como root:

```bash
su -
```

```bash
apt install -y sudo
```

```bash
usermod -aG sudo usuario
```

A permissão vale a partir do próximo login do `usuario`.

### 7.3. Instalar o GNOME (só se ele não foi instalado)

```bash
sudo apt install -y task-gnome-desktop
```

```bash
sudo reboot
```

### 7.4. Instalar o open-vm-tools ✅

> Na instalação real o instalador do Debian detectou o VMware e já instalou
> o `open-vm-tools` e o `open-vm-tools-desktop` (versão 12.2.0). Confira com
> `dpkg -l open-vm-tools open-vm-tools-desktop`; se aparecerem com `ii`, pule
> esta seção.

É o equivalente às Guest Additions do VirtualBox: melhora a integração com o
Fusion (área de transferência, ajuste de tela, pastas compartilhadas e
desligamento correto pelo Fusion).

```bash
sudo apt install -y open-vm-tools open-vm-tools-desktop
```

```bash
sudo reboot
```

Na instalação real funcionaram ✅:

- **Ajuste de tela:** ao redimensionar a janela do Fusion, a área de trabalho
  do GNOME acompanha o novo tamanho, tanto numa janela pequena quanto numa
  grande.
- **Copiar e colar nos dois sentidos:**
  - Do Mac para a VM: copie no macOS com `⌘ + C` e cole no Terminal do GNOME
    com `Ctrl + Shift + V` (nos outros aplicativos da VM, `Ctrl + V`).
  - Da VM para o Mac: copie no Terminal do GNOME com `Ctrl + Shift + C` (nos
    outros aplicativos, `Ctrl + C`) e cole no macOS com `⌘ + V`.

![Ajuste de tela: janela pequena](imagens/vmware/37-ajuste-tela-pequena.png)

![Ajuste de tela: janela grande](imagens/vmware/38-ajuste-tela-grande.webp)

> **Resolução de tela:** se em outra instalação a resolução ficar fixa e não
> acompanhar o tamanho da janela, veja a seção 9.4.

### 7.5. Atualizar o sistema

```bash
sudo apt update && sudo apt full-upgrade -y
```

> Na instalação real não havia nada para atualizar: o `apt update` já
> respondeu `All packages are up to date.`. Rode este comando de tempos em
> tempos para receber as atualizações de segurança.

### 7.6. Acessar a VM por SSH a partir do Mac ✅

O servidor SSH já vem instalado e ativo (ele foi marcado na seleção de
software, seção 5.10).

1. **Dentro da VM**, descubra o IP:

   ```bash
   ip -4 -br addr
   ```

   Use o endereço da interface `enp2s0`, sem o `/24` (na instalação real,
   `172.16.150.128`).

2. **No Terminal do macOS** (fora da janela do Fusion: `⌘ + Espaço` →
   "Terminal"), conecte trocando `IP_DA_VM` pelo IP do passo anterior:

   ```bash
   ssh usuario@IP_DA_VM
   ```

3. Na primeira conexão, responda `yes` à pergunta *"Are you sure you want to
   continue connecting"* e digite a senha do usuário. Nada aparece enquanto
   você digita a senha; isso é normal.

O prompt muda para `usuario@debian:~$`. Para sair, digite `exit`.

![SSH a partir do Terminal do Mac](imagens/vmware/36-ssh-do-mac.webp)

> `IP_DA_VM` é só um marcador: digitado literalmente, o `ssh` responde
> `Could not resolve hostname ip_da_vm`. Rodar o comando dentro da própria VM
> também funciona, mas só testa a VM conectando nela mesma.
>
> O IP vem do DHCP do NAT do Fusion e costuma se manter, mas pode mudar. Se a
> conexão falhar um dia, confira o IP de novo com `ip -4 -br addr`.

### 7.7. Trocar o hostname depois da instalação ✅

Só é necessário se, na seção 5.2, você usou um nome diferente de `debian`
(nos prints, `Cliente-interno`). Dá para trocar com a VM ligada.

Troque o nome:

```bash
sudo hostnamectl set-hostname debian
```

Ajuste o `/etc/hosts` (troque `Cliente-interno` pelo nome antigo). Sem isso,
o `sudo` passa a mostrar o aviso `unable to resolve host debian`:

```bash
sudo sed -i 's/\bCliente-interno\b/debian/g' /etc/hosts
```

Confira:

```bash
hostnamectl
```

```bash
cat /etc/hosts
```

O `hostnamectl` deve mostrar `Static hostname: debian`, e o `/etc/hosts`
deve ter a linha:

```text
127.0.1.1	debian
```

![Hostname trocado para debian](imagens/vmware/34-hostname-debian.webp)

O prompt do terminal continua mostrando o nome antigo até você abrir um novo
terminal ou reiniciar:

```bash
sudo reboot
```

> O nome da VM no Fusion (`Cliente-interno-ARM64`) é outra coisa e não muda
> com isso. Para trocá-lo, desligue a VM e, na **Virtual Machine Library**,
> clique com o botão direito → **Rename**.

---

## 8. Acessar um shell durante a instalação

Use isto só se precisar diagnosticar algum problema durante a instalação.

### 8.1. Método recomendado: "Executar um shell" pelo menu do instalador

Esse método não usa atalhos de teclado e não depende do Fusion:

1. Na tela de erro, clique em **Voltar** até chegar ao **menu principal** do
   instalador (a lista de etapas).
2. Escolha **Executar um shell** e confirme com **Continuar**.
3. Rode os comandos de diagnóstico e correção (seção 9.1).
4. Digite `exit` para voltar ao menu principal.
5. No menu, escolha **Configurar o gerenciador de pacotes** (ou a etapa
   seguinte) para continuar de onde parou.

### 8.2. Alternativa: trocar de console pelo teclado ⏳

No Fusion, a combinação **⌃ Control + ⌥ Option + fn + F2** deve enviar
**Ctrl + Alt + F2** para a VM.

| Ação                                | Combinação no Mac                     |
| ----------------------------------- | ------------------------------------- |
| Abrir o shell (console 2)           | **⌃ + ⌥ + fn + F2**, depois **Enter** |
| Ver o log do instalador (console 4) | **⌃ + ⌥ + fn + F4**                   |
| Voltar à tela gráfica do instalador | **⌃ + ⌥ + fn + F5**                   |

> No VirtualBox, trocar de console pelo teclado físico deu conflito com o
> VoiceOver e obrigou a reiniciar a VM. Se não tiver certeza, prefira o
> método 8.1.

---

## 9. Diagnóstico e correção de rede/DNS

> Nesta instalação nenhum destes passos foi necessário. Eles ficam aqui caso
> a sua rede (VPN, proxy, software de segurança) cause problemas.

### 9.1. Durante a instalação

Abra um shell (seção 8) e rode:

```bash
ip addr
```

```bash
ip route
```

```bash
cat /etc/resolv.conf
```

```bash
nslookup deb.debian.org
```

```bash
wget -O- http://deb.debian.org/debian/dists/bookworm/Release | head -5
```

> No `wget`, a opção é **`-O` (letra O maiúscula)**, não `-0` (zero).

Como interpretar:

| Sintoma                                            | Causa provável         | Ação                                              |
| -------------------------------------------------- | ---------------------- | ------------------------------------------------- |
| Sem `inet` em `ip addr`                            | Placa de rede          | Conferir **Settings → Network Adapter** (seção 4) |
| Tem IP, mas `Temporary failure in name resolution` | DNS                    | Corrigir o DNS (abaixo)                           |
| DNS resolve, mas o `wget` não conecta              | Proxy/firewall da rede | Configurar proxy ou testar outra rede             |
| O `wget` funciona                                  | Espelho escolhido      | Voltar e escolher `deb.debian.org`                |

Correção do DNS dentro do instalador:

```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

Teste de novo com o `wget`. Se funcionar, digite `exit`, volte ao menu e
escolha o espelho novamente.

> A mensagem `Cannot write to '-'` no fim do `wget ... | head -5` **não é
> erro**. Ela aparece porque o `head` fecha a saída depois de 5 linhas.

> **Não volte até a etapa "Configurar a rede"** no instalador: ela grava de
> novo o DNS recebido por DHCP.

### 9.2. No sistema instalado

**Solução imediata (temporária):**

```bash
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```

> Essa alteração é perdida quando o DHCP renova a configuração ou quando a VM
> reinicia.

**Solução definitiva com o GNOME (NetworkManager):**

```bash
nmcli connection show
```

```bash
sudo nmcli connection modify "NOME_DA_CONEXAO" ipv4.ignore-auto-dns yes ipv4.dns "8.8.8.8 1.1.1.1"
```

```bash
sudo nmcli connection up "NOME_DA_CONEXAO"
```

**Alternativa no Fusion:** em **Settings → Network Adapter**, troque para
**Bridged Networking → Wi-Fi**. A VM passa a pegar IP e DNS direto do
roteador, como se fosse outro computador da rede.

### 9.3. IPv6

Se o DNS funcionar, mas os downloads ficarem parados, desative o IPv6
temporariamente para testar:

```bash
echo 1 | sudo tee /proc/sys/net/ipv6/conf/all/disable_ipv6
```

### 9.4. Resolução de tela fixa

Se, mesmo com o `open-vm-tools-desktop`, a tela não acompanhar o tamanho da
janela:

1. Ajuste manualmente em **Configurações → Telas** do GNOME.
2. Ou instale um kernel mais novo do repositório `bookworm-backports`, que
   traz drivers de vídeo mais recentes para ARM. ⏳

```bash
echo "deb http://deb.debian.org/debian bookworm-backports main non-free-firmware" | sudo tee /etc/apt/sources.list.d/backports.list
```

```bash
sudo apt update
```

```bash
sudo apt install -y -t bookworm-backports linux-image-arm64
```

```bash
sudo reboot
```

---

## 10. Resumo das configurações

| Item                    | Configuração/resultado                              |
| ----------------------- | --------------------------------------------------- |
| Host                    | MacBook Air M4, conectado por Wi-Fi                 |
| Hypervisor              | VMware Fusion Professional 26H1u1 (25689522)        |
| Máquina virtual         | `Cliente-interno-ARM64`                             |
| Hostname                | `debian`                                            |
| Sistema                 | Debian 12 (Bookworm) ARM64, kernel 6.1.0-58-arm64   |
| ISO                     | `debian-12.10.0-arm64-netinst.iso`                  |
| RAM / CPUs              | 2048 MB (testado; 4096 MB recomendado) / 2          |
| Firmware                | UEFI                                                |
| Disco                   | NVMe, 20 GB, alocação dinâmica (`/dev/nvme0n1`)     |
| Partições               | ESP 512M (vfat), `/` 18,5G (ext4), swap 976M        |
| Rede                    | NAT, IP 172.16.150.128, DNS 172.16.150.2 (sem ajuste) |
| Espelho                 | `deb.debian.org`                                    |
| Ambiente gráfico        | GNOME                                               |
| Integração com o Fusion | `open-vm-tools` e `open-vm-tools-desktop` 12.2.0    |
| Acesso remoto           | SSH a partir do Mac                                 |
| Situação                | **Validado** (seção 11)                             |

---

## 11. Validação final

- [x] VM criada no Fusion com a ISO arm64.
- [x] Instalador gráfico abriu sem tela preta.
- [x] Instalador acessou `deb.debian.org` sem erro de DNS.
- [x] `sudo` funcionando para o usuário.
- [x] GNOME instalado e tela de login funcionando.
- [x] VM inicializando no sistema instalado (boot UEFI correto).
- [x] `open-vm-tools` e `open-vm-tools-desktop` instalados e ativos.
- [x] Servidor SSH ativo na VM.
- [x] DNS do NAT do Fusion (`.2`) e `apt update` sem erros.
- [x] Ajuste de tela ao redimensionar a janela do Fusion.
- [x] Copiar e colar do Mac para a VM (`Ctrl + Shift + V` no Terminal).
- [x] Copiar e colar da VM para o Mac (`Ctrl + Shift + C` no Terminal).
- [x] Acesso por SSH a partir do Mac.

Para conferir tudo de uma vez, cole no Terminal da VM:

```bash
echo "== Sistema =="; hostnamectl | grep -E "Static|Operating|Kernel|Arch"
echo "== Disco =="; lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT /dev/nvme0n1
echo "== Memória =="; free -h | head -2
echo "== Rede/DNS =="; ip -4 -br addr; grep nameserver /etc/resolv.conf
echo "== open-vm-tools =="; dpkg -l open-vm-tools open-vm-tools-desktop 2>&1 | grep -E "^ii|não|no packages"; systemctl is-active open-vm-tools
echo "== SSH =="; systemctl is-active ssh
echo "== Boot UEFI =="; [ -d /sys/firmware/efi ] && echo "UEFI OK"
echo "== Atualizações =="; sudo apt update 2>&1 | tail -1
```

Resultado na instalação real ✅:

![Validação final](imagens/vmware/35-validacao-final.webp)

| Verificação     | Resultado                                              |
| --------------- | ------------------------------------------------------ |
| Hostname        | `debian`                                               |
| Sistema         | Debian GNU/Linux 12 (bookworm), kernel 6.1.0-58-arm64  |
| Disco           | `nvme0n1` 20G: ESP 512M, `/` 18,5G, swap 976M          |
| Memória         | 1,9 GiB total, ~890 MiB disponível com GNOME aberto    |
| Rede            | `enp2s0` 172.16.150.128/24, DNS 172.16.150.2           |
| open-vm-tools   | 12.2.0 instalado, serviço `active`                     |
| SSH             | `active`                                               |
| Boot            | UEFI OK                                                |
| Atualizações    | `All packages are up to date.`                         |

Próximos passos opcionais:

- [ ] Pastas compartilhadas entre o Mac e a VM (**Settings → Sharing**;
      dentro da VM, montar com `vmhgfs-fuse`).
- [ ] Criar um **snapshot** da VM neste estado limpo (**Virtual Machine →
      Snapshots → Take Snapshot**), para restaurar se algo der errado depois.
- [ ] Aumentar a memória para 4096 MB (com a VM desligada, em
      **Settings → Processors & Memory**).
