# Inventário da VM vítima

Documento de planejamento. Nada descrito aqui foi instalado ou criado ainda.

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

## 3. O que será instalado dentro da VM (planejado)

| Software        | Por quê                                              | Estado    |
|-----------------|------------------------------------------------------|-----------|
| SSH             | Gerar log de tentativas de login para as detecções   | Planejado |
| Agente do Wazuh | Enviar os logs da VM para o Wazuh no Dell            | Planejado |

Nada disso está instalado hoje.

## 4. O que NÃO entra na VM

- Dado pessoal.
- Segredo (senhas reais, tokens, chaves privadas).
- Acesso à rede de casa.
- Ferramenta de ataque contra terceiros.

## 5. Como desfazer o lab

1. Desligar a VM.
2. Apagar o arquivo de disco dela.

Como o disco é um arquivo comum, o SSD e as partições do Dell não são afetados.

## 6. Próxima fatia

Instalar o KVM no Dell e criar a VM.
