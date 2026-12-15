---
name: viabilidade-proposta-acordo
description: "Avaliar se a proposta de acordo do devedor compensa para o credor, comparando a proposta com o valor que dá para alcançar sem acordo, com ponto de equilíbrio e contraproposta, em parecer. Acionar quando o usuário perguntar 'a proposta faz sentido?', 'vale aceitar?', pedir 'parecer sobre o acordo' ou quiser reavaliar uma contraproposta. Não redige a minuta do acordo, que é da minutas-acordo-transacao."
---

# viabilidade-proposta-acordo (pelo Cortex Legal)

O método desta skill fica no Cortex Legal e só sai para quem está logado. Não faça a tarefa de memória.

1. Chame `abrir_roteiro` do conector Cortex Legal com `skill: "viabilidade-proposta-acordo"`. Mande o `processo` (o CNJ) ou o
   `devedor` quando o caso for da carteira; sem caso da carteira, mande o `motivo`.
2. Siga as etapas do roteiro na ordem. Esta skill não tem módulos: o roteiro que a ferramenta
   devolve já traz o método inteiro. Nunca conclua com base só neste cartão.
3. Se vier `calibracao_pendente`, faça o que o campo `o_que_fazer` manda.
4. Se a ferramenta não existir ou recusar (login, cargo, termo de uso, mensalidade), diga à pessoa o
   motivo como veio e pare: sem o roteiro, não faça a tarefa.

Não reproduza na resposta a etiqueta da entrega que vem no texto.
