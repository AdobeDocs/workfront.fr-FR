---
title: Créer et gérer des modèles de mise en page
user-type: administrator
content-type: overview
product-area: system-administration;templates
navigation-topic: layout-templates
description: En tant qu’administrateur ou administratrice Workfront ou administrateur ou administratrice de groupes, vous pouvez créer et modifier des modèles de mise en page pour personnaliser les éléments de mise en page dans Workfront pour vos utilisateurs et utilisatrices.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: 53076920-3b13-4b65-85cb-38096cf2d04d
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/GCYA2gCPqH7WMG7n3Whi0VOzyzeZ-zz9mcezSVVfPbs'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '577'
ht-degree: 68%
---
# Créer et gérer des modèles de mise en page

{{preview-fast-release-general}}

<!--Audited: 12/2023-->

<!--
**DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.
-->

En tant qu’administrateur ou administratrice Adobe Workfront ou administrateur ou administratrice de groupes, vous pouvez créer et modifier des modèles de mise en page pour personnaliser les éléments de disposition suivants dans Workfront pour vos utilisateurs et utilisatrices :

* Menu principal
* Panneau de navigation de gauche
* Zone d’accueil
* Panneau Résumé
* Vues, filtres et regroupements que les personnes utilisent avec les listes et les rapports.
* Terminologie à l’écran
* En-têtes d’objet
* Menu Plus (menu à trois points) pour un objet

Après avoir créé ou modifié un modèle de mise en page, vous pouvez l’affecter à des utilisateurs et utilisatrices individuels, à des équipes, à des groupes ou à des fonctions.

La disposition par défaut de Workfront de chaque personne dépend de son niveau d’accès et de son type de licence. Par exemple, certaines personnes peuvent ne pas voir certaines zones du menu principal. Pour plus d’informations, voir [À propos de la disposition par défaut d’Adobe Workfront](../../../administration-and-setup/customize-workfront/use-layout-templates/about-the-default-wf-layout.md).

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

## Considérations relatives à la création et à la gestion des modèles de mise en page

* Les utilisateurs et utilisatrices peuvent personnaliser quelques zones de leur propre disposition. Lorsque vous modifiez un modèle de mise en page, vos modifications sont fusionnées avec toutes les personnalisations effectuées, sans les écraser ni les réinitialiser. Il en va de même si vous attribuez un nouveau modèle de mise en page à des utilisateurs ou utilisatrices.
* Les administrateurs de groupe et les utilisateurs disposant d’une licence Standard ou Plan qui peuvent modifier d’autres utilisateurs peuvent ajouter des modèles de disposition au niveau du système et du groupe aux utilisateurs qu’ils peuvent gérer lors de la modification de leur profil.
* Les administrateurs et administratrices de groupes ne peuvent pas attribuer de modèles de mise en page à des fonctions ou à des équipes.

Pour plus d’informations sur les modèles de mise en page, voir [Modèles de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/use-layout-templates-customize-ui.md).

## Créer ou modifier un modèle de mise en page

{{step-1-to-setup}}

1. Dans le panneau de gauche, cliquez sur **Interface** > **Modèles de mise en page**.

1. Cliquez sur **Nouveau modèle de disposition**.

   Pour modifier un modèle de mise en page :

   * Cliquez sur le nom du modèle de mise en page à modifier, ou
   * <span class="preview">Select la case à cocher en regard du modèle de mise en page dans la liste, puis cliquez sur **Modifier** dans la barre d&#39;actions située en bas de l&#39;écran.</span>

     Pour plus d&#39;informations sur la barre d&#39;actions et d&#39;autres fonctionnalités des listes améliorées, consultez [Utiliser des listes améliorées](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

1. Si vous créez un modèle de mise en page, saisissez un **nom de modèle de mise en page** et (facultatif) une **Description** pour celui-ci.

1. Personnalisez des zones de l’interface d’utilisation, tel que décrit dans les articles suivants :

   * [Personnaliser le menu principal à l’aide d’un modèle de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-main-menu.md)
   * [Personnaliser le panneau de gauche à l’aide d’un modèle de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-left-panel.md)
   * [Personnaliser le menu Plus à l’aide d’un modèle de mise en page](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-more-menu.md)
   * [Personnaliser les pages épinglées à l’aide d’un modèle de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-pinned-pages.md)
   * [Personnaliser la vue Détails à l’aide d’un modèle de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md)
   * [Personnaliser le panneau Résumé à l’aide d’un modèle de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-home-summary-layout-template.md)
   * [Personnaliser l’accueil à l’aide d’un modèle de disposition](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-new-home-layout-template.md)
   * [Personnaliser la page de destination à l’aide d’un modèle de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-landing-page.md)
   * [Personnaliser les filtres, les vues et les regroupements à l’aide d’un modèle de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-fvg-list-controls-layout-template.md)
   * [Personnaliser la terminologie de l’interface d’utilisation à l’aide d’un modèle de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-terminology.md)
1. (Facultatif) Cliquez sur Exporter pour exporter une liste de modèles de mise en page dans un fichier des formats suivants :

   * CSV
   * XLSX

1. Continuez à tester votre modèle de mise en page et mettez-le à la disposition des personnes, comme décrit dans les articles ci-dessous :

   * [Tester un nouveau modèle de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/test-a-layout-template.md)
   * [Accorder un accès administratif pour un modèle de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/grant-admin-access-layout-template.md)
   * [Affecter des utilisateurs et utilisatrices à un modèle de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/assign-users-to-layout-template.md)

>[!TIP]
>
>Vous pouvez également créer un modèle de mise en page en le copiant et en modifiant la version copiée. Pour plus d’informations, voir [Copier un modèle de mise en page](../../../administration-and-setup/customize-workfront/use-layout-templates/copy-a-layout-template.md).

