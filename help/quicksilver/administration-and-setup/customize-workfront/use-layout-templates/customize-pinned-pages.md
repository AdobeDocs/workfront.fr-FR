---
title: Personnaliser des pages épinglées à l’aide d’un modèle de mise en page
user-type: administrator
product-area: system-administration;templates;setup
navigation-topic: layout-templates
description: Dans un modèle de mise en page, vous pouvez épingler les pages que vous souhaitez que les utilisateurs et utilisatrices aient toujours à leur disposition en haut d’Adobe Workfront. Il peut s’agir de pages accessibles via le menu principal ou des tableaux de bord.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: 55cc75c5-8b8c-48e7-b114-b41fe3d545d8
TQID: 'https://experienceleague.adobe.com/B-e1dKHbwsebC--FculRfneM-uqojz6REb1Fo6O486I'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: fceb5125-bb41-419a-b0db-31958cb42f6c
    internal-label: Workfront Goals
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4dfc527b7be90a1d9cba77bad4fa0bf79ea6f50a
workflow-type: tm+mt
source-wordcount: '531'
ht-degree: 60%
---
# Personnaliser les pages épinglées à l’aide d’un modèle de mise en page

{{preview-fast-release-general}}

Dans un modèle de mise en page, vous pouvez épingler les pages que vous souhaitez que les utilisateurs et utilisatrices aient toujours à leur disposition en haut d’Adobe Workfront. Il peut s&#39;agir de pages accessibles via l&#39;icône du menu principal ![Icône du menu principal](assets/main-menu-icon-left-nav.png) ou de tableaux de bord.

Toutes les épingles que vos utilisateurs et utilisatrices ont ajoutées eux-mêmes sont affichées à droite des épingles que vous avez ajoutées dans le modèle de mise en page.

Pour plus d’informations sur l’épinglage de pages, voir [Épingler des pages pour personnaliser votre espace de travail](../../../workfront-basics/the-new-workfront-experience/pin-pages.md).

Pour plus d’informations sur les modèles de mise en page, voir [Créer et gérer des modèles de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md).

Pour plus d’informations sur les modèles de mise en page pour les groupes, voir [Créer et modifier des modèles de mise en page d’un groupe](../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-a-groups-layout-templates.md).

Après avoir configuré un modèle de mise en page, vous devez l’affecter aux utilisateurs et utilisatrices pour que les modifications que vous avez apportées soient visibles par d’autres personnes. Pour plus d’informations sur l’attribution d’un modèle de mise en page à des utilisateurs et utilisatrices, voir [Attribuer un modèle de mise en page à des utilisateurs et utilisatrices](../use-layout-templates/assign-users-to-layout-template.md).

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Package Adobe Workfront</td> 
   <td><p>Tous</p></td> 
  </tr> 
  <tr> 
   <td>Licence Adobe Workfront</td> 
   <td><p>Standard</p>
       <p>Plan</p></td>
  </tr> 
  </tr> 
  <tr> 
   <td>Configurations des niveaux d’accès</td> 
   <td> <p>Pour effectuer ces étapes au niveau du système, vous devez disposer du niveau d’accès Administrateur ou administratrice système.</p>
        <p>Pour les exécuter pour un groupe, vous devez être une personne responsable de ce groupe.</p> </td> 
  </tr> 
 </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Épingler des pages à l’aide d’un modèle de mise en page

1. Commencez à travailler sur un modèle de mise en page, comme décrit dans [Créer et gérer des modèles de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md).
1. Sous **Zone de navigation supérieure**, cliquez sur **Ajouter une nouvelle épingle**.

1. Dans le menu déroulant qui s’affiche, effectuez l’une des opérations suivantes :

   * Select à partir des zones suivantes :

     * Calendriers
     * Tableaux de bord
     * Documents
     * Objectifs
     * Page d’accueil
     * Mes mises à jour
     * Portefeuilles
     * Programmes
     * Projets
     * Rapports
     * Demandes
     * Ressources
     * Scénarios
     * Équipes
     * Modèles
     * Feuilles de temps
     * Utilisateurs et utilisatrices
     * Plans directeurs
     * Planification
     * <span class="preview">Application Personnalisée</span>

     >[!NOTE]
     >
     > <span class="preview">Les applications personnalisées doivent être créées séparément avant d&#39;être disponibles en tant qu&#39;options du menu principal. Pour plus d’informations, voir [Création d’une application personnalisée pour Workfront avec Adobe App Builder](/help/quicksilver/app-builder/app-builder.md).</span>

     >[!IMPORTANT]
     >
     >Pour afficher les zones Objectifs, Scénarios et Planification , des licences supplémentaires sont nécessaires.
     >
     >* Pour plus d’informations sur les Objectifs Workfront, voir [Vue d’ensemble des Objectifs Adobe Workfront](../../../workfront-goals/goal-management/wf-goals-overview.md).
     >
     >* Pour plus d’informations sur le planificateur de scénarios Workfront, voir [Vue d’ensemble du planificateur de scénarios](../../../scenario-planner/scenario-planner-overview.md).
     >
     >* Pour plus d&#39;informations sur Workfront Planning, consultez [Prise en main d&#39;Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).

   * Cliquez sur **Ajouter un tableau de bord**.
     * Saisissez un nom explicite dans le champ **Nom du lien rapide**.
     * Select le type de tableau de bord, puis choisissez un tableau de bord.
     * Cliquez sur **Ajouter**.

1. Répétez l’étape précédente pour épingler d’autres pages.

1. (Facultatif) Pour renommer, réorganiser et supprimer des pages épinglées :

   1. Cliquez sur l’icône du menu Plus ![Plus](assets/more-icon.png) dans la ligne d’épingles et sélectionnez **Gérer les épingles**.
   1. Dans la zone **Gérer les épingles**, effectuez une ou plusieurs des opérations suivantes :

      * Cliquez sur l’icône **Modifier** pour renommer une page épinglée. Saisissez le nouveau nom et cliquez sur l’icône de coche pour confirmer.
      * Faites glisser et déposez les pages épinglées dans l’ordre dans lequel vous souhaitez qu’elles apparaissent.
      * Cliquez sur l’icône **Supprimer** pour supprimer une page épinglée de la liste.

1. Continuez à personnaliser le modèle de mise en page. Vous pouvez cliquer sur **Appliquer** à tout moment pour enregistrer votre progression.

   Ou

   Si vous avez terminé la personnalisation, cliquez sur **Enregistrer et fermer**.
