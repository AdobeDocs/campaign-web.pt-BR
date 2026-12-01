---
title: Trabalhar com IA
description: Use o Adobe Co-worker no Campaign Web para explorar, criar e monitorar sua instância do Adobe Campaign com linguagem natural
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
hide: true
exl-id: e2a28ef3-b673-40db-b554-386f112d2d01
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: fac753687b4d21f2b691ec3b1d30a839b2818eb9
workflow-type: tm+mt
source-wordcount: '2485'
ht-degree: 0%
---
# Trabalhar com IA {#ai-features}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como abrir o Adobe Co-worker na Web do Campaign, o que você pode pedir para ele fazer na sua instância do Adobe Campaign, quais prompts para começar e quais medidas de proteção o mantêm no controle.

>[!ENDSHADEBOX]

O Adobe Co-worker é a experiência de conversação da Adobe para o trabalho de experiência do cliente. Na Web do Campaign, você descreve o que precisa na linguagem do dia a dia e o Colaborador encontra, cria, verifica e cria relatórios sobre objetos reais do Campaign, como workflows, deliveries, relatórios e seu modelo de dados. Ele solicita sua aprovação antes de alterar qualquer coisa.

O colaborador se conecta à sua instância do Campaign por meio do servidor MCP do Campaign e sempre funciona com seu próprio logon na Adobe e permissões do Campaign.

## Navegação rápida {#quick-navigation}

Use estes links agrupados para ir para o tópico que você precisa:

* **IA de Conversação e Colaborador:** [Sobre o Colaborador](#about-cx-coworker), [Acessar o Colaborador](#access-coworker), [Como ele funciona](#how-it-works), [Introdução](#get-started)
* **Habilidades:** [O que você pode fazer](#what-you-can-do), [Prompts sugeridos](#suggested-prompts), [Exemplo: da ideia para oferecer email](#example)
* **Controle e segurança:** [Medidas de proteção internas](#guardrails), [Escopo atual](#scope)
* **Ajuda:** [Perguntas frequentes](#faq)

## Sobre o Colaborador {#about-cx-coworker}

Colaborador é a experiência de conversação da Adobe que se integra aos seus aplicativos comerciais para ajudá-lo a trabalhar com mais eficiência, automatizando a experiência do cliente e os fluxos de trabalho de marketing nos seus aplicativos da Adobe. Em vez de executar as etapas de configuração manual, uma de cada vez, você descreve uma meta de negócios em linguagem natural e o Colaborador planeja, executa e valida o trabalho.

Saiba mais na documentação do Colaborador:

* [Introdução ao Chat do Colaborador](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/ui-guide){target="_blank"} — como acessar e navegar pelo Chat do Colaborador e onde cada experiência está disponível.
* [Casos de uso do Chat de colegas de trabalho](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"} — todas as habilidades do Campaign, as ferramentas por trás deles e avisos de exemplo.

## Acessar colega {#access-coworker}

Você pode usar o Colaborador com o Adobe Campaign de duas maneiras:

* **Na Web do Campaign:** Abra o Colaborador diretamente na interface da Web do Campaign, no painel direito.
* **No aplicativo de Colaborador:** Abra o Colaborador como uma experiência independente e de página inteira.

Para ambas as opções, você trabalha com a instância do Campaign à qual está conectado.

### Abrir Colaborador na Web do Campaign {#access-campaign-web}

1. Na Web do Campaign, clique no ícone **[!UICONTROL Pergunte ao Colaborador]** na barra superior.

   ![](assets/coworker-ask-icon.png){width="100%"}

1. O painel **[!UICONTROL Pergunte ao Colaborador]** é aberto no lado direito da tela. Selecione um dos prompts sugeridos ou insira sua própria solicitação no campo **[!UICONTROL Pergunte qualquer coisa ao Colaborador]**.

   ![](assets/coworker-side-panel.png){width="100%"}

Os prompts sugeridos dependem da página em que você está. Consulte [Prompts sugeridos](#suggested-prompts).

### Abra o aplicativo de Colaborador {#access-coworker-app}

1. Faça logon no Adobe CX Enterprise com sua Adobe ID.

1. Na seção **[!UICONTROL Acesso rápido]**, clique em **[!UICONTROL Colaborador]**.

   ![](assets/coworker-quick-access.png){width="100%"}

1. Selecione um dos prompts sugeridos ou insira sua própria solicitação no campo **[!UICONTROL Pergunte qualquer coisa ao Colaborador]**.

   ![](assets/coworker-app.png){width="100%"}

### Comparar as duas opções {#compare-access}

| | Diretamente na Web do Campaign | No aplicativo de colaborador |
|---|---|---|
| **Onde ele abre** | Em um painel no lado direito da Web do Campaign, com o ícone **[!UICONTROL Pergunte ao Colaborador]** | Como uma experiência de página inteira na seção **[!UICONTROL Acesso rápido]** do CX Enterprise |
| **Ponto inicial** | A página da Web do Campaign em que você está | A home page do Colaborador, com os prompts sugeridos **[!UICONTROL Descobrir]** |
| **Prompts sugeridos** | Relacionado à página da Web do Campaign em que você está | Prompts gerais sugeridos |
| **Navegação** | Controles do painel para iniciar um novo bate-papo, expanda o painel e feche-o | Painel de navegação com **[!UICONTROL Novo chat]**, **[!UICONTROL Página Inicial]**, **[!UICONTROL Bate-papos]**, **[!UICONTROL Artefatos]** e **[!UICONTROL Personalizações]** e suas conversas recentes |
| **Habilidades de campanha** | Mesmas habilidades | Mesmas habilidades |

Para obter mais informações sobre as opções de acesso e sua disponibilidade, consulte [Introdução ao Chat do Colaborador](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/ui-guide){target="_blank"}.

## Como funciona {#how-it-works}

O servidor MCP do Campaign conecta assistentes de IA, como Colaborador, diretamente à sua instância do Adobe Campaign.

1. Você faz uma pergunta ou descreve uma tarefa na linguagem do dia a dia.
1. O colaborador envia a solicitação para o servidor MCP do Campaign, que a transforma em ações seguras do Campaign.
1. O servidor MCP do Campaign executa essas ações na instância do Campaign (workflows, deliveries, relatórios, modelo de dados) e retorna o resultado ao colaborador.

Tudo é executado em sua própria instância. Cada ação é executada com seu logon na Adobe e suas próprias permissões do Campaign, de modo que você só pode ver e fazer o que já tem permissão para ver e fazer no Campaign.

## Introdução {#get-started}

1. **Conectar:** O parceiro mostra as instâncias do Campaign que você pode acessar.
1. **Explorar:** Comece com perguntas: o que está em execução, o que falhou e como teve desempenho?
1. **Criar:** fluxos de trabalho e entregas de rascunho e aprovar cada alteração.

## O que você pode fazer {#what-you-can-do}

No Adobe Campaign, o Colaborador fornece habilidades com estes recursos:

* **Descubra:** encontre campanhas, fluxos de trabalho, entregas e modelos e obtenha detalhes completos sobre um objeto.
* **Criar fluxos de trabalho:** Descreva um fluxo de trabalho e obtenha um rascunho validado para revisão.
* **Execute e monitore:** Controle os fluxos de trabalho e entenda por que as execuções falham.
* **Entregas e conteúdo:** crie e atualize entregas por push de email, SMS, iOS e Android.
* **Assets:** carregue, publique e anexe imagens e arquivos.
* **Relatório de desempenho:** obtenha como dados os 18 relatórios de entrega internos do Campaign.
* **Modelo de dados:** Explore esquemas e estenda o modelo de dados com tabelas personalizadas.

Cada recurso é descrito abaixo, com exemplos de prompts que você pode usar.

### Descobrir {#discover}

Pesquise com termos comerciais em vez de criar consultas no console.

* Encontre campanhas, workflows e deliveries por nome, pasta, status, proprietário ou data.
* Procure templates de entrega e conteúdo prontos para reutilização para novos envios.
* Encontre workflows pelo que eles contêm, por exemplo, cada workflow que envia SMS.
* Obtenha contagens exatas, como quantos workflows estão em execução agora.
* Obtenha detalhes completos sobre um objeto: suas atividades, fluxo e deliveries vinculados.

+++**Prompts de exemplo**

* &quot;Mostrar workflows modificados na última semana.&quot;
* &quot;Quais workflows enviam email e estão pausados?&quot;
* &quot;Liste os deliveries na campanha Spring Sale.&quot;

+++

### Criar fluxos de trabalho {#build-workflows}

Descreva o fluxo de trabalho necessário e obtenha um rascunho para revisar. Nada é gravado no Campaign até que você aprove o rascunho.

1. **Descreva:** Diga o que o fluxo de trabalho deve fazer, com suas próprias palavras.
1. **Rascunho:** Um rascunho é criado para você, normalmente em alguns minutos.
1. **Revisão:** veja cada etapa e suas condições em inglês simples.
1. **Refinar:** Solicitar alterações. O rascunho atualiza e é verificado novamente.
1. **Salvar:** Escolha um nome e uma pasta. Você obtém um link para abrir o workflow.

Você também pode editar workflows existentes da mesma maneira (um backup é mantido), verificar se há erros em qualquer workflow antes de executá-lo e redirecionar suas atividades de delivery para outro delivery ou template. Salvar um workflow nunca o inicia.

+++**Prompts de exemplo**

* &quot;Elabore um fluxo de trabalho de público-alvo para recipients com um endereço de email.&quot;
* &quot;Mostrar quais campos de ordem poderiam enriquecer um público-alvo, sinalizando relações um para muitos.&quot;
* &quot;Encontre workflows que direcionam recipients com endereços de email ausentes.&quot;

+++

### Executar e monitorar workflows {#run-monitor}

Mantenha os workflows em execução e saiba por que eles param.

**Controle**

* Iniciar, pausar, retomar e parar um workflow.
* Reinicie um workflow ou execute-o como uma simulação (simulação).
* Ativar um workflow que esteja aguardando.
* Limpar logs antigos e tarefas concluídas.

**Monitorar e solucionar problemas**

* Obtenha um resumo de integridade para até 10 fluxos de trabalho de uma só vez.
* Leia o log de erros para ver por que uma execução falhou.
* Veja quando um fluxo de trabalho realmente foi executado pela última vez e como ele foi iniciado.
* Fluxos de trabalho com falha, interrompidos ou esquecidos.

+++**Prompts de exemplo**

* &quot;Quais workflows estão com erro no momento?&quot;
* &quot;Explique as falhas mais recentes do fluxo de trabalho em linguagem simples e sugira o que verificar primeiro.&quot;
* &quot;Quais workflows agendados aparecem vencidos com base em seu agendamento configurado?&quot;
* &quot;Quais workflows estão aguardando aprovação ou um evento externo?&quot;

+++

### Entregas e conteúdo {#deliveries}

Crie e ajuste deliveries de email, SMS, push do iOS e push do Android com base em seus modelos.

* Crie deliveries a partir de um modelo de entrega ou crie novos modelos.
* Defina o conteúdo: assunto, HTML, texto, remetente e responder.
* Reutilizar designs de email salvos como o corpo de um novo email.
* Atualizar rascunhos sem perder o restante do conteúdo.
* Definir opções de email: endereços de rejeição e erro, codificação e cancelamento de inscrição com um clique.
* Adicione tags do Web Analytics às entregas de email.
* Conecte um delivery à atividade de delivery de um workflow.
* Prepare um delivery para verificar o direcionamento e a personalização. Você o envia do Campaign.

+++**Prompts de exemplo**

* &quot;Mostrar deliveries enviados nos últimos sete dias com o status e o volume de envio.&quot;
* &quot;Quais deliveries de email de rascunho têm linhas de assunto vazias ou conteúdo de mensagem ausente?&quot;
* &quot;Quais deliveries de email de rascunho contêm campos de personalização que não podem ser resolvidos com base nos dados de destino?&quot;
* &quot;Quais deliveries preparados ainda têm avisos que precisam ser revisados?&quot;

+++

### Assets {#assets}

Obtenha imagens e arquivos em suas mensagens.

1. **Carregar:** Traga um arquivo de um link público, até 10 MB.
1. **Escolher armazenamento:** Use armazenamento público para imagens mostradas em um email ou armazenamento privado para anexos.
1. **Publicar:** torne um arquivo privado público posteriormente, se necessário.
1. **Anexar ou vincular:** Anexe um arquivo a uma entrega ou obtenha seu link público.

+++**Exemplo de prompt**

* &quot;Faça o upload desta imagem de banner e forneça-me seu link público.&quot;

+++

### Relatórios de desempenho {#reporting}

Obtenha os 18 relatórios de delivery integrados do Campaign como dados, para um delivery, uma lista de deliveries ou uma campanha inteira. As taxas são recalculadas dos totais reais, portanto, os relatórios combinados permanecem precisos.

* **Alcance:** resumo da entrega, estatísticas por entrega, exclusões e taxa de transferência de envio.
* **Entregabilidade:** causas de rejeição, rejeições por domínio e resultados por provedor de email.
* **Envolvimento:** abre e clica ao longo do tempo, hora do dia e dia da semana, links mais clicados e dispositivos, sistemas e navegadores.
* **Compartilhamento:** compartilhamentos por rede social e aberturas, visitantes e compartilhamentos mensais.

+++**Prompts de exemplo**

* &quot;Resuma o desempenho do delivery de email nos últimos sete dias.&quot;
* &quot;Quais deliveries de email tiveram as taxas de rejeição mais altas nos últimos sete dias?&quot;
* &quot;Quais links receberam mais cliques em deliveries de email nos últimos sete dias?&quot;
* &quot;Comparar deliveries de email enviados nos últimos sete dias com aqueles enviados nos sete dias anteriores.&quot;

+++

### Modelo de dados {#data-model}

Entenda e estenda seu modelo de dados.

**Explorar**

* Consulte cada esquema na instância.
* Exibir campos, links, listas de valores e chaves de uma tabela.
* Leia as linhas de qualquer tabela.
* Veja como as tabelas se conectam, por exemplo, recipients a pedidos.

**Estender**

* Criar uma tabela personalizada a partir de uma descrição simples.
* Todas as definições são verificadas antes de tudo ser salvo.
* Visualize a alteração do banco de dados primeiro e, em seguida, aplique-a.

+++**Prompts de exemplo**

* &quot;Quais esquemas personalizados estão disponíveis nesta instância?&quot;
* &quot;Quais esquemas personalizados estendem o esquema do recipient?&quot;
* &quot;Há referências quebradas entre esquemas?&quot;
* &quot;Quais esquemas e campos são referenciados por workflows?&quot;

+++

## Prompts sugeridos {#suggested-prompts}

Ao abrir o Colaborador em uma página da interface do Campaign, você sugere prompts relacionados a essa página. Você pode usá-las como estão ou como ponto de partida para suas próprias perguntas.

+++**Residência**

* &quot;Dê-me uma visão geral da integridade desta instância do Campaign.&quot;
* &quot;Quais problemas operacionais precisam de minha atenção agora?&quot;
* &quot;Resuma a atividade do workflow nos últimos sete dias.&quot;
* &quot;Quais workflows e esquemas foram modificados recentemente?&quot;
* &quot;Quais deliveries tiveram as maiores taxas de falha nos últimos sete dias?&quot;
* &quot;Por que os recipients foram excluídos dos deliveries nos últimos sete dias?&quot;
* &quot;Quais objetos não têm atividade registrada nos últimos 90 dias?&quot;
* &quot;Proponha uma revisão de limpeza com evidências de apoio, sem excluir nada.&quot;

+++

+++**Fluxos de trabalho**

* &quot;Quais workflows estão com erro no momento?&quot;
* &quot;Quais workflows registraram mais erros nos últimos sete dias?&quot;
* &quot;Quais workflows estão pausados?&quot;
* &quot;Quais workflows foram executados hoje e quantas vezes cada um deles foi executado?&quot;
* &quot;Quais workflows estão demorando mais do que suas execuções recentes?&quot;
* &quot;Quais workflows gravam na mesma lista ou destino de saída?&quot;
* &quot;Quais workflows foram editados desde a última execução?&quot;
* &quot;Elabore um fluxo de trabalho de público-alvo para recipients com um endereço de email.&quot;

+++

+++**Esquemas**

* &quot;Quais esquemas personalizados estão disponíveis nesta instância?&quot;
* &quot;Quais esquemas foram modificados nos últimos sete dias?&quot;
* &quot;Quais campos de recipient são personalizados e para que são usados?&quot;
* &quot;Quais esquemas não têm descrições?&quot;
* &quot;Quantos valores de email duplicados existem nos dados do destinatário?&quot;
* &quot;Quais esquemas personalizados não detectaram referências de fluxo de trabalho?&quot;
* &quot;Proponha melhorias no modelo de dados e explique seu impacto sem aplicar alterações.&quot;

+++

+++**Entregas**

* &quot;Quais deliveries estão programados para serem enviados nos próximos sete dias?&quot;
* &quot;Quais deliveries registraram falhas nos últimos sete dias?&quot;
* &quot;Quais deliveries excluíram a maior parte de seu público-alvo?&quot;
* &quot;Quais falhas de delivery ocorrem com mais frequência, agrupadas por motivo de falha?&quot;
* &quot;Quais domínios de e-mail são responsáveis pela maioria das mensagens com falha nos últimos sete dias?&quot;
* &quot;Quais deliveries geraram mais cancelamentos de assinatura nos últimos 30 dias?&quot;
* &quot;Sugira melhorias para deliveries futuros com base nos últimos 30 dias de resultados.&quot;

+++

+++**Campanhas**

* &quot;Mostrar campanhas agendadas para os próximos 30 dias com o status atual.&quot;
* &quot;Quais campanhas são afetadas por workflows com falha ou pausados?&quot;
* &quot;Quais campanhas têm deliveries aguardando aprovação?&quot;
* &quot;Resuma os resultados da campanha dos últimos 30 dias, agrupados por canal.&quot;
* &quot;Quais campanhas se sobrepõem em suas datas configuradas durante os próximos 30 dias?&quot;
* &quot;Quais campanhas tiveram as taxas de cancelamento de inscrição mais altas nos últimos 30 dias?&quot;
* &quot;Elabore um resumo para uma campanha de acompanhamento usando os resultados recentes do engajamento, sem salvar nada.&quot;

+++

## Exemplo: da ideia para o email de oferta {#example}

Em uma única conversa, você pode passar de uma ideia para um email de oferta. Por exemplo, pergunte ao colega de trabalho: &quot;Direcione recipients da Califórnia com um novo email de oferta.&quot;

1. **Localizar:** O colaborador pesquisa os campos do destinatário, como o código de estado.
1. **Rascunho:** Cria o fluxo de trabalho de direcionamento e mostra uma visualização para revisão.
1. **Criar:** cria o email a partir do modelo e do design salvo.
1. **Verificar:** valida o fluxo de trabalho e prepara a entrega.
1. **Relatório:** depois que você envia a entrega, ele extrai as aberturas, cliques e rejeições.

Você aprova cada etapa que altera algo e envia o delivery do Campaign.

## Grades de proteção integradas {#guardrails}

O colega de trabalho é poderoso, e você fica no controle.

* **Você aprova cada alteração:** tudo o que for gravado no Campaign solicita sua aprovação primeiro.
* **Visualizar primeiro:** Rascunhos, simulações e visualizações de banco de dados são mostrados antes de qualquer coisa ser real.
* **Suas permissões se aplicam:** a entrada no Adobe e os direitos de Campanha decidem o que é permitido.
* **Objetos protegidos:** não é possível editar modelos e fluxos de trabalho internos e fluxos de trabalho em execução. Somente deliveries de rascunho e workflows interrompidos podem ser editados.
* **Nenhum envio acidental:** O parceiro pode preparar uma entrega, mas não pode enviá-la ou agendá-la. Envio de estadas no Campaign.
* **Edições seguras:** Os backups são mantidos quando você substitui um objeto e as edições são recusadas se outra pessoa tiver alterado o objeto enquanto isso.
* **Validação antes da gravação:** Links, referências, canais e definições de esquema são verificados antes de serem salvos.
* **Minimização de dados:** amostras de log estão desativadas por padrão, pois o texto do log pode citar dados do cliente.

## Escopo atual {#scope}

**Suporte hoje**

* Entregas por push de email, SMS, iOS e Android.
* Deliveries e templates de marketing.
* Qualquer instância do Campaign que você possa acessar.

**Ainda sem suporte ou por design**

* Permanência de envio e agendamento no Campaign.
* Ainda não há suporte para correspondência direta e canais sociais.
* As mensagens transacionais (Centro de mensagens) serão exibidas em breve.
* Revise os rascunhos gerados pela IA: filtros complexos podem precisar de um ajuste final no Campaign.

## Perguntas frequentes {#faq}

+++**Para quais versões do Campaign o Colaborador oferece suporte?**

As habilidades de colega de trabalho funcionam com o Adobe Campaign v8. O Campaign Classic v7 e o Campaign Standard não são compatíveis.

+++

+++**O Colaborador pode enviar uma entrega?**

Não. O colaborador pode criar e preparar um delivery, que verifica o direcionamento e a personalização, mas o envio e o agendamento permanecem no Campaign.

+++

+++**O Colaborador pode alterar meus dados sem minha aprovação?**

Não. Qualquer coisa que gravar no Campaign solicitará sua aprovação primeiro, e suas permissões do Campaign se aplicam a cada ação.

+++

+++**Onde posso encontrar a lista completa de habilidades e ferramentas do Campaign?**

Consulte [Casos de uso do Chat de colaborador: Campanha](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}.

+++
