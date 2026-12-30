---
name: diagnostico-financeiro
description: Confere lançamentos de um período e identifica mudanças desde a última conferência. Na Rica Pro, ajuda o consultor a preparar o diagnóstico financeiro de cada cliente. Use para analisar fluxo de caixa, gastos, patrimônio, projeções e proteção de renda com dados cadastrados. Review a client’s finances, cash flow, savings and objectives.
---

# Diagnóstico financeiro do cliente

Responda no idioma da conversa. Use os nomes de categorias e caixas (budget groups) devolvidos pela Rica. Preserve nomes personalizados, IDs, códigos e a moeda de cada valor. Ao preparar material para o cliente, siga o idioma do destinatário quando informado.

Confirme o cliente na lista da carteira antes de consultar a estrutura. Use o resumo da sessão e as listas de pessoas, projetos, contas e cartões para entender a quem pertencem os dados.

## Fluxo e gastos

Consulte as análises de fluxo de caixa, categorização e distribuição. Mostre entradas e saídas por mês, principais categorias e saldo líquido por caixa. Separe o saldo do volume bruto movimentado. Entradas, investimentos e provisões somam ao saldo. Saídas descontam. Itens circulares e excluídos ficam fora.

Para consultar o período, use a ferramenta `listar_lancamentos_cliente` do conector da Rica Pro. Confira os três campos antes da consulta.

- Em `clienteUsuarioId` informe o identificador do cliente confirmado na carteira.
- Em `dataInicio` informe a data inicial do período solicitado.
- Em `dataFim` informe a data final do mesmo período.

Filtre por conta, pessoa, projeto, categoria ou `semCategoria` conforme o pedido. Para totais, use `formato=resumo` e, se útil, `agruparPor`. Use o resumo integral uma única vez, mantendo moedas separadas.

Para conferir a cobertura do período, use `modo=conferir` e `formato=resumo`. O servidor processa todos os registros e guarda a referência. Diferencie essa contagem da revisão individual.

Para revisar os itens um a um, use `modo=conferir` e `formato=compacto`, sem escolher um limite. Enquanto `temMais`, chame a mesma ferramenta com os argumentos de `proximaConsulta`, que já incluem a `continuacao`. Se os dados mudarem, descarte as páginas e reinicie. Só declare a leitura integral depois de contar tantos IDs distintos quanto `totalEncontrado`. Se a leitura parar ou faltar algum item, informe quantos foram lidos e quantos faltam. Resolva a paginação internamente, sem pedir ajuda à pessoa ou mostrar nomes técnicos.

Para saber o que mudou, use `modo=novidades` com os mesmos filtros da conferência anterior ou informe `desde` para buscar eventos a partir de uma data específica. Separe importações, criações, alterações e mudanças de visibilidade. Se faltar uma referência, explique isso. A cobertura se refere ao que a Rica recebeu e pode mostrar. Não garanta que o banco enviou tudo.

## Patrimônio e proteção de renda

Consulte o patrimônio consolidado, a lista de eventos e o perfil do cliente com suas projeções. Diferencie bens, dívidas, investimentos, acontecimentos previstos e posições importadas do Open Finance ou da B3.

Consulte as análises de previdência já cadastradas e indique onde o planejador pode encontrá-las no Estúdio. Use esses resultados para descrever a proteção de renda disponível.

## Entrega

Separe dados da Rica, pontos de atenção e perguntas para o cliente. Cite a origem dos números e informe quais dados faltaram. O planejador faz as recomendações de produtos e toma as decisões previdenciárias.
