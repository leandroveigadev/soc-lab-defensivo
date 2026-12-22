# Wazuh e o primeiro teste de detecção

Feito e provado em 22/12/2026. Aqui eu registro o que instalei e o que o Wazuh
detectou no meu primeiro teste controlado.

## 1. Gerente do Wazuh no meu notebook

- Instalei o gerente do Wazuh **4.14.12** no meu notebook, fora da VM.
- Deixei o início **manual**. Ele não liga sozinho com o sistema. Eu ligo quando
  vou usar o lab e desligo quando termino.

## 2. Agente na VM vítima

A VM vítima não tem internet, então não dava para baixar o agente de dentro dela.
Baixei o pacote oficial no notebook e levei para a VM por cópia segura (`scp`),
pela rede isolada. Depois instalei o pacote lá dentro.

Resultado: o agente está **ativo**, com **ID 001**, e conversa com o gerente.

## 3. O teste

- Fiz **três tentativas de login SSH com senha errada** na VM vítima.
- Só na minha VM, dentro da rede isolada. Nada saiu do lab e nada foi
  direcionado a sistema de outra pessoa.
- Nenhuma senha, certa ou errada, está registrada aqui.

## 4. O que o Wazuh detectou

| Regra | Nível | O que significa |
|-------|-------|-----------------|
| 5760  | 5     | Falha de autenticação SSH |
| 2502  | 10    | Senha errada mais de uma vez (várias falhas seguidas) |

A 5760 dispara a cada tentativa errada. A 2502 sobe o nível para 10 porque o
Wazuh viu falhas repetidas e passou a tratar como algo mais sério do que um
erro de digitação.

## 5. Mapeamento no MITRE ATT&CK: T1110.001

**T1110.001 – Brute Force: Password Guessing** (adivinhação de senha).

Por que é esse enquadramento, em linguagem simples:

- Quem faz esse ataque tenta entrar numa conta chutando senhas, uma depois da outra,
  até acertar. É exatamente o padrão do meu teste: várias tentativas seguidas,
  na mesma conta, com senha errada.
- É **adivinhação** (`.001`) e não outro tipo de força bruta, porque o que muda
  de uma tentativa para outra é o palpite de senha. Não estou quebrando uma senha
  que já tenho guardada em algum lugar (isso seria outra subtécnica), e não estou
  testando a mesma senha em várias contas.
- A regra 2502 é a parte que importa: uma falha isolada pode ser engano meu, mas
  falhas repetidas formam o rastro típico de quem está adivinhando.

Foram só três tentativas, feitas por mim, para gerar o rastro. Isso não é um
ataque de verdade. É o teste de que o Wazuh reconhece esse comportamento.

## 6. O que ainda falta

- Guardar a evidência do teste (trechos dos alertas) no repositório, sem dado real.
- Escrever uma regra de detecção minha, além das que já vêm no Wazuh.
- Um playbook de resposta para esse tipo de alerta.
