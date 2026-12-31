---
name: agentes
description: Na Rica Pro, consulte os agentes da consultoria ou de um cliente e simule uma rotina para as pessoas desse cliente. Use quando pedirem um agente, uma automação recorrente, uma pergunta por WhatsApp após um Pix ou ajuda para criar, editar ou ativar uma rotina na Central da Rica.
---

# Agentes no chat da Rica

Responda no idioma da conversa. Trate a simulação como uma prévia. Mesmo com autorização por mensagem, o plugin não cria, edita, pausa nem ativa agentes. Nunca execute os passos da rotina para demonstrá-la.

## Conferir o contexto

Para consultar os agentes da própria consultoria, use apenas `listar_agentes_consultoria` sem argumentos. Para os de um cliente, selecione a estrutura em `listar_clientes` e use `listar_agentes_cliente` com o `clienteUsuarioId` retornado. Diferencie os dois contextos e mostre apenas o que foi solicitado.

Para simular, confirme um único cliente da carteira do planejador em `listar_clientes`. Resolva homônimos antes de prosseguir. Use esse mesmo `clienteUsuarioId` em `listar_pessoas_cliente` e em `montar_agente_cliente`. Ao trocar de cliente, descarte as seleções anteriores. Nunca combine pessoas de famílias diferentes.

Se `montar_agente_cliente` estiver ausente ou o acesso for recusado, explique que a prévia não está disponível nesta sessão. Ofereça o pedido em texto para a Central, sem identificadores nem dados de outras pessoas. Não apresente o texto como simulação executada. Não solicite credenciais ou novas permissões.

## Preparar a prévia

Confirme quem participa, o evento ou horário, filtros, canal, ações na ordem desejada, prazo de resposta e o que fazer se faltar uma resposta. Pergunte só o que faltar. Se uma operação ou condição não puder ser expressa, explique o limite e preserve o pedido original.

Chame `montar_agente_cliente` com o `clienteUsuarioId` selecionado, `pessoaIds` contendo apenas os IDs confirmados da estrutura e `plano` completo. Siga os campos e as opções do esquema.

- Use `pendencia` vazio, um `nome` curto e `orientacao` para contexto e tom. Mantenha os destinatários fora do texto das ações.
- Em `acontecimentos`, use de um a oito eventos alternativos. Para `NOVO_LANCAMENTO`, inclua as origens `RICA` e `OPEN_FINANCE`, salvo restrição expressa. Todos os `grupos` precisam combinar. Cada grupo tem `modo` (todas, qualquer ou nenhuma) e `condicoes`. Para Pix no nome, use `campo` nome, `operador` contains e Pix como item de `valores`. Separe alternativas em itens. Use ponto decimal nos valores monetários em texto.
- Para `AGENDA`, use `frequencia` DIARIA, SEMANAL ou MENSAL e `horario` em HH:mm de São Paulo. Na agenda semanal, o campo `dia` vai de zero para domingo a seis para sábado. Na mensal, informe o número do dia do mês, de 1 a 31, nesse campo. Preencha campos sem uso com texto vazio, zero ou lista vazia conforme o tipo.
- Em `passos`, use de uma a 16 ações em ordem. Cada uma requer `acao` e `orientacao`. Para aguardar resposta, use uma única vez `perguntar_whatsapp` com `prazoHoras` de 1 a 720, padrão 168. Nos demais passos, use zero. Um aviso não aguarda resposta. Confira as opções de cada passo na simulação. Mantenha o valor falso em toda opção que não se aplique.

  - `paraCadaMetaAtual` indica se o passo se repete para cada meta atual.
  - `avaliarTipo` indica se a rotina deve avaliar o tipo do lançamento.
  - `aoExpirar` só pode ser verdadeiro se o planejador solicitar explicitamente a ação para o caso de o prazo terminar sem resposta.

Por exemplo, para “Simule para Marina da Família Costa um agente que pergunte a ela pelo WhatsApp o que comprou quando aparecer Pix no nome do lançamento e reavalie a categoria com a resposta.”, coloque `reforcar_categorizacao_lancamento` depois da pergunta. Sem resposta, não reavalie a categoria. Não garanta uma categoria específica.

Apresente a `simulacao` devolvida como exemplo fictício e explique o que depende de resposta. Confira `gravado` falso. Nenhuma mensagem foi enviada e nenhum lançamento foi alterado. Não prometa que o canal ou a ação estarão autorizados na ativação.

## Continuar na Central da Rica

No Estúdio, abra o cliente em Acompanhamento → Agentes e confira a estrutura com o planejador responsável. Escolha **Novo agente**, descreva a rotina na conversa e responda às perguntas. Confira pessoas, condições, canal, prazos e ações na nova prévia. Peça ajustes por mensagem. Para confirmar, escreva **Salvar pausado** ou **Salvar e ativar**. Para desistir, escreva **Cancelar**.

Para consultar a atividade, digite o símbolo de arroba na Central e selecione o agente da estrutura. Para editar, abra **Editar com a Rica**, descreva a mudança e confira a nova simulação antes de confirmar. A prévia do plugin não cria um rascunho na Central.

Não programe contratações ou pagamentos. No Serasa, limite-se à leitura autorizada de relatórios já emitidos. Não prepare nem agende novos pedidos.
