---
title: Modifier les espaces de travail
description: Vous pouvez modifier les informations d’un espace de travail existant, par exemple le renommer.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 374b6d9c-69a9-4a73-8708-51c14a78c7c9
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/krlFOQ-FeaEJt6oJgGp6FuE-6OaOxeW7sz48WmmuRbE'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 578d30796b90bde9123847cc231e1a7948de4d52
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 21%
---
# Modifier des espaces de travail


<span class="preview">Les informations de cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de façon générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>



{{planning-important-intro}}

Dans la planification Adobe Workfront, les espaces de travail sont des emplacements centralisés permettant aux équipes de planifier le travail.

Un espace de travail est une collection de types d’enregistrements utilisés par une équipe et représente le cycle de vie du travail de l’équipe. Vous pouvez entièrement personnaliser les espaces de travail de la planification Adobe Workfront.

Pour plus d’informations sur la création d’espaces de travail, voir [Créer des espaces de travail](/help/quicksilver/planning/architecture/create-workspaces.md).

Toutes les modifications apportées à un espace de travail sont visibles par tous ceux qui disposent au moins des autorisations d&#39;affichage de l&#39;espace de travail.

Vous pouvez modifier un espace de travail des manières suivantes :

* Manuellement.

  Cet article décrit comment modifier manuellement un espace de travail.

* Utilisation de Planning Designer optimisé par l’IA Actuellement, cette fonctionnalité n’est disponible que dans un programme Beta limité.

  Pour plus d&#39;informations, consultez [Prise en main d&#39;Adobe Workfront Planning Designer](/help/quicksilver/planning/general/planning-ai-designer.md).

## Conditions d’accès

+++ Développez pour afficher les conditions d’accès requises pour la fonctionnalité de cet article. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>

<tr> 
   <td role="rowheader"><p>Package Adobe Workfront</p></td> 
   <td> 
<ul> 
<li><p>Tout Workfront ou workflow avec un package Planning</p></li>
Ou
<li><p>Tout package Planning lorsqu’il est acheté en tant que produit autonome</p></li></ul>
   </td> 
  <tr> 
   <td role="rowheader"><p>Licence Adobe Workfront</p></td> 
   <td><p>Norme de workflow</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Licence Adobe Planning</p></td> 
   <td><p>Norme de planification</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Configuration du niveau d’accès</p></td> 
   <td> <p>Vous devez ajouter un workflow et un type de licence Planning au niveau d'accès lorsque vous disposez à la fois d'un workflow et d'un package Planning</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Autorisations d’objet</p></td> 
   <td>   <p>Gérer les autorisations d’un espace de travail</p>  
   <p>L’administration système a accès à tous les espaces de travail, y compris ceux qu’elle n’a pas créés.</p>  </td> 
  </tr>  
</tbody> 
</table>

Pour plus d’informations sur les exigences d’accès à Workfront, consultez [Exigences d’accès dans la documentation de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++   

<!--
Old:
<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard</p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>  <p>Manage permissions to the workspace </p>   </td> 
  </tr> 
</tbody> 
</table>
-->

## Modifier un espace de travail

{{step1-to-planning}}

1. (Conditionnel) Si vous êtes un administrateur Workfront, cliquez sur l’une des options suivantes :

   * **Espaces de travail sur lesquels je me trouve** pour accéder aux espaces de travail que vous avez créés
   * **Tous les espaces de travail** pour accéder aux espaces de travail partagés avec vous ou que vous avez créés

   >[!NOTE]
   >
   >Vous ne pouvez pas modifier les espaces de travail dans l’onglet **Exemples d’espaces de travail**. Nous vous recommandons d’utiliser le lot de modèle multi-espace de travail pour créer des espaces de travail similaires à ceux de l’onglet Exemple d’espace de travail et modifier les vôtres. Pour plus d’informations, voir [Créer des espaces de travail](/help/quicksilver/planning/architecture/create-workspaces.md).
1. (Facultatif) Cliquez sur **Tout afficher** pour afficher des espaces de travail supplémentaires. Le lien **Tout afficher** ne s’affiche que lorsque vous disposez de plus de deux lignes de cartes d’espace de travail.
1. (Facultatif) Cliquez sur K **Afficher moins** pour limiter le nombre d’espaces de travail affichés à l’écran.
1. <span class="preview">(Facultatif et conditionnel) Sur l’onglet **Espaces de travail sur lesquels je me trouve**, pointez sur une carte d’espace de travail, cliquez sur le menu **Plus**, puis cliquez sur **Épingler**.</span>

   <span class="preview">L&#39;espace de travail est épinglé en haut de l&#39;onglet. Tous les autres espaces de travail s&#39;affichent après les espaces de travail épinglés, par ordre alphabétique.</span>

1. <span class="preview">(Facultatif et conditionnel) Cliquez sur l’icône **Épingler** ![](assets/pin-icon.png) sur un espace de travail épinglé ou sur le menu **Plus**, puis **Désépingler** pour supprimer un espace de travail de la zone des espaces de travail épinglés en haut de l’onglet.</span>

1. Pour modifier un espace de travail, effectuez l’une des opérations suivantes :

   * Pointez sur la carte de l’espace de travail, puis cliquez sur le menu **Plus** ![Plus](assets/more-menu.png) dans le coin supérieur droit de la carte
     Ou
   * Cliquez sur l’icône **rechercher** ![icône de recherche](assets/search-icon.png) dans le coin supérieur droit de la page Espaces de travail pour rechercher un espace de travail par nom et cliquez sur une carte d’espace de travail pour ouvrir l’espace de travail, puis cliquez sur le menu **Plus** ![Plus de menu](assets/more-menu.png) à droite du nom de l’espace de travail.

   >[!TIP]
   >
   >Vous pouvez utiliser la combinaison de clavier suivante pour ouvrir la zone de recherche globale à partir de n’importe quelle page Workfront Planning et rechercher des espaces de travail :
   >
   >* CTRL+K pour Windows
   >* ⌘+K pour Mac
   >
   >![Zone de recherche globale](assets/global-search-box.png)

1. Cliquez sur **Modifier**.

   La zone **Modifier l’espace de travail** s’affiche.

   ![Modifier la zone de l’espace de travail](assets/edit-workspace-box.png)

1. Mettez à jour les informations suivantes dans la zone **Modifier l&#39;espace de travail** :

   * Ajoutez un nom pour l’espace de travail. <!--did they add a label for this field?-->
   * **Description** : ajoutez des informations sur l’espace de travail.
   * Select d’une icône à associer à l’espace de travail.

1. Cliquez sur **Enregistrer** pour fermer la zone Modifier l’espace de travail et appliquer vos modifications.

1. (Facultatif) Pour ajouter une nouvelle section d’espace de travail, effectuez l’une des opérations suivantes :

   * Cliquez sur **Ajouter une section** au bas de l’espace de travail.
   * Passez la souris sur le nom d&#39;une section et cliquez sur le menu **Plus** ![Plus](assets/more-menu.png), puis cliquez sur **Ajouter une section au-dessus** ou **Ajouter une section au-dessous**.

1. (Facultatif) Pour modifier l’emplacement d’une section, effectuez l’une des opérations suivantes :

   * Pointez sur le nom d’une section et cliquez sur l’icône **saisir** ![Icône saisir](assets/grab-icon.png), puis faites-la glisser et déposez-la à droite.
   * Pointez sur le nom d’une section et cliquez sur le menu **Plus** ![Plus](assets/more-menu.png), puis cliquez sur **Déplacer vers le haut** ou **Déplacer vers le bas**. La section se déplace vers le haut ou vers le bas dans l’espace de travail.

1. (Facultatif) Pour supprimer une section d’espace de travail, procédez comme suit :

   1. Pointez sur le nom d’une section, puis cliquez sur le menu **Plus** ![Plus](assets/more-menu.png), puis cliquez sur **Supprimer**. <!--add screen shot when UI is final?-->
   1. Sélectionnez une nouvelle section pour y déplacer tous les types d’enregistrement, puis cliquez sur **Supprimer**. <!--check the button name; logged a bug to change it to "Delete" from "Delete section".-->

      Tous les types d’enregistrement sont déplacés vers la section de sélection et la section est supprimée.

1. (Facultatif) Cliquez sur **Ajouter un type d’enregistrement** pour ajouter des types d’enregistrement à l’espace de travail.

   Pour plus d’informations, consultez la section [Créer des types d’enregistrement](/help/quicksilver/planning/architecture/create-record-types.md).

1. (Facultatif) Pointez sur une carte de type d’enregistrement, cliquez sur le menu **Plus** ![Plus](assets/more-menu.png) dans le coin supérieur droit, puis cliquez sur **Modifier** pour modifier l’aspect d’un type d’enregistrement.

   Pour plus d&#39;informations, voir [Modifier les types d&#39;enregistrements](/help/quicksilver/planning/architecture/edit-record-types.md).

1. (Facultatif) Pointez sur une carte de type d’enregistrement, cliquez sur le menu **Plus** ![Plus](assets/more-menu.png) dans le coin supérieur droit, puis cliquez sur **Supprimer** pour supprimer un type d’enregistrement.

   Pour plus d&#39;informations, voir [Supprimer des types d&#39;enregistrements](/help/quicksilver/planning/architecture/delete-record-types.md).

1. (Facultatif) Appuyez sur un clic sur une carte de type enregistrement pour la faire glisser et la déposer à un nouvel endroit. Vous pouvez faire glisser et déposer des types d’enregistrements d’une section de l’espace de travail à une autre.

   ![Glisser-déposer des types d&#39;enregistrements dans un espace de travail](assets/drag-and-drop-record-types-in-a-workspace.png)

1. (Facultatif) Cliquez sur **Partager** dans le coin supérieur droit de l’espace de travail pour partager l’espace de travail avec d’autres personnes.

   Pour plus d’informations, consultez la section [Partager des espaces de travail](/help/quicksilver/planning/access/share-workspaces.md).
