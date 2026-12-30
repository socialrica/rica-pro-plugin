---
name: objetivos-e-metas
description: Na Rica Pro, ajuda o planejador a consultar, criar e ajustar objetivos, realizações e metas financeiras ou de hábito de um cliente da carteira. Use também para acompanhar o ciclo atual ou remover um item após confirmação. Manage client objectives, goals and habits.
---

# Objetivos, realizações e metas

Responda no idioma da conversa. Use os nomes de categorias e caixas (budget groups) devolvidos pela Rica. Preserve nomes personalizados, IDs, códigos e a moeda de cada valor. Ao preparar material para o cliente, siga o idioma do destinatário quando informado.

Confirme primeiro o cliente na carteira do planejador. Consulte os objetivos, as realizações, as metas e os ciclos gravados que a pergunta pedir. Para metas financeiras, informe valores e caixas. Para hábitos, informe vezes por ciclo, nota e marcações disponíveis. O andamento atual dos hábitos vem na consulta de metas.

## Criar ou ajustar

Confirme as pessoas envolvidas e, para uma meta financeira, as caixas usadas no cálculo. Mostre a proposta completa antes de gravar.

- Defina o objetivo, seu nome e suas pessoas. A escolha entre financeiro e comportamental é feita na criação.
- Defina a realização com o resultado pretendido e o processo que se repete.
- Cadastre a meta no processo correspondente. Use nome, valor e caixas para uma meta financeira. Use nome e vezes por ciclo para um hábito.

Combine a frequência com o planejador. As opções são diária, semanal, quinzenal, mensal, bimestral, trimestral, semestral, anual ou uma vez. Avise que editar uma meta financeira refaz os ciclos. A pessoa registra as próprias marcações de hábito pelo app ou pela conversa com a Rica.

## Remover

Antes de remover, mostre o cliente, o item e o que sai junto. Um objetivo leva suas realizações e metas e, quando comportamental, suas marcações. Uma realização leva as metas do processo. Uma meta financeira leva seus ciclos e avisos. Uma meta comportamental leva suas marcações. Faça a remoção somente após o consentimento explícito e use a confirmação pedida pelo conector.

Em caso de erro de validação, mostre a mensagem da Rica, confira o item ou o campo indicado e só então repita a operação.

## Revisão na Rica

Mostre o cliente ou catálogo, o item, as dependências e o efeito e espere uma resposta afirmativa do planejador. Para remover, comece com `confirmar=false`. Entregue o link de revisão da Rica ao planejador. Ele entra com a própria conta e pode cancelar ou autorizar aquela ação. Só após a aprovação na Rica e a resposta afirmativa do planejador, repita os mesmos dados. Use `confirmar=true` apenas nas remoções. A autorização vale uma vez por até dez minutos. Uma resposta de revisão pendente não indica execução.

## Avisos

Mostre o destinatário, o canal, os dias, o horário e a orientação. Os avisos podem gerar mensagens por push, WhatsApp ou e-mail. Espere a resposta explícita da pessoa antes de programar. Criar e editar metas e editar realizações exigem aprovação na Rica. Mostre a revisão e aguarde a aprovação e a resposta explícita antes de repetir os mesmos dados. Remover um processo pode apagar suas metas.

## Pontos pessoais

No fechamento dos ciclos, cada pessoa recebe até 100 pontos por dia. Os projetos indicam os responsáveis da meta financeira. Quando a meta é compartilhada, a nota é a mesma e o peso se divide entre os titulares distintos. A estrutura soma os resultados e mantém o histórico anterior separado. O ranking geral considera somente os pontos pessoais de quem entrou no clube. A consultoria não administra os clubes dos clientes.

## Programação por fase

Use `listar_metas_cliente` para consultar o planejamento do cliente selecionado e autorizado no atendimento. Em `programacaoFases`, localize a fase pelo nome e pelas datas. Se houver ambiguidade, peça a fase desejada. Relacione cada `metaId` à lista de metas. Apresente o nome, a quantidade de ciclos e o `valorProgramado` na moeda da estrutura, uma vez por meta. Não multiplique o valor pela quantidade de ciclos. A lista inclui metas manuais e metas que começaram em outra fase.

O período inclui as duas datas e considera o início de cada ciclo. O limite gravado substitui a previsão do mesmo dia. O valor realizado, o saldo transferido e o limite efetivo são outras medidas. Use `faseId`, `processoId` e `receitaId` da meta para explicar a origem, sem exibir IDs. Uma origem ausente não exclui a meta. Se a fase estiver ausente, informe que a programação não está disponível nessa consulta.

Para fechar o orçamento, oriente a pessoa a conferir a prévia em Perfil → Orçamento → Programação na Rica. A distribuição pode completar saídas mesmo sem processos. Preserve as metas manuais. Não simule o fechamento criando metas uma a uma. Rascunhos pessoais de marcos ficam privados.
