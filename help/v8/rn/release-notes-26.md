---
title: Notas de versão anteriores da interface do Campaign v8 Web
description: Versões de 2026 da interface do Campaign Web
exl-id: 40735c57-94ae-4646-8c3d-68197569fbd4
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '2286'
ht-degree: 98%
---
# Notas de versão de 2026 {#2026-release}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como usar as atualizações da Interface do Usuário da Web do Adobe Campaign 2026, começando com a atividade de fluxo de trabalho Aprovação, controles de rastreamento abertos e a exibição de lista de programas dedicados, para se beneficiar de cada versão.

>[!ENDSHADEBOX]

Esta página lista todas as alterações e melhorias disponíveis nas **versões de 2026**. As notas de versão mais recentes estão disponíveis [nesta página](release-notes.md).

## Versão de agosto de 2026 {#26-8-release}

_18 de agosto de 2026_

### Novos recursos {#26-8-features}

<table>
<thead>
<tr>
<th><strong>Atividade de fluxo de trabalho de aprovação</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>A atividade de fluxo de trabalho <strong>Aprovação</strong>, anteriormente disponível apenas no Console do cliente, agora está disponível na interface do usuário do Campaign Web. Atribua a tarefa a um grupo ou operador individual, personalize o título da notificação e a mensagem e defina as respostas possíveis (por exemplo, Sim/Não) como ramificações de saída.</p>
<p>Para obter mais informações, consulte a <a href="../workflows/activities/approval.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

### Aprimoramentos {#26-8-improvements}

* **Abre o rastreamento**: agora você pode habilitar ou desabilitar a abertura de rastreamento diretamente na interface do usuário do Campaign Web. Isso ajuda você a cumprir os regulamentos de proteção dos dados. [Leia mais](../advanced-settings/delivery-settings.md#tracking-tab)
* **Exibição da lista de programas**: os programas agora estão listados em uma exibição dedicada, semelhante a campanhas, entregas e fluxos de trabalho. Você pode procurar programas existentes e criar novos diretamente nessa exibição. [Leia mais](../administration/plans-programs.md#create-program)
* **Configuração de esquema personalizado**: na seção **Dados da ação**, agora é possível desativar a ação **Duplicar** nos registros de um esquema personalizado. [Leia mais](../administration/schemas-action-data.md#action-data)
* **Filtros personalizados**: no editor de esquemas, agora é possível restringir os valores disponíveis no seletor de um filtro personalizado do tipo link, usando a nova caixa de diálogo **Configurações de link**. [Leia mais](../administration/schemas-custom-filters.md#settings)
* **Validação de esquema**: agora é possível validar a estrutura de um esquema diretamente no editor de esquemas, usando o novo botão **Verificar**. [Leia mais](../administration/schemas-create-publish.md#create-new)
* **Segurança da pasta**: as ações disponíveis em uma pasta agora são consistentemente controladas pelos direitos do operador, correspondendo ao comportamento do Console do cliente. [Saiba mais](../get-started/work-with-folders.md#about-folders).
  <!--* **Workflow and delivery templates (only msf???)**: When creating a new workflow or delivery, you must now explicitly select a template. A default template is no longer applied automatically.-->

## Versão de julho de 2026 {#26-7-release}

_28 de julho de 2026_

### Novos recursos {#26-7-features}

<table>
<thead>
<tr>
<th><strong>Gerenciamento de ofertas</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Agora você pode gerenciar ofertas de ponta a ponta diretamente pela Interface do usuário do Campaign Web. Configure ambientes e espaços de oferta, crie seu catálogo de oferta e categorias, crie ofertas com regras de elegibilidade e pesos de prioridade, bem como aprove e implante as ofertas para uso em suas entregas. As configurações avançadas permanecem disponíveis no Console do cliente.</p>
<p>Para obter mais informações, consulte a <a href="../offers/gs-offer-management.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Configuração da marca</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Agora, os administradores técnicos podem criar e configurar marcas diretamente na interface do usuário do Campaign Web, sem usar o Console do cliente. Todas as configurações da marca, incluindo identidade, subdomínio e protocolos, parâmetros de cabeçalho de email e parâmetros de rastreamento de URL, agora estão disponíveis na interface da Web.</p>
<p>Para obter mais informações, consulte a <a href="../administration/branding/branding-configure.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Recursos públicos no Designer de email</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Ao adicionar imagens a seus emails, agora você pode selecionar <strong>recursos públicos</strong>. Isso permite escolher uma imagem já disponível em sua instância do Adobe Campaign, como um arquivo importado anteriormente no Designer de email ou um recurso público carregado do Console do cliente.</p>
<p>Para obter mais informações, consulte a <a href="../email/content-components.md#image">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Atividade de fluxo de trabalho Carregamento de dados (RDBMS)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>A atividade <strong>Carregamento de dados (RDBMS)</strong> agora está disponível na interface do usuário do Campaign Web. Use essa atividade para carregar dados diretamente de um banco de dados relacional externo em seu fluxo de trabalho. Os dados extraídos estão disponíveis em todo o fluxo de trabalho e podem ser usados para direcionamento, enriquecimento ou processamento de dados adicional.</p>
<p>Para obter mais informações, consulte a <a href="../workflows/activities/data-loading-rdbms.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Páginas dinâmicas do JavaScript</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>As páginas JavaScript dinâmicas (JSSP) permitem criar páginas do lado do servidor que geram conteúdo dinâmico quando acessadas por um URL, como APIs personalizadas, exportações ou lógica de aplicativo web. Agora você pode criar, modificar, duplicar e excluir essas páginas diretamente da interface do usuário do Campaign Web.</p>
<p>Para obter mais informações, consulte a <a href="../administration/dynamic-javascript-pages.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

### Aprimoramentos {#26-7-improvements}

* As seguintes melhorias foram realizadas na **configuração de esquema personalizado**:
  * A nova seção **Dados de ação** permite restringir as ações disponíveis nos registros de um esquema personalizado, independentemente das regras de segurança configuradas em pastas individuais. [Leia mais](../administration/schemas-action-data.md)
  * **Filtros personalizados** foram adicionados à seção **Configuração da lista de inventário**. Eles permitem escolher quais atributos são exibidos como campos de acesso rápido no painel de filtros da visualização de lista. [Leia mais](../administration/schemas-custom-filters.md)

* As seguintes melhorias foram feitas nos **fluxos de trabalho**:
  * A exclusão de uma atividade de fluxo de trabalho agora é mais flexível. Quando a atividade tem atividades subsequentes, você pode escolher entre excluir todas, excluir apenas a atividade selecionada ou excluí-la mantendo suas atividades subsequentes em uma nova ramificação. [Leia mais](../workflows/orchestrate-activities.md#delete-activity)
  * Agora você pode desconectar uma transição entre duas atividades de fluxo de trabalho sem excluir nenhuma delas. Isso permite reorganizar um diagrama de fluxo de trabalho, por exemplo, para separar temporariamente um grupo de atividades que você deseja manter, sem precisar excluí-las e recriá-las. [Leia mais](../workflows/orchestrate-activities.md#disconnect-transition)
  * Agora, barras de rolagem horizontais e verticais são exibidas ao redor da tela de fluxo de trabalho, permitindo navegar por fluxos de trabalho grandes arrastando diretamente para a área que deseja visualizar. [Leia mais](../workflows/orchestrate-activities.md)
  * Ao salvar ou iniciar/reiniciar um fluxo de trabalho, um aviso será exibido se outro usuário tiver modificado o fluxo de trabalho na interface da Web ou no Console do cliente desde que você o abriu. Você pode optar por substituir as outras alterações pela sua, recarregar o fluxo de trabalho para obter a versão mais recente ou cancelar.

* **Endereço de email do remetente**: agora é possível restringir o campo **De email** de suas entregas a uma lista predefinida de endereços, usando a opção **NmsDelivery_senderAddressMask**. [Leia mais](../administration/options.md#restrict-sender-address)
* **Mensagens de erro de logon** foram aprimoradas: quando uma tentativa de logon falha, a interface da Web agora exibe uma mensagem de erro mais específica para vários cenários (por exemplo, quando o usuário não tem uma zona de segurança atribuída ou seu endereço IP é restrito).

## Versão de junho de 2026 {#26-6-release}

_16 de junho de 2026_

### Aprimoramentos {#26-6-improvements}

<!--
* Technical administrators can now create and configure brands directly from the Campaign Web User Interface, without using the Client Console. All brand settings, including identity, subdmain and protocols, email header parameters and URL tracking parameters, are now available in the Web UI. <!-- [Learn more](../administration/branding/branding-configure.md)
-->

* Agora é possível exportar dados de qualquer tela de listas, incluindo logs de rastreamento. Encontre sua lista e simplesmente clique no botão de exportação. A exportação inclui as linhas carregadas no momento e leva em conta as colunas exibidas na tela e em quaisquer pesquisas ou filtros ativos. [Saiba mais](../get-started/list-filters.md)

* As atividades de fluxo de trabalho **Desduplicação** e **Fim** agora oferecem suporte a várias transições de entrada. Quando houver mais de uma transição de entrada disponível, use a seção **Conjuntos para unir** nas propriedades da atividade
para selecionar quais transições conectar. Saiba mais nestas páginas: [Desduplicação](../workflows/activities/deduplication.md), [Fim](../workflows/activities/end.md)

* Parâmetros avançados agora estão expostos na seção **Dados de enriquecimento** das atividades de fluxo de trabalho **Criar público-alvo** (tipo de consulta) e **Enriquecimento**. Esses parâmetros permitem ajustar com precisão como os dados de enriquecimento são criados, incluindo agrupamento, desduplicação, tratamento da chave primária e dados do evento de entrada. [Saiba mais](../workflows/activities/enrichment.md)

<!--
* Delivery templates now allow you to define a time zone in the Schedule settings.
-->

## Versão de abril de 2026 {#26-4-release}

_29 de abril de 2026_

### Melhoria {#26-4-improvement}

A seção **Dados de enriquecimento** já está disponível na atividade de fluxo de trabalho **Criar público-alvo** (tipo de consulta). Você pode exibir, adicionar, editar e remover **dados adicionais** diretamente da interface web do Campaign. Como na atividade de **Enriquecimento**, você pode adicionar atributos de enriquecimento único, links de coleção e expressões.

[Saiba mais](../workflows/activities/build-audience.md)

## Versão de março de 2026 {#26-3-release}

24 de _março_ de 2026

### Novos recursos {#26-3-features}

<table>
<thead>
<tr>
<th><strong>Criação de esquema (GA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>O recurso de criação de esquema agora está disponível para todos os clientes (GA). Esse recurso permite criar e gerenciar esquemas diretamente na interface do Campaign Web. Você pode criar novas tabelas, estender esquemas existentes e criar formulários personalizados. Você pode definir estruturas de dados personalizadas para atender às suas necessidades comerciais específicas sem precisar acessar o Console do cliente.</p>
<p>Para obter mais informações, consulte a <a href="../administration/schemas.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Temas no Designer de email (LA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Os temas proporcionam uma experiência de criação de emails aprimorada, permitindo que você defina estilos de tema reutilizáveis que se adéquem às diretrizes da sua marca. Agora você pode usar variáveis de tema nos fragmentos, garantindo um estilo consistente em todos os seus modelos de email. Esse recurso permite que você crie emails mais rapidamente com módulos predefinidos que agrupam elementos de conteúdo, como títulos, descrições, imagens e links, mantendo a consistência da marca.</p>
<p>Observação: esse recurso só está disponível para um conjunto de organizações (disponibilidade limitada) e será implantado globalmente em uma versão futura.</p>
<p>Para obter mais informações, consulte a <a href="../email/apply-email-themes.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Integração de modelos personalizados do Firefly e modelos de geração de imagens de terceiros</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Permita a integração perfeita de modelos padrão e personalizados do Firefly, bem como de modelos de imagem de terceiros aprovados, para oferecer maior flexibilidade, controle e alinhamento com a marca na geração de imagens.</p>
<p>Escolha o modelo certo para suas necessidades:</p>
<ul><li> <strong>Modelo da Adobe</strong> (desenvolvido pelo Firefly Image Model 4) para geração imediata de imagens sem configuração adicional</li><li> <strong>Modelo de parceiro</strong> (desenvolvido por Gemini 2.5 Flash) para recursos especializados</li><li><strong>Modelos personalizados</strong> (modelos específicos para cada marca, treinados com seus próprios recursos) para uma geração de conteúdo que se alinhe perfeitamente à identidade, ao estilo e às diretrizes visuais da sua marca.</li></ul>
<p>Para obter mais informações, consulte a <a href="../content/generative-models.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Atividade de entrega automatizada</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>A atividade de fluxo de trabalho <strong>Entrega automatizada</strong> já está disponível na paleta de fluxos de trabalho. Você pode usá-la para criar ou executar ações de entrega (preparar, enviar uma prova, preparar e iniciar etc.) diretamente do seu fluxo de trabalho. Selecione uma entrega existente criada fora do fluxo de trabalho para reutilizá-la em todas as execuções, ou crie uma nova entrega a partir de um modelo sempre que a atividade for executada.</p>
<p><img src="assets/do-not-localize/workflow-automated-delivery.gif"/></p>
<p>Para obter mais informações, consulte a <a href="../workflows/activities/automated-delivery.md">documentação detalhada.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Várias ramificações de fluxo de trabalho e atividade Associação</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>

<p>Agora há suporte para <strong>várias ramificações</strong>. Em vez de usar uma <strong>Bifurcação</strong>, você pode clicar em <strong>Adicionar ramificação</strong> na barra de ferramentas. A atividade <strong>AND-join</strong> também foi aprimorada. Agora ela é uma atividade de <strong>Associação</strong> genérica que permite escolher entre as opções de associação AND e OR.</p>
<p><img src="assets/do-not-localize/workflow-branches-join.gif"/></p>
<p>Para obter mais informações, consulte as páginas da documentação <a href="../workflows/orchestrate-activities.md#toolbar">Orquestrar atividades</a> e <a href="../workflows/activities/join.md">Associação</a>.</p>
</td>
</tr>
</tbody>
</table>

### Aprimoramentos {#26-3-improvements}

* A atividade de fluxo de trabalho **Iniciar** foi adicionada para melhorar a compatibilidade com o Console do cliente. Esta atividade é opcional e não é incluída por padrão nos novos fluxos de trabalho. No entanto, ela é adicionada automaticamente aos fluxos de trabalho existentes.
  [Saiba mais](../workflows/activities/about-activities.md#flow-control)
* O campo de seleção de fuso horário nas configurações de **Programação** de uma entrega foi movido para baixo do campo **Data de contato**. [Saiba mais](../msg/create-deliveries.md#gs-schedule)

## Versão de fevereiro de 2026 {#26-2-release}

_17 de fevereiro de 2026_

### Novos recursos {#26-2-features}

<!--
table>
<thead>
<tr>
<th><strong>Delivery scheduling compute process</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>You can now use a delivery scheduling compute process similar to the one available in Adobe Campaign Standard. This feature allows you to calculate sending dates based on recipient timezones, enabling you to send communications at the optimal time for each recipient. This is particularly useful for organizations operating across multiple timezones, as it allows you to target regions with different timezones using a single delivery configuration.</p>
<p>For more information, refer to the detailed documentation.</p>
</td>
</tr>
</tbody>
</table
-->

<!--
table>
<thead>
<tr>
<th><strong>Themes in the Email Designer (Beta)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Themes provide an improved authoring experience for emails by allowing you to define reusable theme styles that fit your brand guidelines. You can now use theme variables in fragments, ensuring consistent styling across your email templates. This feature enables you to build emails faster with predefined modules that abstract content elements such as titles, descriptions, images, and links, while maintaining brand consistency.</p>
<p>For more information, refer to the detailed documentation.</p>
</td>
</tr>
</tbody>
</table
-->

<table>
<thead>
<tr>
<th><strong>Visualização de linha do tempo no inventário da campanha</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>O inventário da campanha agora inclui uma visualização de Linha do tempo que permite visualizar e gerenciar campanhas ao longo do tempo: alterne entre a lista e a linha do tempo, navegue por semana, mês ou dia, use o botão Hoje para ir até a data atual e abra os detalhes da campanha (status, fluxos de trabalho, entregas) no painel à direita, com os mesmos filtros e opções de pesquisa da visualização em lista.</p>
<p>Para obter mais informações, consulte a <a href="../campaigns/manage-campaigns.md#timeline">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Criação de esquema (Disponibilidade limitada ou LA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Agora você pode criar e gerenciar esquemas diretamente da interface do Campaign Web. Esse recurso permite criar novas tabelas, estender esquemas existentes e criar formulários personalizados. Você pode definir estruturas de dados personalizadas para atender às suas necessidades comerciais específicas sem precisar acessar o Console do cliente.</p>
<p>Observação: esse recurso só está disponível para um conjunto de organizações (disponibilidade limitada) e será implantado globalmente em uma versão futura.</p>
<p>Para obter mais informações, consulte a <a href="../administration/schemas.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<!--

### Improvement {#26-2-improvements}

* Brand guidelines now include a Colors section that defines standards for your brand's color system, ensuring consistent use of primary, secondary, accent, and neutral colors across all experiences. 
[Learn more](../content/brands-personalize.md)
-->

## Versão de janeiro de 2026 {#26-1-release}

_27 de janeiro de 2026_

### Novos recursos {#26-1-features}

<table>
<thead>
<tr>
<th><strong>Recursos de entrega multilíngue (GA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>O recurso entrega multilíngue agora está disponível para todos os clientes (Disponibilidade geral ou GA). Esse recurso permite enviar várias mensagens em diferentes idiomas na interface do Adobe Campaign Web. Você pode escolher o idioma padrão da sua entrega, bem como os diferentes idiomas nos quais a entrega pode ser enviada. Você também pode visualizar essas entregas nos idiomas escolhidos. 
<p>Para obter mais informações, consulte a <a href="../msg/multilingual.md">documentação detalhada</a>.</p>
<p>As seguintes melhorias foram realizadas nas notificações por push multilíngues:</p>
<ul>
<li>Agora é possível preencher rapidamente todas as variantes de idioma fazendo upload de um arquivo CSV com seu conteúdo multilíngue. <a href="../msg/multilingual.md#csv-upload">Leia mais</a>
</li>
<li>Agora há suporte para notificações por push avançadas.</li>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Enriquecimento de perfil em mensagens transacionais (GA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>O recurso de enriquecimento de perfil em mensagens transacionais agora está disponível para todos os clientes (GA). Além de emails, agora também há suporte para SMS e notificações por push. Esse recurso permite personalizar mensagens transacionais vinculando campos do banco de dados do Adobe Campaign ao conteúdo da mensagem. Você pode selecionar mapeamentos de destino, colunas de enriquecimento e uma chave de reconciliação para garantir uma personalização precisa e em tempo real, mantendo os limites de desempenho.</p>
<p>Para obter mais informações, consulte a <a href="../transactional-messaging/profile-enrichment.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Cópias online e de idioma do Adobe Experience Manager</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>A integração de conteúdo do Adobe Experience Manager permite acessar diretamente no Campaign todas as cópias de idioma e cópias online criadas no Adobe Experience Manager ao gerar entregas. Você pode atualizar o conteúdo em tempo real para obter as versões mais recentes do Adobe Experience Manager. Essa integração elimina a sincronização manual de conteúdo entre o Adobe Experience Manager e o Campaign, simplificando o fluxo de trabalho das suas campanhas multilíngues.</p>
<p>Para obter mais informações, consulte a <a href="../integrations/aem-multilingual.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Experimentos de conteúdo - Teste A/B</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Os experimentos de conteúdo no Adobe Campaign Web permitem definir diversas variantes de entrega para testes A/B, a fim de avaliar qual delas apresenta melhor desempenho para o seu público-alvo. Você pode variar o conteúdo da entrega, o assunto ou o remetente para testar diferentes versões e determinar qual variante produz os melhores resultados. Você pode realizar testes A/B em vários elementos de email, como linha de assunto, nome do remetente e conteúdo do corpo do email.</p>
<p>Para obter mais informações, consulte a <a href="../email/ab-testing.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Atividade de entrega contínua</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>A atividade de entrega contínua permite adicionar novos destinatários a uma entrega já existente. Esse tipo de entrega evita a necessidade de criar uma nova entrega a cada vez, tornando o processo mais eficiente para alertas ou notificações de baixo volume que são enviados conforme necessário. Uma entrega contínua cria uma única instância de entrega. Todos os logs de entrega (broadLog) e logs de rastreamento fazem referência a esta única entrega, simplificando o monitoramento e os relatórios.</p>
<p>Para obter mais informações, consulte a <a href="../workflows/activities/continuous-delivery.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Gerenciamento de aprovação da campanha</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>O processo de aprovação ajuda a coordenar as diversas partes interessadas e garante o controle de qualidade antes do envio das entregas. Utilize o processo de aprovação quando sua organização precisar da validação de diferentes equipes, como gerentes de marketing que precisam revisar conteúdo ou analistas de dados que precisam validar públicos-alvo.</p>
<p>Para obter mais informações, consulte a <a href="../campaigns/campaign-approvals.md">documentação detalhada</a>.</p>
</td>
</tr>
</tbody>
</table>

### Aprimoramentos {#26-1-improvements}

* Os relatórios dinâmicos agora oferecem suporte a notificações por push e SMS. [Saiba mais](../reporting/dynamic-reporting/get-started-reporting.md)
* Filtros predefinidos - Uma nova opção chamada “Filtro compartilhado” permite disponibilizar um filtro predefinido para outros usuários da sua organização. [Saiba mais](../get-started/predefined-filters.md#share-filter)
* Os campos de personalização criados no Adobe Experience Manager, como Nome, Email, Data e Endereço, agora estão incluídos e disponíveis ao usar modelos de conteúdo.
* A avaliação da qualidade do conteúdo agora verifica questões relacionadas à legibilidade, coesão e eficácia, independentemente das diretrizes da marca, identificando mensagens pouco claras, tom inconsistente ou lacunas estruturais. [Saiba mais](../content/brands-score.md)
