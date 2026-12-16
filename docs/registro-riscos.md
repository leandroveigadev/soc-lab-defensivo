# Registro de riscos

Registro de riscos do próprio laboratório. Os controles citados da ISO/IEC 27001:2022
(Anexo A) e do NIST CSF 2.0 servem como **referência de organização**; não indicam
certificação nem conformidade auditada.

## Escalas

| Nível | Probabilidade                          | Impacto                                              |
|-------|----------------------------------------|------------------------------------------------------|
| Baixa | Improvável no uso normal do laboratório | Incômodo, corrigível em minutos sem efeito externo   |
| Média | Pode ocorrer por descuido               | Retrabalho relevante ou exposição limitada           |
| Alta  | Provável sem controle ativo             | Dano a terceiros, exposição de segredo ou de dado pessoal, perda do trabalho |

**Tratamento:** Mitigar, Evitar, Transferir ou Aceitar.

## Riscos

| ID   | Risco | Probabilidade | Impacto | Tratamento | Controles ISO/IEC 27001:2022 | NIST CSF 2.0 | Estado |
|------|-------|---------------|---------|------------|------------------------------|--------------|--------|
| R-01 | Segredo (senha, token, chave privada, `.env`) publicado no GitHub | Média | Alta | Mitigar: `.gitignore` para `.env`, `*.key`, `*.pem`; CI barra esses arquivos; revogar e trocar qualquer segredo exposto (não basta apagar o commit) | A.5.17, A.8.4, A.8.12 | PR.AA-01, PR.DS-01 | Parcial: `.gitignore` e CI existem; varredura de conteúdo de segredos ainda não |
| R-02 | Teste ou varredura atingir sistema de terceiro (IP, domínio ou rede fora do laboratório) | Baixa | Alta | Evitar: rede virtual isolada sem rota externa durante testes; alvos apenas VMs próprias; regra "Nunca contra terceiros" no README e verificada no CI | A.5.31, A.8.20, A.8.22 | GV.OC-03, PR.IR-01 | Parcial: regra documentada; isolamento de rede ainda planejado |
| R-03 | Ferramenta ou sistema do laboratório desatualizado, com vulnerabilidade conhecida | Média | Média | Mitigar: inventário com versões; atualização periódica das VMs e ferramentas; baixar apenas de fonte oficial | A.5.9, A.8.8, A.8.19 | ID.AM-02, ID.RA-01, PR.PS-02 | Planejado |
| R-04 | Dado pessoal real aparecer em log, captura ou exemplo versionado | Baixa | Alta | Evitar: usar apenas dados sintéticos; revisar logs antes de versionar; mascarar quando necessário | A.5.34, A.8.11, A.8.15 | GV.OC-03, PR.DS-01 | Parcial: regra "Sem dado real" documentada; revisão ainda manual |
| R-05 | Perda, roubo ou falha do notebook que hospeda o laboratório | Baixa | Média | Mitigar: criptografia de disco; repositório remoto como cópia da documentação; backup das VMs com teste de restauração | A.7.9, A.8.1, A.8.13 | PR.DS-01, PR.DS-11, RC.RP-03 | Planejado |

## Revisão

- Revisar este registro a cada nova fatia do laboratório ou quando surgir risco novo.
- Antes de usar, conferir os identificadores de controle nos textos oficiais da
  ISO/IEC 27001:2022 e do NIST CSF 2.0.

| Data       | Alteração              |
|------------|------------------------|
| 2026-12-16 | Versão inicial (R-01 a R-05) |
