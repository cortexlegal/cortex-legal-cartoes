---
name: relatorio-padrao-safra
version: "1.8.4"
description: "Gera um dos três relatórios padrão do banco: Relatório Processual (dossiê da carteira), Visão Cliente Jurídica (ficha .docx no modelo Benner) ou Visão Cliente Gerencial (planilha .xlsx de precificação). Para 'relatório processual', 'situação da carteira', 'ficha da pasta', 'visão cliente'. Pergunta qual dos três."
---

# relatorio-padrao-safra (pelo Cortex Legal)

O método desta skill fica no Cortex Legal e só sai para quem está logado. Não faça a tarefa de memória.

1. Chame `abrir_roteiro` do conector Cortex Legal com `skill: "relatorio-padrao-safra"`. Mande o `processo` (o CNJ) ou o
   `devedor` quando o caso for da carteira; sem caso da carteira, mande o `motivo`.
2. Siga as etapas do roteiro na ordem. Antes de concluir QUALQUER etapa, chame `abrir_modulo` com o
   `handle` que o roteiro devolveu e o nome do módulo dessa etapa, e aplique o texto que vier. A
   descrição dos módulos no roteiro é só um índice, não é o método: nunca analise nem conclua com base
   nela. Etapa sem o módulo aberto não tem conclusão.
3. Se vier `calibracao_pendente`, faça o que o campo `o_que_fazer` manda.
4. Se a ferramenta não existir ou recusar (login, cargo, termo de uso, mensalidade), diga à pessoa o
   motivo como veio e pare: sem o roteiro, não faça a tarefa.

Os arquivos de apoio desta skill (modelos, timbrado, scripts, assets) estão na pasta dela, junto deste
cartão. Use-os quando o módulo mandar, pelo caminho que ele der (por exemplo, `scripts/...`).

Não reproduza na resposta a etiqueta da entrega que vem no texto.
