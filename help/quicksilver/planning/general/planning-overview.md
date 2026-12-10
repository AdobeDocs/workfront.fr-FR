---
title: Commencer à utiliser la planification Adobe Workfront
description: La planification Adobe Workfront est une nouvelle fonctionnalité d’Adobe Workfront. Elle vous permet de créer des espaces de travail personnalisés pour établir des processus opérationnels qui correspondent aux exigences de chaque division de votre société.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: b1d6e0b3-e6d4-46d1-a6a2-4b8b73f7d3f7
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/EXDQUUA9-OKoA8Yj3de1TnanFEgXfKPvP8ksBGChiSI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1347'
ht-degree: 62%
---
# Commencer à utiliser la planification Adobe Workfront

<!--

this article is linked to the WF Planning landing page - do not change URL or move it; send the team a new URL after we add the redirects for this page

-->

<!--do not use the snippet for IMPORTANT as it links to this article-->

<!--

<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

-->

>[!IMPORTANT]
>
>Les informations de cet article se rapportent à Adobe Workfront Planning. Workfront Planning est un produit autonome ou une fonctionnalité d’Adobe Workfront achetée en plus.
>
>
>Cet article contient des informations générales sur Workfront Planning lorsque les clients achètent également un Workfront ou un package de workflow.
>
>Pour obtenir la liste complète des articles contenant de la documentation pour Workfront Planning, consultez [Informations générales et index des articles pour Adobe Workfront Planning](/help/quicksilver/planning/planning-information.md).
>
>Pour plus d&#39;informations sur Workfront Planning en tant que produit autonome, consultez [Prise en main d&#39;Adobe Workfront Planning en tant que produit autonome](/help/quicksilver/planning/planning-sta/planning-sta-overview.md).


## Disponibilité de Workfront Planning

<!--
the bullets repeat in the "Access needed for Planning STA" article
-->

Workfront Planning est accessible lorsque votre entreprise achète l’un des packages Workfront suivants :

* Workfront Workflow et Workfront Planning ont été achetés ensemble. Chaque utilisateur de l’organisation dispose d’une licence Workflow et Planning. Tous les utilisateurs bénéficient ainsi d’un accès complet à toutes les fonctionnalités de Workfront pour les deux modules.

* Workflow Workfront pour tous les membres de votre organisation et Planification Workfront pour certains utilisateurs uniquement. Les utilisateurs bénéficient ainsi d&#39;un accès complet à toutes les fonctionnalités de Workflow et d&#39;un accès plus limité aux fonctionnalités de Planning pour les utilisateurs disposant d&#39;une licence Planning.

* Workfront Planning en tant que produit autonome pour les utilisateurs de votre entreprise. Les utilisateurs n’ont ainsi accès ni aux fonctionnalités de Workfront Workflow, ni aux fonctionnalités de Planning.

Pour plus d&#39;informations sur les fonctionnalités incluses dans Planning en tant que produit autonome, consultez [Prise en main d&#39;Adobe Workfront Planning en tant que produit autonome](/help/quicksilver/planning/planning-sta/planning-sta-overview.md).

## Présentation de la planification Adobe Workfront

Lorsqu’elle est achetée avec une licence de workflow, Adobe Workfront Planning est une fonctionnalité supplémentaire d’Adobe Workfront. La planification Workfront a pour objectif d’offrir une visibilité complète sur les détails opérationnels d’une entreprise et de répondre aux questions métier critiques à chaque étape du cycle de vie de la gestion du travail.

La planification Workfront peut répondre à des questions telles que :

* Combien de campagnes réalisons-nous dans la zone EMEA au quatrième trimestre ?
* Des audiences se chevauchent-elles entre des campagnes simultanées ?
* Quelle est l’efficacité actuelle des programmes de sensibilisation ?
  <!--* What do the assets look like for a particular campaign? Which of them must still be approved?-->

Pour répondre à ces questions, les dirigeantes et dirigeants doivent pouvoir disposer d’une solution offrant une vision globale de chaque étape de travail, de la planification à l’exécution en passant par la livraison et la mesure des résultats. Actuellement, les entreprises disposent d’outils qui peuvent couvrir certaines parties du processus, mais nombre d’entre eux ne sont pas bien en connectés à toutes les phases du travail et ne peuvent pas fournir de résultats fiables.

Voici quelques-unes des principales fonctionnalités :

* Résolvez le problème de la gestion du travail à toutes les étapes et pour toutes les parties prenantes qui participent au processus de travail.
* Personnaliser entièrement vos workflows, depuis le choix des types d’objets (ou d’enregistrements) utilisés par votre entreprise jusqu’à la configuration de la façon dont ces objets sont liés les uns aux autres.
* Lier des types d’objets provenant d’autres systèmes, créant ainsi un cadre cohérent pour tous vos processus.

## Activer la planification Workfront pour les utilisateurs et utilisatrices de votre instance Workfront

Une fois que votre entreprise a acheté un package Planification Workfront, en tant qu’administrateur ou administratrice Workfront, vous devez vous assurer que les éléments suivants sont en place avant que les utilisateurs et utilisatrices puissent accéder à la planification Workfront :

* Attribuez un modèle de mise en page incluant Planning aux utilisateurs avec un niveau d&#39;accès Contributeur ou Léger.

  La planification est activée par défaut pour les utilisateurs et utilisatrices standard et les administrateurs et administratrices système.

  Pour plus d’informations, voir [Personnaliser le menu principal à l’aide d’un modèle de mise en page](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-main-menu.md) et [Affecter des utilisateurs et utilisatrices à un modèle de mise en page](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/assign-users-to-layout-template.md).

* Attribuez aux utilisateurs des licences Workfront et Planning et des autorisations Workfront Planning qui leur permettraient d&#39;afficher ou de créer des objets dans Workfront Planning.

  Pour plus d’informations sur l’octroi de l’accès à la planification Workfront et sur l’autorisation d’utilisation à d’autres personnes, voir [Vue d’ensemble des accès à la planification Adobe Workfront](/help/quicksilver/planning/access/access-overview.md).

## Terminologie relative à la planification Workfront

Bien que la planification Workfront fasse partie de Workfront, il s’accompagne de concepts et de terminologie propres. Assurez-vous de connaître ces concepts avant de commencer à configurer la planification Workfront pour votre organisation.

Le cadre de la planification Workfront est entièrement personnalisable. Vous pouvez créer tous les types d’enregistrements, leurs attributs et tous les champs qui leur sont associés en fonction des besoins exacts de votre organisation.

Pour plus d&#39;informations, consultez [Présentation de la terminologie de Workfront Planning](/help/quicksilver/planning/general/planning-terminology.md).

<!--the content from this section was moved to the article linked above-->

## Localiser la planification Adobe Workfront

Pour localiser la planification Adobe, assurez-vous que votre organisation a accès à la planification Workfront et que l’administrateur ou l’administratrice du système ou du groupe a ajouté la zone Planification à votre menu principal. Pour plus d’informations, voir [Vue d’ensemble des accès à la planification Adobe](/help/quicksilver/planning/access/access-overview.md).

Pour localiser la planification Workfront :

1. Connectez-vous à Workfront.

{{step1-click-main-menu-shell-only}}

1. Cliquez sur **Planification** ![icône Planification](assets/planning-icon.png).

   La page principale de la planification Workfront s’ouvre.

   ![Administration de pages de destination de la planification](assets/planning-landing-page-admin.png)

   >[!TIP]
   >
   >    Votre administrateur ou administratrice Workfront peut ajouter la zone Planification à l’option Sélectionner une page de destination de votre modèle de mise en page. Vous pouvez ainsi ouvrir la planification dès que vous vous connectez à Workfront. Pour plus d’informations, voir [Personnaliser la page de destination à l’aide d’un modèle de mise en page](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-landing-page.md).

1. (Facultatif et le cas échéant) Si vous êtes administrateur ou administratrice Workfront, cliquez sur un des onglets suivants :
   * **Espaces de travail sur lesquels je me trouve** : affiche les espaces de travail que vous avez créés ou les espaces de travail partagés avec vous.
   * **Autres espaces de travail** : affiche tous les autres espaces de travail du système.

   Pour l’ensemble des autres utilisateurs et utilisatrices, tous les espaces de travail que vous avez créés ou partagés avec vous s’affichent dans la zone **Espaces de travail**.

1. (Facultatif et recommandé) Passez à certaines des actions suivantes pour créer votre structure de travail :

   1. Créez un espace de travail ou utilisez un modèle. Pour plus d’informations, voir [Créer des espaces de travail](/help/quicksilver/planning/architecture/create-workspaces.md).

   1. Ajoutez des sections au nouvel espace de travail. Pour plus d’informations, voir [Modifier les espaces de travail](/help/quicksilver/planning/architecture/edit-workspaces.md).
   1. Renommez les sections existantes dans le nouvel espace de travail.
   1. Ajoutez des types d’enregistrements au nouvel espace de travail. Pour plus d’informations, consultez la section [Créer des types d’enregistrement](/help/quicksilver/planning/architecture/create-record-types.md).

   1. Cliquez sur le nom d’un type d’enregistrement pour ouvrir la page du type d’enregistrement. Par défaut, la page du type enregistrement s’ouvre dans la vue Tableau.

      Vous pouvez également créer une vue Chronologie ou Calendrier. Pour plus d’informations, consultez la section [Gérer les vues d’enregistrement](/help/quicksilver/planning/views/manage-record-views.md).

   1. En mode Tableau, commencez à ajouter des enregistrements en ajoutant des lignes.

      Ou

      Commencez à ajouter des champs d’enregistrement en ajoutant des colonnes.

      Pour plus d’informations, voir les articles suivants :

      * [Créer des enregistrements](/help/quicksilver/planning/records/create-records.md)
      * [Créer des champs](/help/quicksilver/planning/fields/create-fields.md).

## Ressources supplémentaires pour Workfront Planning

* [Index des informations générales et des articles pour Adobe Workfront Planning](/help/quicksilver/planning/planning-information.md) : index de tous les articles contenant de la documentation sur Workfront Planning, regroupés par zone d’intérêt.
* [Prise en main d’Adobe Workfront Planning en tant que produit autonome](/help/quicksilver/planning/planning-sta/planning-sta-overview.md) : informations générales sur Workfront Planning, lors de l’achat en tant que produit autonome.
* [Vue d’ensemble de l’assistant IA de la planification Adobe Workfront](/help/quicksilver/planning/general/planning-ai-assistant-overview.md) : avec l’assistant IA de Workfront pour la planification, vous pouvez rechercher des enregistrements ou créer, mettre à jour et supprimer des enregistrements à l’aide de commandes et laisser l’assistant faire le travail à votre place.

* [Présentation d’Adobe Workfront Planning CX Enterprise Coworker](/help/quicksilver/planning/general/planning-cx-coworker-overview.md) : interface de conversation dans laquelle vous décrivez un objectif en langage clair, puis planifiez, exécutez et validez le travail sur votre Workfront Planning et d’autres systèmes Adobe connectés avant de le ramener pour approbation. CX Enterprise Coworker préserve tout ce que fait AI Assistant aujourd’hui tout en ajoutant des fonctionnalités de bout en bout plus puissantes dans une nouvelle expérience en plein écran et dans le rail de droite de Workfront.

* [Modules de planification Adobe Workfront pour Workfront Fusion](https://experienceleague.adobe.com/fr/docs/workfront-fusion/using/references/apps-and-their-modules/adobe-connectors/workfront-planning-modules) : grâce aux modules de planification Adobe Workfront, vous pouvez déclencher un scénario lorsque des événements se produisent dans la planification Workfront. Vous pouvez également créer, lire, mettre à jour et supprimer des enregistrements, ou effectuer un appel API personnalisé vers votre compte de planification Adobe Workfront. Vous devez acheter une licence supplémentaire pour pouvoir accéder à Workfront Fusion.

* [Concepts de base de l’API Adobe Workfront Planning](/help/quicksilver/planning/general/planning-api-basics.md) : l’objectif de l’API Adobe Workfront Planning est de simplifier la création d’intégrations à Planning en introduisant une architecture REST-ful qui fonctionne sur HTTP.

* [Commencer à utiliser l’intégration de la planification Adobe Workfront et d’Adobe GenStudio for Performance Marketing](/help/quicksilver/planning/planning-and-genstudio-integration/get-started-with-workfront-planning-and-genstudio-integration.md) : vous pouvez gérer les enregistrements de GenStudio for Performance Marketing dans l’espace de travail GenStudio de la planification Workfront. Vous devez acheter une licence GenStudio for Performance Marketing.

* [Présentation des tableaux de bord de la zone de travail](/help/quicksilver/reports-and-dashboards/canvas-dashboards/canvas-dashboards-overview.md) (Beta) : vous pouvez afficher des informations de planification Workfront dans un rapport dans Workfront à l’aide du tableau de bord de la zone de travail Workfront. Vous devez acheter une licence Workfront Workflow pour accéder au tableau de bord de la zone de travail.
* [Espace d’idéation pour Workfront Planning](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md) (Beta) : fonctionnalité d’idéation stratégique optimisée par l’IA d’Adobe, directement intégrée à Workfront Planning. Il fournit aux équipes marketing un point de départ structuré et fondé sur des données pour la stratégie de campagne, en remplaçant la recherche manuelle et les conjectures par des résumés générés par l’IA, ancrés dans l’historique réel des performances d’une organisation.


<!--
## Currently available Workfront Planning features
(*****for GA just make a list of what features ARE included in Planning and eliminate the last 2 columns; also update the title of this section*****)

(*****at GA: update the link below to the new place for release notes *****)

For information about new features and when they are released, see [Adobe Workfront Planning release activity for 2024](/help/quicksilver/planning/general/release-activity.md). 

The following features are currently available in Workfront Planning:

* Create workspaces             
* Create record types             
* Create record custom fields             
(************ * Import record types and fields using an Excel or CSV file*****)
          
* Display records in a table view            
* Display records in a timeline view            
* Display records in a calendar view            
* Filter, sort, and group records in a table view
* Filter, group, and color code records in the timeline view
* Filter records in the calendar view 
* Search for records in the table and timeline views             
* Connect records that belong to the same workspace  
* Connect records that belong to different workspaces   
* Connect Workfront Planning records to Workfront projects, programs, portfolios, companies, groups             
* Connect Workfront Planning records to Adobe Experience Manager assets          
    You must have an Adobe Experience Manager Assets license and an integration between AEM Assets and Workfront.
    For information, see [Adobe Workfront for Experience Manager Assets and Assets Essentials: article index](/help/quicksilver/documents/adobe-workfront-for-experience-manager-assets-essentials/workfront-for-aem-asset-essentials.md). 
* View record information in the Details tab
* View record connections in the Connections tab
* Customize the layout of a record's page             
* Share workspaces             
* Share views             
* Share views publicly with any external resource, even people who are not Workfront users         
* Duplicate views             
* Submit requests to create records            
* Export record details to Word and PDF.
* Add comments to records             
* Receive in-app notifications             
* Receive email notifications             
* Add thumbnails and cover pages to records             
* View the history of changes on a record             
* Rich Text formatting for Paragraph fields             
* Access Planning records from Workfront objects             
* Connect and disconnect Planning records from Workfront objects 
* Create Planning records by submitting a request form            
* Workfront Planning public API             
* Adobe Workfront Planning modules for Adobe Workfront Fusion             
* Workfront Planning AI Assistant
* Reporting on Workfront Planning information
    You can report on Planning information using the Canvas Dashboard. For information, see [Canvas Dashboards overview](/help/quicksilver/reports-and-dashboards/canvas-dashboards/canvas-dashboards-overview.md). 

-->

<!--
<table style="table-layout:auto"> 

|       Feature                                      |     Available now  |     Coming soon   |     In research  |
|----------------------------------------------------|:-----------------------------:|:--------------------------------:|:----------------:|
|     Create workspaces                              |   ✓                           |                                  |                  |
|     Create record types                |   ✓                           |                                  |                  |
|     Create record custom fields                    |   ✓                           |                                  |                  |
|     Import record types and fields using an Excel  or CSV file                              |                              |           ✓                       |                  |
|     Link records                                   |   ✓                           |                                  |                  |
|     View records in a table                        |   ✓                           |                                  |                  |
|     View records in a timeline                     |   ✓                           |                                  |                  |
|     View records in a calendar                     |   ✓                           |                                  |                  |
|     Filter records                                 |   ✓                           |                                  |                  |
|     Group records in the timeline view             |   ✓                           |                                  |                  |
|     Group records in the table view                | ✓                              |                                 |                  |
|     Sort records in the table view                                 |  ✓                             |                                 |                  |
|     Sort records in the timeline view                                 |                               |   ✓                              |                  |
|     Sort groupings in the table view                                 |                               |   ✓                              |                  |
|     Sort groupings in the timeline view                                 |                               |   ✓                              |                  |
|   Search for records in the table view    | ✓    |   |
|   Search for records in the timeline view    | ✓    |   |
|     Connect Workfront Planning records to Workfront projects, programs, portfolios, companies, groups  |   ✓                            |                                 |                  |
|     Connect Workfront Planning records to Adobe Experience Manager assets                                  |      ✓                         |                                  |                 |
|     Connect Planning records from different workspaces                                  |      ✓                         |                                  |                 |
|     Record page with detailed information                            |   ✓                           |                                  |                  |
|     Update the layout of the record's page              |    ✓                           |                                 |                  |
|  Share workspaces | ✓| |  |
|  Share views |✓ | |  |
|  Share views publicly with external resources |✓ | |  |
|  Duplicate views |✓ | |  |
|     Submit requests                                |                               |          ✓                        |                 |
|     Export record details to Word                                 |    ✓                           |                                  |                 |
|     Export record details to PDF                                 |                               |                                  |       ✓          |
|     Customize the color and icon of a record                                 |      ✓                         |                                  |                 |
|     Add comments to records                                 | ✓                              |                                  |                 |
|     Receive in-app notifications                                 | ✓                              |                                  |                 |
|     Receive email notifications                                 | ✓                              |                                  |                 |
|     Add thumbnails to records                                 | ✓                              |                                  |                 |
|     View history of changes on a record                                 | ✓                              |                                  |                 |
|     Rich Text formatting for Paragraph fields                                 |      ✓                         |                                  |                 |
|     Adobe Workfront Planning modules for Adobe Workfront Fusion                                 |      ✓                         |                                  |                 |
|     Copy and paste information from one field to another                                  |      ✓                         |                                  |                 |
|     Access Planning records from Workfront objects                                  |      ✓                         |                                  |                 |
|     Connect Planning records from Workfront objects                                  |      ✓                         |                                  |                 |
|     Workfront Planning public API                                 |      ✓                         |                                  |                 |
|     Workfront Planning AI Assistant*                                 |      ✓                         |                                  |                 |
|     Reporting on Workfront Planning information (Canvas Dashboard)                              |                               |       ✓                           |                 |
</table>

-->