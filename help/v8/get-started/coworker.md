---
title: Colaborador na Web do Campaign
description: Saiba o que é o Adobe Co-worker, como ele funciona com o Adobe Campaign Web e como começar
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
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
source-git-commit: df4469c72d42165c5edc7cfe60d59a556322f2f4
workflow-type: tm+mt
source-wordcount: '444'
ht-degree: 1%
---
# Colaborador na Web do Campaign {#ai-features}

>[!BEGINSHADEBOX]

**Nesta página:** saiba o que é o Adobe Coworker, como ele funciona com o Adobe Campaign e como começar. Em seguida, descubra onde abrir o Coworker, o que você pode pedir para ele fazer, com quais prompts para começar e quais medidas de proteção o mantêm no controle.

>[!ENDSHADEBOX]

O Adobe Co-worker é a experiência de conversação da Adobe para o trabalho de experiência do cliente. Na Web do Campaign, você descreve o que precisa na linguagem do dia a dia e o Colaborador encontra, cria, verifica e cria relatórios sobre objetos reais do Campaign, como workflows, deliveries, relatórios e seu modelo de dados. Ele solicita sua aprovação antes de alterar qualquer coisa.

O colaborador se conecta à sua instância do Campaign por meio do servidor MCP do Campaign e sempre funciona com seu próprio logon na Adobe e permissões do Campaign.

## Navegação rápida {#quick-navigation}

Use estes links agrupados para ir para o tópico que você precisa:

* **IA de Conversação e Colaborador:** [Sobre o Colaborador](#about-cx-coworker), [Como funciona](#how-it-works), [Introdução](#get-started), [Acessar o Colaborador](coworker-access.md)
* **Habilidades:** [O que você pode fazer](coworker-what-you-can-do.md), [Prompts sugeridos](coworker-what-you-can-do.md#suggested-prompts), [Exemplo: da ideia para oferecer email](coworker-what-you-can-do.md#example)
* **Controle e segurança:** [Medidas de proteção internas](coworker-guardrails.md#guardrails), [Escopo atual](coworker-guardrails.md#scope)
* **Ajuda:** [Perguntas frequentes](coworker-guardrails.md#faq)

## Sobre o Colaborador {#about-cx-coworker}

Colaborador é a experiência de conversação da Adobe que se integra aos seus aplicativos comerciais para ajudá-lo a trabalhar com mais eficiência, automatizando a experiência do cliente e os fluxos de trabalho de marketing nos seus aplicativos da Adobe. Em vez de executar as etapas de configuração manual, uma de cada vez, você descreve uma meta de negócios em linguagem natural e o Colaborador planeja, executa e valida o trabalho.

Saiba mais na documentação do Colaborador:

* [Introdução ao Chat do Colaborador](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/ui-guide){target="_blank"} — como acessar e navegar pelo Chat do Colaborador e onde cada experiência está disponível.
* [Casos de uso do Chat de colegas de trabalho](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"} — todas as habilidades do Campaign, as ferramentas por trás deles e avisos de exemplo.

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
