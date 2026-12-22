# Inventário da VM vítima

Documento de inventário. Já existem: KVM no Dell (seção 6), rede isolada aplicada
(seção 8), a VM vítima criada, com Ubuntu Server e OpenSSH instalados (seção 9), e o
agente do Wazuh instalado na VM, com o gerente rodando no meu notebook (seção 10).

## 1. Para que serve a VM vítima

- É o único alvo das simulações de ataque do laboratório, e é de minha propriedade.
- Gera logs sintéticos (por exemplo, tentativas de login) para treinar detecção.
- Envia esses logs ao Wazuh, que roda no Dell (host).

## 2. Inventário

| Item                    | Escolha                                                                 | Por quê |
|-------------------------|-------------------------------------------------------------------------|---------|
| Sistema operacional     | Ubuntu Server LTS, só terminal, sem interface gráfica                   | Leve, estável, suporte longo e muita documentação; sem interface gráfica gasta menos recursos |
| Processadores virtuais  | 2                                                                       | Suficiente para um servidor simples sem pesar no Dell |
| Memória                 | 2 GB                                                                    | Atende o sistema, o SSH e o agente do Wazuh, deixando memória para o host |
| Disco                   | Arquivo comum no SSD, de até 20 GB, que cresce conforme o uso; sem particionar o SSD | Não mexe nas partições do Dell e é fácil de apagar depois |
| Rede                    | Rede isolada do lab, 192.168.100.0/24; Dell em 192.168.100.1; VM em 192.168.100.10; sem saída para a internet durante os testes | Separa o lab da rede de casa e impede que qualquer teste alcance terceiros |

## 3. O que será instalado dentro da VM

| Software        | Por quê                                              | Estado    |
|-----------------|------------------------------------------------------|-----------|
| SSH             | Gerar log de tentativas de login para as detecções   | Instalado (OpenSSH server, ver seção 9) |
| Agente do Wazuh | Enviar os logs da VM para o Wazuh no Dell            | Instalado, ativo, ID 001 (ver seção 10) |

O SSH e o agente do Wazuh já estão instalados.

## 4. O que NÃO entra na VM

- Dado pessoal.
- Segredo (senhas reais, tokens, chaves privadas).
- Acesso à rede de casa.
- Ferramenta de ataque contra terceiros.

## 5. Como desfazer o lab

1. Desligar a VM.
2. Apagar o arquivo de disco dela.

Como o disco é um arquivo comum, o SSD e as partições do Dell não são afetados.

## 6. KVM instalado no Dell (feito em 19/12/2026)

O KVM foi instalado no Dell (host) em 19/12/2026.

- Pacotes: qemu-system-x86, libvirt-daemon-system, libvirt-clients, bridge-utils e virt-manager.
- Versão do virsh: 12.0.0.
- O usuário foi adicionado aos grupos libvirt e kvm.

Papel de cada peça:

- **KVM:** o motor de virtualização dentro do kernel do Linux.
- **libvirt:** o gerenciador que cria, liga e desliga as VMs.
- **virt-manager:** a tela gráfica para usar o libvirt.

**Situação nesta data:** a VM ainda não existia (criada depois, ver seção 9).

## 7. ISO e definição da rede (feito em 19/12/2026)

- **ISO:** Ubuntu Server 26.04.1 LTS, baixada da fonte oficial em `~/isos` e verificada
  com `sha256sum` (resultado OK) em 19/12/2026.
- **Rede isolada:** a definição foi criada em [infra/rede-lab-isolada.xml](../infra/rede-lab-isolada.xml)
  (rede `lab-isolada`, bridge `virbr-lab`, Dell em 192.168.100.1, sem elemento forward e sem DHCP).
  Foi aplicada no libvirt em 19/12/2026 (ver seção 8).

## 8. Rede aplicada no libvirt (feito em 19/12/2026)

- A rede `lab-isolada` foi aplicada com `virsh net-define` e `virsh net-start`, e está ativa.
- O auto-iniciar ficou **desligado de propósito**: o lab só liga manualmente.

## 9. VM vítima criada (feito em 19/12/2026)

| Item                | Valor |
|---------------------|-------|
| Nome no KVM         | `vm-vitima` |
| Rede                | `lab-isolada` |
| Recursos            | 2 vCPU, 2048 MiB de memória, disco de 20 GiB |
| Sistema             | Ubuntu Server 26.04.1 LTS, instalado da ISO verificada |
| IP                  | fixo, 192.168.100.10/24 |
| Hostname            | `vmvitima` |
| Usuário             | `leandro` |
| SSH                 | OpenSSH server instalado, com autenticação por senha |

A senha não é registrada neste repositório.

**Verificações feitas**
- Login no console da VM: confirmado.
- Ping do Dell para 192.168.100.10: respondeu 3/3, sem perda.
- Tentativas de SSH do Dell foram negadas por senha e ficaram registradas no log da VM.
  Isso já gera o tipo de log que o lab quer detectar.

**Ainda não confirmado:** acesso SSH bem-sucedido do Dell para a VM.

## 10. Wazuh e agente instalados (feito em 22/12/2026)

- **Gerente do Wazuh:** versão 4.14.12, no meu notebook, fora da VM. O início é manual,
  não liga sozinho.
- **Agente do Wazuh:** instalado na VM vítima. Como a VM não tem internet, levei o pacote
  oficial do notebook para a VM por cópia segura (`scp`).
- **Estado do agente:** ativo, ID 001.
- **Primeiro teste:** três tentativas de login SSH com senha errada, só na minha VM.
  O Wazuh detectou com as regras 5760 e 2502. Detalhes em
  [wazuh-primeiro-teste.md](wazuh-primeiro-teste.md).

## 11. Próxima fatia

Guardar a evidência do teste e escrever uma regra de detecção minha.
