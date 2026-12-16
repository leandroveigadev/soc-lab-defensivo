# SOC Lab Defensivo

Laboratório pessoal de estudo em segurança defensiva (SOC / blue team): detecção,
monitoramento, resposta a incidentes e gestão de riscos, tudo em ambiente isolado.

> **Aviso:** este é um projeto de estudo. A organização da documentação usa a
> ISO/IEC 27001 e o NIST CSF 2.0 como **referência**. O laboratório **não é
> certificado**, não foi auditado e não declara conformidade com nenhuma norma.

## Regras do laboratório

1. **Ambiente isolado.** Todo teste roda em rede virtual isolada (host-only / rede
   interna do hipervisor), sem rota para a internet ou para a rede doméstica durante
   simulações de ataque.
2. **Ataque simulado apenas contra máquina virtual própria.** Os alvos são VMs
   criadas e controladas por mim, dentro do próprio laboratório.
3. **Nunca contra terceiros.** Nenhum teste, varredura ou exploração é direcionado
   a sistemas, redes, domínios ou IPs de outras pessoas ou organizações — nem
   "só para ver se responde".
4. **Sem dado real.** Logs, usuários e eventos usados aqui são sintéticos. Nenhum
   dado pessoal ou corporativo real entra no repositório.
5. **Sem segredo no repositório.** Senhas, tokens, chaves privadas e arquivos
   `.env`, `.key` e `.pem` não são versionados (ver [.gitignore](.gitignore) e a
   verificação de CI).
6. **Objetivo defensivo.** Qualquer simulação de ataque existe para gerar
   telemetria e treinar detecção e resposta, não para desenvolver capacidade ofensiva.

## Objetivo

Praticar rotinas de um SOC em pequena escala:

- coletar e analisar logs de máquinas do laboratório;
- escrever e testar regras de detecção;
- documentar resposta a incidentes simulados;
- manter registro de riscos e controles do próprio laboratório.

## Organização da documentação

A pasta `docs/` segue, como referência, a estrutura de gestão da ISO/IEC 27001
(riscos, controles, melhoria contínua) e as funções do NIST CSF 2.0:

| Função NIST CSF 2.0 | Uso neste laboratório                          | Documento                                         |
|---------------------|------------------------------------------------|---------------------------------------------------|
| Govern (GV)         | Regras, escopo e riscos do laboratório         | este README, [docs/registro-riscos.md](docs/registro-riscos.md) |
| Identify (ID)       | Inventário de ativos do laboratório            | *planejado*                                       |
| Protect (PR)        | Isolamento de rede, proteção de segredos       | *planejado*                                       |
| Detect (DE)         | Coleta de logs e regras de detecção            | *planejado*                                       |
| Respond (RS)        | Playbooks de resposta a incidentes simulados   | *planejado*                                       |
| Recover (RC)        | Backup e restauração das VMs                   | *planejado*                                       |

## Estado atual

O que **existe** hoje no repositório:

- [x] README com regras e escopo do laboratório
- [x] `.gitignore` bloqueando `.env`, `*.key`, `*.pem` e `__pycache__/`
- [x] Registro de riscos inicial ([docs/registro-riscos.md](docs/registro-riscos.md))
- [x] CI no GitHub Actions ([.github/workflows/ci.yml](.github/workflows/ci.yml)) que
      verifica documentos obrigatórios, a regra "Nunca contra terceiros" e bloqueia
      arquivos de segredo versionados

O que é **plano** (ainda não existe):

- [ ] Topologia da rede isolada documentada
- [ ] Inventário de ativos (VMs, sistemas, versões)
- [ ] VM alvo e VM de monitoramento configuradas
- [ ] Coleta centralizada de logs (ferramenta a definir)
- [ ] Primeiras regras de detecção, com evidência de teste
- [ ] Playbook de resposta a incidente simulado
- [ ] Procedimento de backup e restauração do laboratório

## Licença

A definir.
