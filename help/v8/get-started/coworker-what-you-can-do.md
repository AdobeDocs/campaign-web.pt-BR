---
title: O que você pode fazer
description: Descubra o que o Adobe Co-worker pode fazer no Adobe Campaign, com prompts de exemplo, os prompts que ele sugere em cada página, e um exemplo
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: 5a2eb212-5bd7-48db-9631-849e7920d7e2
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
source-git-commit: df4469c72d42165c5edc7cfe60d59a556322f2f4
workflow-type: tm+mt
source-wordcount: '1507'
ht-degree: 1%
---
# O que você pode fazer {#what-you-can-do}

>[!BEGINSHADEBOX]

**Nesta página:** saiba o que você pode pedir ao Colaborador para fazer no Adobe Campaign, quais prompts para começar, e como uma única conversa passa de um email de ideia para um de oferta.

>[!ENDSHADEBOX]

No Adobe Campaign, o Colaborador fornece habilidades com estes recursos:

* **[Descubra](#discover):** encontre campanhas, fluxos de trabalho, entregas e modelos e obtenha detalhes completos sobre um objeto.
* **[Criar fluxos de trabalho](#build-workflows):** Descreva um fluxo de trabalho e obtenha um rascunho validado para revisão.
* **[Executar e monitorar](#run-monitor):** Controle os fluxos de trabalho e entenda por que as execuções falham.
* **[Entregas e conteúdo](#deliveries):** crie e atualize entregas por push de email, SMS, iOS e Android.
* **[Assets](#assets):** carregue, publique e anexe imagens e arquivos.
* **[Relatórios de desempenho](#reporting):** Receba 18 relatórios de entrega internos do Campaign como dados.
* **[Modelo de dados](#data-model):** Explore esquemas e estenda o modelo de dados com tabelas personalizadas.

Cada recurso é descrito abaixo, com exemplos de prompts que você pode usar.

## Descobrir {#discover}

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

## Criar fluxos de trabalho {#build-workflows}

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

## Executar e monitorar workflows {#run-monitor}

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

## Entregas e conteúdo {#deliveries}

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

## Assets {#assets}

Obtenha imagens e arquivos em suas mensagens.

1. **Carregar:** Traga um arquivo de um link público, até 10 MB.
1. **Escolher armazenamento:** Use armazenamento público para imagens mostradas em um email ou armazenamento privado para anexos.
1. **Publicar:** torne um arquivo privado público posteriormente, se necessário.
1. **Anexar ou vincular:** Anexe um arquivo a uma entrega ou obtenha seu link público.

+++**Exemplo de prompt**

* &quot;Faça o upload desta imagem de banner e forneça-me seu link público.&quot;

+++

## Relatórios de desempenho {#reporting}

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

## Modelo de dados {#data-model}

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
