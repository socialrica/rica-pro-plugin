---
name: primeiros-passos
description: Conecta a Rica Pro, confere o acesso à carteira e resolve erros de login, plano, permissão ou cliente. Use na primeira vez que o planejador usa a Rica Pro, quando as ferramentas da Rica Pro não aparecerem na sessão, quando uma delas responder com erro ou quando ele perguntar o que a Rica Pro faz. Connect your account or troubleshoot sign-in, plans and permissions.
---

# Primeiros passos com a Rica Pro

Responda no idioma da conversa. Use os nomes de categorias e caixas (budget groups) devolvidos pela Rica. Preserve nomes personalizados, IDs, códigos e a moeda de cada valor. Ao preparar material para o cliente, siga o idioma do destinatário quando informado.

A Rica Pro dá acesso à carteira do planejador: clientes, estruturas, lançamentos, objetivos, metas, categorias e caixas. A autenticação acontece na página oficial da Rica aberta pelo aplicativo. Nunca peça senha ou código de autenticação na conversa.

## Conferir a conexão

1. Chame `listar_clientes`. Mostre nome, e-mail mascarado e quantidade de pessoas de cada cliente.
2. Se a lista vier, a conexão está pronta. Diga em uma frase o que dá para fazer: preparar atendimentos, revisar a carteira, registrar lançamentos, montar objetivos e metas e organizar categorias e caixas.
3. Se vier erro, use a tabela abaixo.

## Agentes

Consulte agentes da consultoria ou de um cliente e prepare uma simulação para o cliente escolhido. A prévia, quando disponível, não envia mensagens nem altera dados. Para criar, editar ou ativar o agente, confirme o plano na Central da Rica. Use a skill `agentes`. Se a sessão não oferecer `montar_agente_cliente`, entregue o pedido em texto para a Central e informe que a simulação não foi executada.

## Se as ferramentas da Rica Pro não aparecerem

Sem `listar_clientes` disponível, a conexão ainda não foi autorizada. Os dados da Rica só vêm pelo conector: não abra a Rica no navegador nem tente ler as telas para responder.

- **Codex (terminal ou IDE):** peça ao planejador para conectar o app Rica Pro no diretório do ChatGPT, entrar com a conta da Rica Pro e começar uma sessão nova do Codex. Se o app já estiver conectado e as ferramentas continuarem ausentes, oriente o planejador a desconectar e conectar o app de novo no ChatGPT.
- **Claude Code:** a autorização abre pelo próprio conector na primeira chamada. Se não abrir, oriente o planejador a escolher a Rica Pro no painel de conexões MCP e entrar.
- **Claude ou ChatGPT (web e desktop):** em Conectores ou Aplicativos, conectar a Rica Pro e entrar com a conta da Rica.

Depois do login, chame `listar_clientes` de novo.

## Regras que valem em toda tarefa

- Escolha o cliente sempre a partir de `listar_clientes`, e confirme com o planejador quando houver mais de um nome parecido. Nunca invente identificadores: use os que a Rica devolveu.
- As ferramentas de cliente recebem `clienteUsuarioId`. Dados de duas famílias nunca se misturam na mesma resposta sem o planejador pedir.
- Antes de qualquer alteração, mostre o cliente, o item atual, a mudança e o que mais será afetado. Faça uma mudança por vez.
- Mostre o cliente ou catálogo, o item, as dependências e o efeito e espere uma resposta afirmativa do planejador. Para remover, comece com `confirmar=false`. Entregue o link de revisão da Rica ao planejador. Ele entra com a própria conta e pode cancelar ou autorizar aquela ação. Só após a aprovação na Rica e a resposta afirmativa do planejador, repita os mesmos dados. Use `confirmar=true` apenas nas remoções. A autorização vale uma vez por até dez minutos. Uma resposta de revisão pendente não indica execução.
- Separe o que é dado da Rica, o que é interpretação e o que é pergunta para o cliente. Recomendação de produto e orientação regulada ficam com o planejador.

## Relatório Serasa e pagamentos

Com autorização para consultar a pessoa, use as ferramentas de leitura para ver os relatórios já emitidos. Para preparar uma nova consulta paga, mostre quem será consultado e quem paga. Aguarde o pedido explícito do usuário antes de chamar `solicitar_serasa_cliente`. A ferramenta grava uma proposta por até 24 horas. Não peça CPF, cartão, senha nem código na conversa. Se faltar CPF, o cadastro é feito na Rica.

O titular da estrutura recebe um aviso na web. Em **Conta › Consumo › Serasa**, ele pode recusar ou revisar o serviço, o beneficiário, o valor, a moeda, o pagador e o cartão. A autorização é dada na sessão autenticada da Rica. Um “sim” na conversa não autoriza pagamento. Depois do pagamento a Rica consulta a Serasa e salva o relatório na estrutura. Vale o limite de uma consulta por CPF a cada 30 dias. Não use o relatório para decidir crédito ou elegibilidade.

Não trate uma proposta como compra concluída. Se as condições mudarem, solicite nova revisão. Nunca aprove por outra pessoa nem use automações para contratar serviços.

## Erros comuns

| Mensagem | O que dizer ao planejador |
| --- | --- |
| "Voce ainda nao tem um PlanoAssinante ativo no Rica Pro…" | A conta não tem assinatura ativa da Rica Pro. Regularize em Configurações da conta na Rica Pro. Afiliado de Office: fale com o responsável pelo Office. |
| "Cliente nao encontrado ou nao vinculado ao planejador autenticado." | O cliente não está na carteira ou o identificador estava errado. Liste os clientes de novo e escolha da lista. |
| "Escopo insuficiente para executar … Requer clientes:write." | A conexão foi autorizada só para consulta. Desconecte a Rica Pro e conecte de novo, aceitando consulta e alteração. |
| Revisão necessária | A ação não foi executada. Espere a decisão do planejador na Rica. |
| "Erro interno ao executar Rica Pro MCP. Referencia: …" | Falha na Rica. Tente novamente uma vez. Se repetir, mostre a referência ao planejador para que ele possa informá-la ao suporte oficial da Rica. |

O que ainda não está na Rica Pro por aqui: criar ou editar pessoas, projetos, contas, cartões e eventos (investimentos e bens), gerar links de Open Finance e B3, enviar mensagens livres e criar cobranças. Metas podem programar avisos por push, WhatsApp ou e-mail. Nesses casos, diga onde fazer na Rica Pro em vez de tentar outra ferramenta.
