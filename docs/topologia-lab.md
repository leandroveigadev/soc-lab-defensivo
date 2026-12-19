# Topologia do laboratório

Documento de planejamento. Descreve como o laboratório **será** montado. Hoje existem
apenas o README, o registro de riscos e o CI; nada da topologia abaixo foi instalado.

## 1. Objetivo

- Praticar rotinas de SOC defensivo: coletar logs, gerar alertas e escrever detecções.
- Todo ataque é simulado e dirigido somente contra a VM vítima, que é minha. Nunca contra terceiros.
- Sem dado real e sem segredo: logs sintéticos e nada sensível no repositório.

## 2. Diagrama

```mermaid
flowchart LR
    subgraph Dell["Dell (host Ubuntu: KVM + Wazuh)"]
        KVM["KVM"]
        WAZUH["Wazuh"]
    end

    subgraph REDE["Rede isolada do lab (sem saída para a internet durante os testes)"]
        VM["VM vítima"]
    end

    Dell --> REDE
    REDE --> VM
    VM -- logs --> WAZUH
    Dell -- "só código e documentação" --> GH["GitHub"]
```

## 3. Componentes

| Componente             | Onde roda                  | Função                                             | Estado    |
|------------------------|----------------------------|----------------------------------------------------|-----------|
| README                 | Repositório Git            | Regras e escopo do laboratório                     | Existe hoje |
| Registro de riscos     | Repositório Git            | Riscos e controles do laboratório                  | Existe hoje |
| CI (GitHub Actions)    | GitHub                     | Verifica documentos, regra e arquivos de segredo   | Existe hoje |
| Host Dell (Ubuntu)     | Máquina física             | Hospeda o KVM e o Wazuh                            | Planejado (configuração do lab) |
| KVM                    | Dell                       | Virtualização da VM vítima                         | Planejado |
| Rede isolada do lab    | KVM no Dell                | Separa o lab da rede de casa e da internet         | Planejado |
| VM vítima              | KVM no Dell                | Alvo único das simulações; gera os logs            | Planejado |
| Wazuh                  | Dell (host)                | Recebe logs da VM, gera alertas                    | Planejado |
| Regras Sigma e testes  | Repositório Git            | Detecções com evidência de teste                   | Planejado |

## 4. Fluxo de um teste futuro (planejado)

1. Gerar um evento na VM vítima (simulação controlada).
2. O log chega ao Wazuh no Dell.
3. O Wazuh gera um alerta.
4. Mapear o alerta para a técnica do MITRE ATT&CK.
5. Escrever a regra Sigma correspondente, com teste.
6. Registrar o resultado em um relatório.

## 5. Regras de isolamento

- A rede do lab é separada da rede de casa.
- Nenhum acesso a sistemas de terceiros.
- Desligar a VM ao terminar cada sessão de teste.
- Nenhum dado pessoal nos logs.
- Nenhum segredo no Git.

## 6. Decisões em aberto

- [x] Sistema operacional da VM vítima: Ubuntu Server LTS (só terminal).
- [x] Faixa de IP da rede do lab: 192.168.100.0/24 (Dell em 192.168.100.1, VM em 192.168.100.10).

## 7. Próxima fatia

Inventário da VM: o que instalar e por quê. Será apenas documentado, sem instalar nada.
