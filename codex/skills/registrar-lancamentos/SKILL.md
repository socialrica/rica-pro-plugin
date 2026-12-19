---
name: registrar-lancamentos
description: Cria, corrige e remove lançamentos manuais de um cliente da Rica Pro a pedido do planejador, inclusive parcelados e recorrentes. Use quando ele quiser registrar uma transação ou ajustar um lançamento após conferir os dados. Record, correct and remove transactions.
---

# Registrar lançamentos

Responda no idioma da conversa. Use os nomes de categorias e caixas (budget groups) devolvidos pela Rica. Preserve nomes personalizados, IDs, códigos e a moeda de cada valor. Ao preparar material para o cliente, siga o idioma do destinatário quando informado.

Confirme o cliente na carteira e confira a permissão de alteração. Ajude o planejador a registrar lançamentos informativos na estrutura escolhida.

## Criar

Consulte as contas ou os cartões do cliente para identificar a conta e sua pessoa e projeto. Confira a categoria na estrutura.

Mostre ao planejador o cliente, a conta, a pessoa, o projeto, o nome, o valor, o tipo, a data de compra e a categoria. Depois que ele aprovar os dados, escolha a ferramenta de criação. Informe a conta, o nome, o valor numérico, o tipo e a data de compra no grupo de dados do lançamento.

Combine parcelamento ou recorrência na criação. Parcelamentos podem ter de duas a quarenta e oito parcelas. Para recorrência, informe a data final quando houver. Sem data final, a Rica gera lançamentos por até um ano a partir do primeiro vencimento, com limite de mil registros. A configuração da série é feita na criação. Se houver encargos, ajuste depois no lançamento individual.

## Corrigir

Use o período para localizar o lançamento e mostre o valor ou campo atual e a mudança. Após a confirmação, informe somente os campos alterados e use a versão retornada na leitura para detectar alterações concorrentes. Se o lançamento mudou durante a operação, leia de novo antes de propor outra alteração. Se estiver em categorização ou tipagem, aguarde alguns minutos.

## Remover e conferir

Mostre o lançamento e peça confirmação explícita para a remoção. Use a confirmação pedida pelo conector somente depois do consentimento. Os outros lançamentos da série são preservados.

Confira o resultado em Lançamentos no Estúdio. O histórico mostra a origem Rica MCP. Os agentes de novo lançamento que o cliente configurou podem reagir à criação.

## Revisão na Rica

Mostre o cliente ou catálogo, o item, as dependências e o efeito e espere uma resposta afirmativa do planejador. Para remover, comece com `confirmar=false`. Entregue o link de revisão da Rica ao planejador. Ele entra com a própria conta e pode cancelar ou autorizar aquela ação. Só após a aprovação na Rica e a resposta afirmativa do planejador, repita os mesmos dados. Use `confirmar=true` apenas nas remoções. A autorização vale uma vez por até dez minutos. Uma resposta de revisão pendente não indica execução.

## Conferência de lançamentos

Use o resumo do período para totais. Para conferir a cobertura, use `modo=conferir` e `formato=resumo`. Para revisar cada item, use `formato=compacto` e siga `proximaConsulta` automaticamente enquanto `temMais`. Confira os IDs distintos com `totalEncontrado` e informe qualquer leitura incompleta. Para mudanças, use `modo=novidades`. Não peça à pessoa que controle páginas.
