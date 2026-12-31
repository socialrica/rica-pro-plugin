# Rica Pro

A Social Rica mantém o plugin Rica Pro para consultores e planejadores financeiros adultos. Consulte e atualize a carteira da consultoria na Rica, incluindo estruturas de clientes, fluxo de caixa, patrimônio, objetivos, metas e lançamentos.

As análises apresentam informações da Rica. A avaliação profissional, as recomendações de produtos e as decisões para cada cliente cabem ao planejador.

Para usar a Rica Pro, é preciso ter uma assinatura ativa. Cada profissional entra com a própria conta e vê só os clientes da sua carteira.

## Conferir lançamentos

> Confira todos os lançamentos da Família Costa de setembro a dezembro.

A Rica calcula os totais do período e orienta o assistente a buscar os detalhes restantes automaticamente. Se a leitura parar, o assistente deve informar o que ficou pendente. Depois, peça “O que mudou desde a última conferência desse período?”. A comparação usa os mesmos filtros no mesmo aplicativo por até 90 dias.

## O que vem no plugin

- **Conector Rica Pro** com as consultas e alterações da carteira autorizadas para o planejador.
- **Skills** com os roteiros do planejador:
  - `agentes` — Consulte agentes da consultoria ou de um cliente e prepare uma simulação para o cliente escolhido.
  - `primeiros-passos`: conectar, conferir o acesso e resolver erros;
  - `preparar-atendimento`: pauta, consultas durante a reunião e resumo depois;
  - `revisar-carteira`: prioridades da semana, pipeline, atendimentos e Office;
  - `diagnostico-financeiro`: estrutura, gastos, patrimônio e previdência cadastrada;
  - `registrar-lancamentos`: criar, corrigir e remover lançamentos, parcelados e recorrentes;
  - `objetivos-e-metas`: objetivos, realizações e metas, financeiros ou de hábito;
  - `organizar-taxonomia`: categorias, conceitos, caixas e templates.

## Como o acesso funciona

Selecione Rica Pro nas conexões do aplicativo e entre na página de autenticação da Rica por OAuth com PKCE. A senha permanece com a Rica. A permissão de consulta permite ler os dados autorizados. A de alteração permite gravar mudanças no planejamento.

Para cortar o acesso, remova ou desconecte a Rica Pro no aplicativo.

## O que o plugin envia e recebe

O plugin usa o conector remoto da Social Rica Ltda. Os roteiros descrevem as ferramentas desse conector e os campos que elas recebem ou devolvem. O plugin não instala programas nem executa comandos locais. A cada consulta ou alteração autorizada, o aplicativo envia ao conector os dados necessários para atender ao pedido. As respostas podem trazer dados financeiros dos clientes da carteira para a conversa, com e-mails mascarados. Tokens bancários, documentos completos e dados de pagamento ficam fora dessas respostas. O aplicativo de IA aplica suas próprias regras à conversa.

## Alterações e mensagens

Os lançamentos são registros de planejamento. A criação pode acionar agentes configurados pelo cliente. Chamadas de criação e edição em geral gravam imediatamente, incluindo a Tag Rica do planejador, o Rica Confere, a reserva de emergência e o catálogo da consultoria. Mostre o destino e o efeito antes de pedir autorização.

É possível excluir lançamentos, objetivos, realizações, metas, categorias, conceitos, caixas e templates. Essas exclusões exigem revisão na Rica. Editar uma realização também exige revisão, pois retirar o processo pode apagar metas vinculadas. Criar ou editar metas passa pela mesma revisão e pode programar avisos por push, WhatsApp ou e-mail ao cliente. Não há envio livre de mensagens pelo conector.

Mostre o cliente ou catálogo, o item, as dependências e o efeito e espere uma resposta afirmativa do planejador. Para remover, comece com `confirmar=false`. Apresente ao planejador somente o link de revisão que a Rica devolver para aquela ação. O planejador entra com a própria conta e escolhe se autoriza ou cancela o pedido. Só após a aprovação na Rica e a resposta afirmativa do planejador, repita os mesmos dados. Use `confirmar=true` apenas nas remoções. A autorização vale uma vez por até dez minutos. Uma resposta de revisão pendente não indica execução.

## Relatórios Serasa já emitidos

Com autorização para consultar a pessoa, use `listar_serasa_cliente` para localizar relatórios existentes e `obter_serasa_cliente` para ler os detalhes. Confira a pessoa e a data antes de comparar os resultados. Se não houver relatório, informe isso. Não use os dados para decidir crédito ou elegibilidade.

Na Rica Pro, o conector só permite consultar relatórios Serasa já emitidos. Se pedirem um novo relatório, explique que o pedido é feito no Estúdio. Não prepare propostas, não encaminhe para pagamento e não solicite CPF, cartão, senha ou código na conversa.

## Agentes

Consulte agentes da consultoria ou de um cliente e prepare uma simulação para o cliente escolhido. A prévia, quando disponível, não envia mensagens nem altera dados. Para criar, editar ou ativar o agente, confirme o plano na Central da Rica. Se a ferramenta estiver indisponível, peça o texto para levar à Central.

## Experimente na conversa

- Simule para Marina da Família Costa um agente que pergunte pelo WhatsApp o que ela comprou quando aparecer Pix no nome do lançamento e reavalie a categoria com a resposta.
- Quais clientes estão na minha carteira de consultoria?
- Prepare a pauta da reunião com a Família Costa para este mês, sem alterar nada.
- Compare os gastos da Família Costa com restaurantes nos últimos três meses.

## Licença

Os arquivos deste plugin são distribuídos sob a licença MIT. O serviço Rica Pro e a marca Rica não estão cobertos por ela.

## Programação por fase

A ferramenta `listar_metas_cliente` consulta o planejamento do cliente selecionado e autorizado no atendimento. Em `programacaoFases`, localize a fase pelo nome e pelas datas. Se houver ambiguidade, peça a fase desejada. Relacione cada `metaId` à lista de metas. Apresente o nome, a quantidade de ciclos e o `valorProgramado` na moeda da estrutura, uma vez por meta. Não multiplique o valor pela quantidade de ciclos. A lista inclui metas manuais e metas que começaram em outra fase.

O período inclui as duas datas e considera o início de cada ciclo. Quando há um limite gravado para uma data, ele substitui a previsão daquela data. O valor realizado, o saldo transferido e o limite efetivo são outras medidas. Explique a origem de cada meta pelo nome, sem expor identificadores. Use os campos da meta somente para localizar as referências correspondentes.

- `faseId` identifica a fase de origem.
- `processoId` indica o processo associado à meta.
- `receitaId` identifica a receita, quando houver.

Mantenha a meta na lista mesmo quando faltar uma referência. Se a fase consultada estiver ausente, informe que a programação não está disponível nessa consulta.

Para fechar o orçamento, oriente a pessoa a conferir a prévia em Perfil → Orçamento → Programação na Rica. A distribuição pode completar saídas mesmo sem processos. Preserve as metas manuais. Não simule o fechamento criando metas uma a uma. Rascunhos pessoais de marcos ficam privados.
