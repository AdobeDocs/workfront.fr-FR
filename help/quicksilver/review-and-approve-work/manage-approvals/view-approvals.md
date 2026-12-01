---
product-area: projects
navigation-topic: approvals
title: Afficher les approbations
description: Les processus d’approbation offrent une flexibilité permettant de créer des approbations à plusieurs étapes pour des projets, des tâches et des problèmes. Les administrateurs et administratrices Adobe Workfront définissent les processus d’approbation pour assurer la cohérence de l’ensemble du système.
author: Courtney
feature: Work Management, Digital Content and Documents
exl-id: 1071e456-f111-4c52-b13a-ac1113f69cec
TQID: 'https://experienceleague.adobe.com/yAn-wNxLfDdPMOqoalYmuZjI5X8wu7RAkIIFbHj8OC0'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 2a09adb1557b0bf92603358516dc4d4143974cfb
workflow-type: tm+mt
source-wordcount: '772'
ht-degree: 71%
---
# Afficher les approbations

<span class="preview">Les informations mises en surbrillance sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Cette option n’est disponible que dans l’environnement de prévisualisation de sandbox.</span>

Les processus d’approbation offrent une flexibilité permettant de créer des approbations à plusieurs étapes pour des projets, des tâches et des problèmes. Les administrateurs et administratrices Adobe Workfront définissent les processus d’approbation pour assurer la cohérence de l’ensemble du système.

Pour plus d’informations sur la création de processus d’approbation, voir [Créer un processus d’approbation pour des éléments de travail](../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md).

Pour plus d’informations sur l’association des approbations à du travail dans Workfront, voir [Associer un processus d’approbation nouveau ou existant à du travail](../../review-and-approve-work/manage-approvals/associate-approval-with-work.md).

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Package Adobe Workfront</td> 
   <td> <p>Tous</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licence Adobe Workfront</td> 
   <td>
   <p></p>Léger ou supérieur</p>
   <p>Révision ou supérieur</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurations des niveaux d’accès</td> 
   <td><p>Accès Afficher ou supérieur aux objets associés à des approbations</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Autorisations d’objet</td> 
   <td> <p>Autorisations Afficher ou supérieures pour les objets associés aux approbations</p></td> 
  </tr> 
 </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Localiser des approbations dans Adobe Workfront

Vous pouvez afficher ou gérer des approbations à partir de plusieurs zones dans Workfront. Pour plus d’informations sur la gestion des approbations dans les différentes zones, voir [Approuver du travail](../../review-and-approve-work/manage-approvals/approving-work.md).

Vous pouvez afficher ou gérer des approbations dans les zones suivantes :

* Dans la zone Accueil

  * Tous les projets, tâches, événements, feuilles de temps, documents, accès et <span class="preview">demandes Workfront Planning</span> en attente de votre approbation sont affichés dans le widget Mes approbations de la zone Accueil.
  * Les approbations que vous avez envoyées vous-même s’affichent également dans le widget Mes approbations de la zone Accueil lorsque vous sélectionnez l’option de filtre Mes approbations envoyées . Pour plus d’informations, voir la section [Réviser le travail que vous soumettez pour approbation dans la zone Accueil](#review-work-you-submit-for-approval-in-the-home-area) dans cet article.
  * Les approbations de travail sont supprimées du widget Mes approbations lorsque le projet, la tâche ou l’événement est marqué comme Résolu, En attente, Fermé ou Annulé.
  * Les approbations de documents et d’épreuves unifiées sont supprimées du widget Mes approbations lorsque le workflow de document ou d’épreuve est terminé ou supprimé.

  Pour plus d’informations sur l’utilisation de la page d’accueil, voir [Commencer avec la page d’accueil](../../workfront-basics/using-home/using-the-home-area/get-started-with-home.md).

* Dans l’en-tête d’un projet, d’une tâche, d’un problème, d’un document ou d’une épreuve
* Dans la section Approbations d’un projet, d’une tâche ou d’un problème
* Dans un rapport

  >[!NOTE]
  >
  >Vous ne pouvez pas prendre de décision sur une approbation à partir d’un rapport.

  Vous pouvez créer un rapport d’approbation de projet, de tâche, de problème ou de document qui contient les informations d’approbation.

  Pour plus d’informations sur la création de rapports, voir [Créer un rapport personnalisé](../../reports-and-dashboards/reports/creating-and-managing-reports/create-custom-report.md).

## Réviser le travail que vous soumettez pour approbation dans la zone Accueil. {#review-work-you-submit-for-approval-in-the-home-area}

1. Cliquez sur l’icône **[!UICONTROL Menu principal]** ![Menu principal](assets/main-menu-icon.png) dans le coin supérieur droit, puis cliquez sur **[!UICONTROL Accueil]**.
1. (Conditionnel) Cliquez sur **Personnaliser** pour ajouter le widget **Mes approbations**.
1. (Conditionnel) Cliquez sur le menu déroulant **Filtrer**, puis sélectionnez **Approbations que j’ai envoyées** pour afficher les approbations que vous avez envoyées.


## Afficher le statut d’approbation d’un objet

Vous pouvez afficher le statut d’approbation d’un objet dans les sections suivantes :

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Mises à jour </td> 
   <td> <p>Affiche tous les statuts d’approbation lorsqu’ils se produisent. Les statuts d’approbation s’affichent à côté des autres statuts affichés dans la section <strong>Mises à jour</strong>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Approbations</td> 
   <td> <p>Affiche des informations plus détaillées sur le processus d’approbation, telles que les étapes individuelles du processus d’approbation et si les approbateurs et approbatrices ont approuvé ou non.</p> </td> 
  </tr> 
 </tbody> 
</table>

### Utiliser la zone Mises à jour pour afficher le statut d’une approbation {#use-the-updates-area-to-view-an-approval-status}

Lorsqu&#39;une approbation est lancée sur un projet, une tâche ou un événement, un statut s&#39;affiche dans l&#39;onglet **Mises à jour** de l&#39;objet, indiquant le statut d&#39;approbation. Un nouveau statut s’affiche chaque fois que l’objet passe par le processus d’approbation. Cela inclut les événements suivants :

* Un processus d’approbation est lancé sur un objet. Le processus d’approbation est démarré lorsque le statut est modifié.
* L’objet est rejeté
* L’objet est approuvé

>[!TIP]
>
>Si une approbation est appliquée à une tâche, les mises à jour de l’approbation sont affichées dans l’onglet Mises à jour de la tâche, et non dans l’onglet Mises à jour du projet dans lequel se trouve la tâche.

### Utiliser la zone Approbations pour afficher le statut d’une approbation {#use-the-approvals-area-to-view-an-approval-status}

Vous pouvez obtenir une visibilité sur l’emplacement où une tâche ou un événement sur lequel vous travaillez actuellement se trouve dans le processus d’approbation. Vous pouvez voir les informations suivantes :

* La phase du processus d’approbation.
* Les approbateurs et approbatrices qui l’ont déjà approuvé.
* Les approbateurs et approbatrices qui ne l’ont pas encore approuvé.

Pour voir l’état actuel d’une tâche ou d’un problème dans le processus d’approbation, procédez comme suit :

1. Accédez au projet, à la tâche ou au problème auquel ou à laquelle l’approbation est associée.
1. Dans le panneau de gauche, cliquez sur **Approbations**.

   L’onglet Approbations affiche toutes les informations sur tous les parcours et étapes d’approbation précédents. Vous pouvez voir qui a pris une décision sur l’approbation ou si l’approbation est définie pour une équipe, une fonction, ou bien un utilisateur ou une utilisatrice.

   ![Onglet Approbations développé](assets/approvals-tab-expanded-on-issue-nwe-350x320.png)

   Pour plus d’informations sur la création d’un processus d’approbation, voir [Créer un processus d’approbation pour des éléments de travail](../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md).
