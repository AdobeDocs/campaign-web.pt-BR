---
audience: end-user
title: Usar a atividade de fluxo de trabalho Enriquecimento
description: Saiba como usar a atividade de fluxo de trabalho Enriquecimento
exl-id: 02f30090-231f-4880-8cf7-77d57751e824
TQID: 'https://experienceleague.adobe.com/yYV7iC9u6wWwpJMEUUlwGRAPsuDiZkPvLD-cmw4IPf4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '2770'
ht-degree: 28%
---
# Enriquecimento {#enrichment}

>[!CONTEXTUALHELP]
>id="acw_homepage_welcome_rn3"
>title="Enriquecimento de banco de dados externo"
>abstract="Agora é possível enriquecer dados de um banco de dados externo na atividade Enriquecimento ou Criar público-alvo."
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html?lang=pt-BR" text="Consulte as notas de versão"

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment"
>title="Atividade de enriquecimento"
>abstract="A atividade **Enriquecimento** permite aprimorar os dados direcionados com informações adicionais do banco de dados. Normalmente, ela é usada em um fluxo de trabalho após atividades de segmentação."

>[!BEGINSHADEBOX]

**Nesta página:** saiba como adicionar uma atividade Enrichment, criar vínculos entre tabelas de trabalho e registros do banco de dados e incorporar campos de banco de dados externos, para aprimorar as populações direcionadas com informações adicionais para segmentação e personalização.

>[!ENDSHADEBOX]

A atividade **Enriquecimento** é uma atividade de **Direcionamento**. Ele aprimora os dados direcionados com informações adicionais do banco de dados. Normalmente, ela é usada em um fluxo de trabalho após atividades de segmentação.

>[!NOTE]
>
>A atividade (tipo de consulta) **Criar público-alvo** também dá suporte a **dados de enriquecimento**. Consulte [Saiba mais](build-audience.md#build-audience-configuration).

Os dados de enriquecimento podem vir de:

* **A mesma tabela de trabalho** que a segmentada em seu fluxo de trabalho:
  * Direcione um grupo de clientes e adicione o campo &quot;Data de nascimento&quot; à tabela de trabalho atual.

* **Outra tabela de trabalho**:
  * Direcione um grupo de clientes e adicione os campos &quot;Valor&quot; e &quot;Tipo de produto&quot; da tabela &quot;Compra&quot;.

* **Um banco de dados externo**: adicionar campos de uma tabela armazenada em um banco de dados externo. [Saiba mais](#external-data).

Após adicionar os dados de enriquecimento ao workflow, eles poderão ser usados em atividades subsequentes para segmentar os clientes em grupos distintos com base em seus comportamentos, preferências e necessidades. Ele também pode ser usado para criar mensagens e campanhas de marketing personalizadas que repercutem no público-alvo.

Por exemplo, você pode adicionar informações relacionadas às compras dos clientes à tabela de workflow e usar esses dados para personalizar emails com a compra mais recente ou o valor gasto nessas compras.

## Adicionar uma atividade de enriquecimento {#enrichment-configuration}

Siga estas etapas para configurar a atividade **Enriquecimento**:

1. Adicione atividades como **Criar público-alvo** e **Combinar**.
1. Adicione uma atividade **Enriquecimento**
1. Se várias transições forem configuradas no seu fluxo de trabalho, use o campo **[!UICONTROL Conjunto principal]** para definir qual transição deve ser usada como o conjunto principal para enriquecimento.

## Adicionar dados de enriquecimento {#enrichment-add}

>[!CONTEXTUALHELP]
>id="acw_targetdata_personalization_enrichmentdata"
>title="Dados de enriquecimento"
>abstract="Selecione os dados a serem usados para enriquecer seu fluxo de trabalho. É possível selecionar dois tipos de dados de enriquecimento: um único atributo de enriquecimento da dimensão de destino, ou um link de coleção, que é um link com uma cardinalidade 1-N entre tabelas."

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_data"
>title="Atividade de enriquecimento"
>abstract="Depois que os dados de enriquecimento tiverem sido adicionados ao fluxo de trabalho, eles poderão ser usados nas atividades subsequentes para segmentar clientes em grupos distintos com base em seus comportamentos, preferências e necessidades, ou para criar mensagens e campanhas de marketing personalizadas que condizem com o seu público-alvo."

A seção **Enrichment data** está disponível nas atividades **Enrichment** e **Build audience** (tipo de consulta). Ele permite aprimorar os dados direcionados com informações adicionais do banco de dados, por exemplo, referências de contrato ou assinaturas de boletim informativo. Esses dados são armazenados com o público na **tabela de trabalho** do fluxo de trabalho e estão disponíveis para as atividades seguintes. Você pode adicionar atributos de enriquecimento únicos, links de coleção ou expressões e acessar opções avançadas.

Clique em **Adicionar dados de enriquecimento** e selecione o atributo a ser usado para enriquecimento. [Saiba como selecionar atributos e adicioná-los aos favoritos](../../get-started/attributes.md).

Você pode selecionar dois tipos de dados de enriquecimento: um único atributo de enriquecimento da target dimension ou um link de coleção. Cada tipo é detalhado nos exemplos abaixo:

* [Atributo único de enriquecimento](#single-attribute)
* [Link de coleção](#collection-link)

>[!NOTE]
>
>O **botão Editar expressão** na tela de seleção de atributo permite criar expressões avançadas para selecionar o atributo. [Saiba como trabalhar com o editor de expressão](../../query/expression-editor.md).

![Captura de tela mostrando a tela de seleção de dados de enriquecimento](../assets/workflow-enrichment1.png)

Depois de adicionar pelo menos um atributo de enriquecimento, clique em **[!UICONTROL Parâmetros avançados]** para configurar como os dados de enriquecimento serão compilados, incluindo dados de agrupamento, eliminação de duplicatas, tratamento de chaves primárias e eventos de entrada. Essas opções espelham o Console do cliente e se destinam a cenários avançados de fluxo de trabalho.

![Captura de tela mostrando os parâmetros avançados de enriquecimento](../assets/workflow-query-advanced-parameters.png)

>[!NOTE]
>
>As opções disponíveis diferem entre as atividades **Criar público** e **Enriquecimento**.

As seguintes opções estão disponíveis para cada atividade:

+++ Criar atividade de público (tipo de consulta)

* **[!UICONTROL Manter todos os dados adicionais do conjunto principal]**: mantém colunas adicionais do conjunto de entrada principal na transição de saída.
* **[!UICONTROL Agrupar dados por elemento de targeting dimension]**: agrupa o resultado para que cada registro direcionado apareça apenas uma vez.
* **[!UICONTROL Remover linhas duplicadas (DISTINCT)]**: remove linhas duplicadas do conjunto de resultados.
* **[!UICONTROL Desabilitar adição automática das chaves primárias da targeting dimension]**: impede que a atividade adicione automaticamente chaves primárias da targeting dimension ao resultado.
* **[!UICONTROL Desabilitar a filtragem automática de 0 registros de ID]**: mantém registros cujo valor de identificador é 0 em vez de filtrá-los automaticamente.
* **[!UICONTROL Usar dados do evento de entrada]**: usa dados da transição de entrada como a entrada de trabalho da atividade.

+++

+++ Atividade de enriquecimento

* **[!UICONTROL Agrupar dados por elemento de targeting dimension]**: agrupa o resultado para que cada registro direcionado apareça apenas uma vez.
* **[!UICONTROL Remover linhas duplicadas (DISTINCT)]**: remove linhas duplicadas do conjunto de resultados.
* **[!UICONTROL Desabilitar a filtragem automática de 0 registros de ID]**: mantém registros cujo valor de identificador é 0 em vez de filtrá-los automaticamente.
* **[!UICONTROL Adicionar um identificador para cada linha do resultado]**: adiciona um identificador exclusivo para cada linha de saída.

+++

## Crie links entre tabelas {#create-links}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_simplejoin"
>title="Definição de link"
>abstract="Crie um link entre os dados da tabela de trabalho e o banco de dados do Adobe Campaign. Por exemplo, ao carregar dados de um arquivo que contenha o número da conta, o país e o email dos destinatários, é preciso criar um link para a tabela do país para atualizar essas informações em seus perfis."

A seção **[!UICONTROL Definição de link]** permite criar um vínculo entre os dados da tabela de trabalho e o banco de dados do Adobe Campaign. Por exemplo, ao carregar dados de um arquivo que contenha o número da conta, o país e o email dos destinatários, é preciso criar um link para a tabela do país para atualizar essas informações em seus perfis.

Há vários tipos de links disponíveis:

* Link simples de cardinalidade **[!UICONTROL 1]**: cada registro do conjunto principal está associado a um e a somente um registro dos dados vinculados.
* Link simples de cardinalidade **[!UICONTROL 0 ou 1]**: cada registro do conjunto principal está associado a 0 ou 1 registro dos dados vinculados, mas não a mais de um.
* **[!UICONTROL N link de coleção de cardinalidade]**: cada registro do conjunto principal está associado a 0, 1 ou mais registros (N) dos dados vinculados.

Para criar um link, siga estas etapas:

1. Na seção **[!UICONTROL Definição de link]**, clique no botão **[!UICONTROL Adicionar link]**.

   ![Captura de tela mostrando a seção de definição de link](../assets/workflow-enrichment-link.png)

1. Na lista suspensa **Tipo de relação**, escolha o tipo de link que deseja criar.

1. Identifique o target ao qual deseja vincular o conjunto principal:

   * Para vincular uma tabela existente no banco de dados, escolha **[!UICONTROL Esquema de banco de dados]** e selecione a tabela desejada no campo **[!UICONTROL Esquema de destino]**.
   * Para vincular com dados da transição de entrada, escolha **Esquema temporário** e selecione a transição cujos dados você deseja usar.

1. Defina os critérios de reconciliação para corresponder os dados do conjunto principal com o esquema vinculado. Há dois tipos de associações disponíveis:

   * **Junção simples**: Select um atributo específico para corresponder aos dados dos dois esquemas. Clique em **Adicionar junção** e selecione os atributos **Source** e **Destino** para usar como critérios de reconciliação.
   * **Junção avançada**: crie uma junção usando condições avançadas. Clique em **Adicionar junção** e clique no botão **Criar condição** para abrir o modelador de consulta.

Um exemplo de fluxo de trabalho usando links está disponível na seção [Exemplos](#link-example).

## Enriquecer com dados do banco de dados externo {#external-data}

As atividades **Enrichment** e **Build audience** (tipo de consulta) permitem adicionar campos de uma tabela armazenada em um banco de dados externo, usando uma conta externa **[!UICONTROL Federated Data Access (FDA)]**. [Saiba como configurar uma conta externa](../../administration/create-external-account.md).

>[!NOTE]
>
>Somente uma junção simples está disponível para reconciliar campos de banco de dados externos. Condições de associação avançadas não são suportadas para este tipo de enriquecimento.

Para adicionar campos de banco de dados externos, siga estas etapas:

1. Na seção **[!UICONTROL Enrichment data]** do painel de atividades, clique em **[!UICONTROL Adicionar campo de banco de dados externo]**.
1. Select a conta externa FDA a ser usada e, em seguida, procure ou insira o nome da tabela que deseja usar.
1. Select as colunas necessárias e clique em **Adicionar**.

   ![Captura de tela mostrando o botão do banco de dados externo](../assets/workflow-enrichment8.png)

1. Na seção **[!UICONTROL Critérios de reconciliação]**, defina o atributo **[!UICONTROL Source]** e a coluna externa **[!UICONTROL Destino]** para reconciliar dados. Você pode adicionar várias associações clicando em **[!UICONTROL Adicionar associação]**.

1. No menu suspenso **[!UICONTROL Dados coletados]**, escolha como as linhas correspondentes serão coletadas:

   * **[!UICONTROL Coletar todas as linhas]**: recupera todas as linhas correspondentes.
   * **[!UICONTROL Limitar o número de linhas]**: recupera até um número de linhas que você definir. Ativar **[!UICONTROL Habilitar classificação]** para definir a ordem usada para decidir quais linhas serão mantidas.
   * **[!UICONTROL Linha única (especialista)]**: otimiza a consulta presumindo que haja uma única linha correspondente. Se essa suposição não estiver correta, o resultado pode ser falho (dados ausentes ou duplicados).
   * **[!UICONTROL Linhas agregadas]**: use esta opção quando as colunas coletadas já contiverem valores agregados, como uma contagem ou uma média.
   * **[!UICONTROL Mesclar]**: mescla as linhas correspondentes em um único resultado.

   >[!NOTE]
   >
   >Para as opções **[!UICONTROL Limitar o número de linhas]** e **[!UICONTROL Mesclar]**, você pode ativar **[!UICONTROL Habilitar classificação]** para definir a ordem usada para decidir quais linhas serão mantidas ou definir a ordem de mesclagem.

1. Opcionalmente, clique em **[!UICONTROL Criar filtro]** para filtrar os dados externos usando o modelador de consultas. [Saiba como trabalhar com o modelador de consultas](../../query/query-modeler-overview.md).

   ![Captura de tela mostrando a configuração do banco de dados externo](../assets/workflow-enrichment8.png)

Os campos adicionados são rotulados usando o nome da atividade e o nome da tabela.

## Reconciliação dos dados {#reconciliation}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_reconciliation"
>title="Reconciliação"
>abstract="A atividade **Enriquecimento** pode ser usada para reconciliar dados do esquema de banco de dados do Campaign com dados de outro esquema ou com dados provenientes de um esquema temporário, como os carregados por meio de uma atividade Carregar arquivo. Este tipo de link define uma reconciliação em direção a um registro exclusivo. O Adobe Campaign cria um link para uma tabela de destino adicionando uma chave estrangeira para armazenar uma referência ao registro exclusivo."

A atividade **Enriquecimento** pode ser usada para reconciliar dados do esquema de banco de dados do Campaign com dados de outro esquema ou com dados provenientes de um esquema temporário, como os carregados por meio de uma atividade Carregar arquivo. Este tipo de link define uma reconciliação em direção a um registro exclusivo. O Adobe Campaign cria um link para uma tabela de destino adicionando uma chave estrangeira para armazenar uma referência ao registro exclusivo.

Por exemplo, é possível usar essa opção para reconciliar o país de um perfil, que é especificado em um arquivo carregado, com um dos países disponíveis na tabela dedicada do banco de dados do Campaign.

Siga as etapas para configurar uma atividade **Enriquecimento** com um link de reconciliação:

1. Clique no botão **Adicionar link** na seção **Reconciliação**.
1. Identifique os dados com os quais deseja criar um link de reconciliação.

   * Para criar um link de reconciliação com dados do banco de dados do Campaign, selecione **Esquema de banco de dados** e escolha o esquema onde o destino está armazenado.
   * Para criar um link de reconciliação com dados provenientes da transição de entrada, selecione **Esquema temporário** e escolha a transição de fluxo de trabalho onde os dados de destino são armazenados.

1. Os campos **Rótulo** e **Nome** são preenchidos automaticamente com base no esquema de destino selecionado. Você pode alterar os valores deles, se necessário.

1. Na seção **Critérios de reconciliação**, especifique como deseja reconciliar dados das tabelas de origem e de destino:

   * **Junção simples**: reconcilie um campo específico da tabela de origem com outro campo na tabela de destino. Para fazer isso, clique no botão **Adicionar junção** e especifique os campos **Source** e **Destino** a serem usados para a reconciliação.

     >[!NOTE]
     >
     >Você pode usar um ou mais critérios de **associação simples**, caso em que todos eles devem ser verificados para que os dados possam ser vinculados.

   * **Junção avançada**: use o modelador de consultas para configurar os critérios de reconciliação. Para fazer isso, clique no botão **Criar condição** e defina seus critérios de reconciliação criando sua própria regra usando as operações AND e OR.

O exemplo abaixo mostra um fluxo de trabalho configurado para criar um link entre a tabela de destinatários do banco de dados do Adobe Campaign e uma tabela temporária gerou uma atividade **Carregar arquivo**. Neste exemplo, a atividade Enrichment reconcilia ambas as tabelas usando o endereço de email como critério de reconciliação.

![](../assets/enrichment-reconciliation.png)

## Adicionar ofertas {#add-offers}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_offer_proposition"
>title="Apresentação da oferta"
>abstract="A atividade Enriquecimento permite adicionar ofertas para cada perfil."

A atividade **[!UICONTROL Enrichment]** permite adicionar ofertas para cada perfil.

Para fazer isso, siga as etapas para configurar uma atividade de **[!UICONTROL Enriquecimento]** com uma oferta:

1. Na atividade **[!UICONTROL Enriquecimento]**, na seção **[!UICONTROL Apresentação da oferta]**, clique no botão **[!UICONTROL Adicionar oferta]**

   ![](../assets/enrichment-addoffer.png)

1. Você tem duas opções para a seleção da oferta:

   * **[!UICONTROL Procure a melhor oferta na categoria]**: marque esta opção e especifique os parâmetros de chamada do mecanismo de oferta (espaço de oferta, categoria ou tema(s), data de contato, número de ofertas a serem mantidas). O mecanismo calculará as melhores ofertas para adicionar de acordo com esses parâmetros. Recomendamos completar o campo Category ou o campo Theme, em vez de ambos ao mesmo tempo.

     ![](../assets/enrichment-bestoffer.png)

   * **[!UICONTROL A predefined offer]**: marque esta opção e especifique um espaço de ofertas, uma oferta específica e uma data de contato para configurar diretamente a oferta que deseja adicionar, sem chamar o mecanismo de oferta.

     ![](../assets/enrichment-predefinedoffer.png)

1. Depois de selecionar sua oferta, clique no botão **[!UICONTROL Confirmar]**.

Agora você pode usar a oferta na atividade de delivery.

### Uso das ofertas da atividade Enrichment

Em um workflow, se quiser usar as ofertas obtidas de uma atividade de enriquecimento no delivery, siga as etapas abaixo:

1. Abra a atividade de delivery e acesse a edição de conteúdo. Clique no botão **[!UICONTROL Configurações de ofertas]** e selecione na lista suspensa o **[!UICONTROL Espaço de ofertas]** correspondente à sua oferta.
Se quiser exibir somente as ofertas da atividade de enriquecimento, defina o número de **[!UICONTROL Propositions]** como 0 e salve as modificações.

   ![](../assets/offers-settings.png)

1. No designer de email, ao adicionar uma personalização com ofertas, clique no ícone **[!UICONTROL Propositions]** para exibir a(s) oferta(s) obtida(s) da atividade **[!UICONTROL Enrichment]**. Abra a oferta que deseja escolher clicando nela.

   ![](../assets/offers-propositions.png)

   Acesse **[!UICONTROL Funções de renderização]** e escolha **[!UICONTROL Renderização do HTML]** ou **[!UICONTROL Renderização do texto]** de acordo com suas necessidades.

   ![](../assets/offers-rendering.png)

>[!NOTE]
>
>Se você optar por ter mais de uma oferta na atividade **[!UICONTROL Enriquecimento]** na opção **[!UICONTROL Número de ofertas a serem mantidas]**, todas as ofertas serão exibidas ao clicar no ícone **[!UICONTROL Propositions]**.

## Exemplos {#example}

### Atributo único de enriquecimento {#single-attribute}

Nesse caso, estamos apenas adicionando um atributo único de enriquecimento, por exemplo, a data de nascimento. Siga estas etapas:

1. Clique no campo **Atributo**.
1. Selecione um campo simples da dimensão de direcionamento (data de nascimento, em nosso exemplo).
1. Clique em **Confirmar**.

![](../assets/workflow-enrichment2.png)

### Link de coleção {#collection-link}

Neste caso de uso mais complexo, selecionaremos um link de coleção, que é um link com uma cardinalidade 1-N entre tabelas. Vamos recuperar as três compras mais recentes que custam menos de US$ 100. Para isso, é necessário definir:

* um atributo de enriquecimento: o campo **Price**
* o número de linhas a serem recuperadas: 3
* um filtro: filtrar itens que custam mais de US$ 100
* uma classificação: classificação decrescente no campo **Data do pedido**.

#### Adicionar o atributo {#add-attribute}

É aqui que você seleciona o link de coleção para usar como dados de enriquecimento.

1. Clique no campo **Atributo**.
1. Clique em **Exibir atributos avançados**.
1. Select o campo **Preço** da tabela **Compras**.

<!-- ![](../assets/workflow-enrichment3.png) -->

#### Definir as configurações de coleção{#collection-settings}

Em seguida, defina como os dados são coletados e o número de registros a serem recuperados.

1. Selecione **Coletar dados** no menu suspenso **Selecione como os dados são coletados**.
1. Digite &quot;3&quot; no campo **Linhas a serem recuperadas (Colunas a serem criadas)**.

![](../assets/workflow-enrichment4bis.png)

Se quiser, por exemplo, obter o valor médio das compras de um cliente, selecione **Dados agregados** em vez disso, e depois selecione **Média** no menu suspenso **Função de agregação**.

Use os campos **Rótulo** e **Alias** do seu atributo para torná-lo mais compreensível, como mostrado abaixo.

![](../assets/workflow-enrichment5bis.png)

#### Definir os filtros{#collection-filters}

Aqui, definimos o valor máximo do atributo de enriquecimento. Filtramos itens maiores que US$ 100. [Saiba como trabalhar com o modelador de consultas](../../query/query-modeler-overview.md)

1. Clique em **Criar filtros**.
1. Adicione os dois filtros a seguir: **Preço** existe E **Preço** é menor que 100. O primeiro filtra os valores NULL, pois seriam exibidos como o maior valor.
1. Clique em **Confirmar**.

![](../assets/workflow-enrichment6bis.png)

#### Definir a classificação{#collection-sorting}

Agora precisamos aplicar a classificação para recuperar as três compras **mais recentes**.

1. Ative a opção **Habilitar classificação**.
1. Clique no campo **Atributo**.
1. Selecione o campo **Data do pedido**.
1. Clique em **Confirmar**.
1. Selecione **Decrescente** no menu suspenso **Classificar**.

![](../assets/workflow-enrichment7bis.png)

### Enriquecimento com dados vinculados {#link-example}

O exemplo abaixo mostra um fluxo de trabalho configurado para criar um link entre duas transições. A primeira transição é direcionada aos dados do perfil usando uma atividade **Query**, enquanto a segunda transição inclui dados de compra armazenados em um arquivo carregado por meio de uma atividade Load file.

![](../assets/enrichment-uc-link.png)

* A primeira atividade **Enrichment** vincula o conjunto principal (dados da atividade **Query**) ao esquema da atividade **Load file**. Isso nos permite corresponder cada perfil direcionado pelo query com os dados de compra correspondentes.

  ![](../assets/enrichment-uc-link-purchases.png)

* Uma segunda atividade **Enrichment** é adicionada para enriquecer dados da tabela de fluxo de trabalho com os dados de compra provenientes da atividade **Load file**. Isso nos permite usar esses dados em outras atividades do, por exemplo, para personalizar mensagens enviadas aos clientes com informações sobre suas compras.

  ![](../assets/enrichment-uc-link-data.png)

