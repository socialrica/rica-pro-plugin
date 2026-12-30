# Rica Pro para Claude, ChatGPT e Codex

Este repositório traz o plugin **Rica Pro**, para planejadores financeiros que usam a [Rica Pro](https://rica.com.br). O mesmo plugin funciona no Claude Code, no Codex, no Claude e no ChatGPT: o conector e as skills são os mesmos, e só os manifestos mudam.

O [README do pacote](plugins/rica-pro) descreve o acesso aos dados e traz exemplos para usar na conversa.

## Conferir lançamentos

> Confira todos os lançamentos da Família Costa de setembro a dezembro.

A Rica calcula os totais do período e orienta o assistente a buscar os detalhes restantes automaticamente. Se a leitura parar, o assistente deve informar o que ficou pendente. Depois, peça “O que mudou desde a última conferência desse período?”. A comparação usa os mesmos filtros no mesmo aplicativo por até 90 dias.

## Antes de conectar

Consulte os clientes vinculados, prepare atendimentos e simule agentes. Crie e edite lançamentos, objetivos, categorias, caixas e templates. Essas gravações são imediatas. Exclusões, edição de realizações e criação ou edição de metas exigem aprovação na Rica. Metas podem programar mensagens. O plugin permite ler e comparar relatórios Serasa já emitidos. Novos pedidos ficam no Estúdio da Rica Pro. Consulte os [efeitos e as instruções de autorização](plugins/rica-pro/README.md).

## Agentes

Consulte agentes da consultoria ou de um cliente e prepare uma simulação para o cliente escolhido. A prévia, quando disponível, não envia mensagens nem altera dados. Para criar, editar ou ativar o agente, confirme o plano na Central da Rica. [Confira o passo a passo](https://base.pro.rica.com.br/agentes/).

> Simule para Marina da Família Costa um agente que pergunte pelo WhatsApp o que ela comprou quando aparecer Pix no nome do lançamento e reavalie a categoria com a resposta.

## Instalar no Claude Code

```text
/plugin marketplace add https://github.com/socialrica/rica-pro-plugin.git
```

Depois, num segundo comando:

```text
/plugin install rica-pro@rica
```

Na primeira consulta, o Claude Code abre o login da Rica no navegador.

## Instalar no Codex

```bash
codex plugin marketplace add https://github.com/socialrica/rica-pro-plugin.git
```

Depois, instale o plugin:

```bash
codex plugin add rica-pro@rica
```

O plugin usa o app **Rica Pro** aprovado no diretório do ChatGPT. Na instalação, o Codex pede para conectar o app e abre o login da Rica; se a Rica Pro já estiver conectada no seu ChatGPT (https://chatgpt.com/apps/rica-pro/asdk_app_6aea64fc0da08191b3a4c094c41ddf2d), não há passo extra. Feito o login, abra uma sessão nova do Codex.

## Conector e documentação

O conector personalizado usa o [servidor MCP da Rica Pro](https://pro.mcp.rica.com.br/mcp). A página de login da Rica é aberta pelo aplicativo na autorização.

- [Documentação do conector](https://base.pro.rica.com.br/mcp-rica-pro)
- [Suporte da Rica Pro](https://base.pro.rica.com.br/ajuda)
- [Política de privacidade](https://socialrica.com.br/politicadeprivacidade)
- [Termos de uso](https://socialrica.com.br/termosdeuso)

## Estrutura

| Arquivo | Para quê |
| --- | --- |
| `plugins/rica-pro/skills/` | Skills compartilhadas pelas duas plataformas |
| `plugins/rica-pro/.claude-plugin/plugin.json` e `.mcp.json` | Manifesto e conector do Claude |
| `codex/.codex-plugin/plugin.json` | Manifesto do Codex. O espelho recebe o MCP e as skills via `scripts/preparar-codex.sh` |
| `openai/plugin.json` e `openai/mcp.json` | Manifesto portátil da OpenAI, usado só no ZIP do diretório do ChatGPT |
| `.claude-plugin/marketplace.json` | Marketplace do Claude Code |
| `.agents/plugins/marketplace.json` | Marketplace do Codex |
| `scripts/validar.sh` | Confere os manifestos e as skills |
| `scripts/empacotar-openai.sh` | Gera o ZIP para o painel de plugins da OpenAI |

## Licença

MIT. O serviço Rica Pro e a marca Rica não estão cobertos por ela.

## Programação por fase

Use `listar_metas_cliente` para consultar o planejamento do cliente selecionado e autorizado no atendimento. Em `programacaoFases`, localize a fase pelo nome e pelas datas. Se houver ambiguidade, peça a fase desejada. Relacione cada `metaId` à lista de metas. Apresente o nome, a quantidade de ciclos e o `valorProgramado` na moeda da estrutura, uma vez por meta. Não multiplique o valor pela quantidade de ciclos. A lista inclui metas manuais e metas que começaram em outra fase.

O período inclui as duas datas e considera o início de cada ciclo. O limite gravado substitui a previsão do mesmo dia. O valor realizado, o saldo transferido e o limite efetivo são outras medidas. Use `faseId`, `processoId` e `receitaId` da meta para explicar a origem, sem exibir IDs. Uma origem ausente não exclui a meta. Se a fase estiver ausente, informe que a programação não está disponível nessa consulta.

Para fechar o orçamento, oriente a pessoa a conferir a prévia em Perfil → Orçamento → Programação na Rica. A distribuição pode completar saídas mesmo sem processos. Preserve as metas manuais. Não simule o fechamento criando metas uma a uma. Rascunhos pessoais de marcos ficam privados.
