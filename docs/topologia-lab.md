# Topologia do laboratório

Aqui eu descrevo como o laboratório está montado. O KVM, a rede isolada, a VM vítima
e o Wazuh já estão instalados e provados, o último em 22/12/2026. O que ainda é plano são
as regras Sigma e os testes delas.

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
| Host Dell (Ubuntu)     | Máquina física             | Hospeda o KVM e o Wazuh                            | Existe hoje |
| KVM                    | Dell                       | Virtualização da VM vítima                         | Instalado e provado (19/12/2026) |
| Rede isolada do lab    | KVM no Dell                | Separa o lab da rede de casa e da internet         | Aplicada e provada (19/12/2026) |
| VM vítima              | KVM no Dell                | Alvo único das simulações; gera os logs            | Instalada e provada (19/12/2026) |
| Wazuh                  | Dell (host)                | Recebe logs da VM, gera alertas                    | Instalado e provado (22/12/2026): gerente 4.14.12 e agente ID 001 |
| Regras Sigma e testes  | Repositório Git            | Detecções com evidência de teste                   | Planejado |

## 4. Fluxo de um teste

1. Gerar um evento na VM vítima (simulação controlada).
2. O log chega ao Wazuh no Dell.
3. O Wazuh gera um alerta.
4. Mapear o alerta para a técnica do MITRE ATT&CK.
5. Escrever a regra Sigma correspondente, com teste.
6. Registrar o resultado em um relatório.

Os passos 1 a 4 eu já fiz no primeiro teste, com três logins SSH errados na VM. O Wazuh
alertou com as regras 5760 e 2502, que eu mapeei para o T1110.001
([wazuh-primeiro-teste.md](wazuh-primeiro-teste.md)). Os passos 5 e 6 ainda faltam.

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

Guardar a evidência do primeiro teste e escrever minha primeira regra Sigma, com teste.
