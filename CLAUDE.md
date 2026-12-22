# CLAUDE.md

Regras de trabalho deste repositório.

## Branch e Pull Request

- Todo trabalho sai de uma branch nova, criada a partir da `main` atualizada.
- Toda mudança entra por Pull Request, com título simples e direto.
- Commits só no nome de quem contribui, sem linha de coautoria.
- O merge só acontece depois da revisão e aprovação do responsável.

## Testes

- Todo teste roda na rede isolada do lab, sem rota para a internet nem para a rede local.
- Ataque simulado só contra a VM do próprio lab.
- O gerente do Wazuh tem início manual.
- Só registro o que foi executado e comprovado.

## Segurança

- Nenhum segredo no repositório: senha, token, chave, `.env`, `.key`, `.pem`.
- Nenhum dado real, pessoal ou de outra organização. Logs e eventos são sintéticos.
- Só ferramentas gratuitas e de código aberto, baixadas de fonte oficial.

## Documentação

- Texto simples e direto, em primeira pessoa.
- Sem detalhe, número ou resultado inventado.
- Títulos de documento, commit e Pull Request seguem o mesmo estilo.
