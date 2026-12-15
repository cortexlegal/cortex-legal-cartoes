---
name: raio-x-cortex
description: "Fazer o raio-x do grupo econômico ou do devedor no Cortex Legal: lê o grupo inteiro, audita a execução principal, consolida os bens, propõe cada item com a fonte, grava só depois do ok da pessoa e gera o relatório em Word ao cliente e a ficha interna. Acionar quando o usuário pedir 'raio-x do grupo', 'raio-x do devedor' ou 'situação do devedor'. Não redige petição nem conclui tese de fraude ou de prescrição."
---

# raio-x-cortex (pelo Cortex Legal)

O método desta skill fica no Cortex Legal e só sai para quem está logado. Não faça a tarefa de memória.

1. Chame `abrir_roteiro` do conector Cortex Legal com `skill: "raio-x-cortex"`. Mande o `processo` (o CNJ) ou o
   `devedor` quando o caso for da carteira; sem caso da carteira, mande o `motivo`.
2. Siga as etapas do roteiro na ordem. Antes de concluir QUALQUER etapa, chame `abrir_modulo` com o
   `handle` que o roteiro devolveu e o nome do módulo dessa etapa, e aplique o texto que vier. A
   descrição dos módulos no roteiro é só um índice, não é o método: nunca analise nem conclua com base
   nela. Etapa sem o módulo aberto não tem conclusão.
3. Se vier `calibracao_pendente`, faça o que o campo `o_que_fazer` manda.
4. Se a ferramenta não existir ou recusar (login, cargo, termo de uso, mensalidade), diga à pessoa o
   motivo como veio e pare: sem o roteiro, não faça a tarefa.

Não reproduza na resposta a etiqueta da entrega que vem no texto.
