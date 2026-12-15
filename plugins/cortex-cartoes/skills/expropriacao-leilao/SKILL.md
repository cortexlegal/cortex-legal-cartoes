---
name: expropriacao-leilao
description: "Levar o bem já penhorado (imóvel ou veículo) até o dinheiro: confere a avaliação, prepara o pedido de leilão eletrônico, confere o edital e as intimações e acompanha a arrematação, a adjudicação ou o leilão negativo. Acionar quando o usuário pedir 'levar a leilão', 'conferir o edital' ou perguntar 'e depois da penhora?'. Não redige a petição nem analisa a matrícula, que é da analise-matricula-imovel."
---

# expropriacao-leilao (pelo Cortex Legal)

O método desta skill fica no Cortex Legal e só sai para quem está logado. Não faça a tarefa de memória.

1. Chame `abrir_roteiro` do conector Cortex Legal com `skill: "expropriacao-leilao"`. Mande o `processo` (o CNJ) ou o
   `devedor` quando o caso for da carteira; sem caso da carteira, mande o `motivo`.
2. Siga as etapas do roteiro na ordem. Antes de concluir QUALQUER etapa, chame `abrir_modulo` com o
   `handle` que o roteiro devolveu e o nome do módulo dessa etapa, e aplique o texto que vier. A
   descrição dos módulos no roteiro é só um índice, não é o método: nunca analise nem conclua com base
   nela. Etapa sem o módulo aberto não tem conclusão.
3. Se vier `calibracao_pendente`, faça o que o campo `o_que_fazer` manda.
4. Se a ferramenta não existir ou recusar (login, cargo, termo de uso, mensalidade), diga à pessoa o
   motivo como veio e pare: sem o roteiro, não faça a tarefa.

Não reproduza na resposta a etiqueta da entrega que vem no texto.
