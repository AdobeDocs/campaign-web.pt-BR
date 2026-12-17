---
title: Medidas de proteção e perguntas frequentes
description: Entenda as medidas de proteção que mantêm você no controle ao usar o Adobe Co-worker no Adobe Campaign, o escopo atual e as perguntas frequentes
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e0f68a8c-2c03-4305-bb89-19cd262f38c3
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
source-wordcount: '364'
ht-degree: 0%
---
# Medidas de proteção e perguntas frequentes {#coworker-guardrails}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como o Coworker mantém você no controle, o que é compatível hoje e obtenha respostas para perguntas frequentes.

>[!ENDSHADEBOX]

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

* **Para quais versões do Campaign o Colaborador oferece suporte?**

  As habilidades de colega de trabalho funcionam com o Adobe Campaign v8. O Campaign Classic v7 e o Campaign Standard não são compatíveis.

* **O Colaborador pode enviar uma entrega?**

  Não. O colaborador pode criar e preparar um delivery, que verifica o direcionamento e a personalização, mas o envio e o agendamento permanecem no Campaign.

* **O Colaborador pode alterar meus dados sem minha aprovação?**

  Não. Qualquer coisa que gravar no Campaign solicitará sua aprovação primeiro, e suas permissões do Campaign se aplicam a cada ação.

* **Onde posso encontrar a lista completa de habilidades e ferramentas do Campaign?**

  Consulte [Casos de uso do Chat de colaborador: Campanha](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}.
