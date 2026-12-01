---
title: Ajouter des types d’enregistrements existants à partir d’un autre Workspace
description: Les types d’enregistrements sont les types d’objets d’Adobe Workfront Planning. Dans Workfront Planning, vous pouvez ajouter un type d’enregistrement existant créé dans un autre espace de travail.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: b977d5dd-8975-42c4-9968-a7ac357972e6
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/grtTc9KyoVJXzU27qkmFyJhY0mYtdSjz-Q1Pb-YqxLI'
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
source-git-commit: bf43ee21c6121fb6f016614c26f3fe3e707a9836
workflow-type: tm+mt
source-wordcount: '781'
ht-degree: 7%
---
# Ajouter des types d’enregistrements existants depuis un autre espace de travail

{{planning-important-intro}}

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

En tant que responsable d’espace de travail, vous pouvez ajouter un type d’enregistrement qui existe dans un autre espace de travail à un espace de travail que vous gérez dans Adobe Workfront Planning.

Un gestionnaire d’espace de travail doit d’abord désigner un type d’enregistrement en tant que type d’enregistrement global avant de pouvoir l’ajouter aux espaces de travail que vous gérez en tant que type d’enregistrement existant. Les responsables Workspace peuvent désigner un type d’enregistrement comme global lors de sa création ou de sa modification en définissant les paramètres de l’espace de travail du type d’enregistrement.

Pour plus d&#39;informations, consultez [Configurer les fonctionnalités de l&#39;espace de travail croisé pour les types d&#39;enregistrements](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).

Cet article décrit comment ajouter un type d’enregistrement à partir d’un type existant.

Avant d’ajouter des enregistrements à un espace de travail à partir d’un type d’enregistrement global, consultez également l’article [Présentation des types d’enregistrements de l’espace de travail croisé](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).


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
<p>Tout Workfront ou workflow avec un package Planning</p> 
Ou
<p>Tout package de produit autonome Workfront Planning</p> 
 </tr> 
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

  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront package</p></td> 
   <td> 
<ul><li><p>Any Workfront package</p></li>
<p>And</p>
<li><p>Any Planning package to create connectable record types</p></li>
<li><p>A Planning Plus package to create global record types</p></li>
</ul>
Or:
<ul><li><p>A Prime or Ultimate Workflow package</p> </li>
And
<li><p>A Planning Prime or Ultimate package</p></li></ul>
<p>For more information about what is included in each Workfront Planning package, contact your Workfront account manager. </p> 
   </td> 

  <tr> 
   <td role="rowheader"><p>Adobe Workfront license</p></td> 
   <td><p>Standard</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a workspace and to the record type</a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>  </td> 
  </tr>  
</tbody> 
</table>

-->

## Créer un type d’enregistrement en ajoutant un type existant à partir d’un autre espace de travail

>[!NOTE]
>
>Assurez-vous qu’au moins un type d’enregistrement est désigné comme global dans au moins un autre espace de travail principal.
>
>Pour plus d&#39;informations, consultez [Configurer les fonctionnalités de l&#39;espace de travail croisé pour les types d&#39;enregistrements](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).

1. Accédez à un espace de travail dans lequel vous souhaitez créer un type d’enregistrement (espace de travail secondaire).
1. Commencez à créer un type d’enregistrement, comme décrit dans l’article [Créer des types d’enregistrement](/help/quicksilver/planning/architecture/create-record-types.md), puis cliquez sur **Ajouter un type existant**. <!--check this - the option might have been renamed in the UI-->

   ![Boîte de dialogue modale pour ajouter un type d’enregistrement avec la possibilité d’ajouter depuis un autre espace de travail](assets/add-record-type-from-existing-workspace-option-when-creating-records.png)

   >[!TIP]
   >
   >Si aucun type d’enregistrement n’est configuré pour être ajouté à d’autres espaces de travail de votre système, l’option **Ajouter un existant** ne s’affiche pas.

1. Cliquez sur **Continuer**.
1. (Conditionnel) Dans la zone **Choisir le type d&#39;enregistrement**, cliquez sur la carte correspondant au type d&#39;enregistrement à ajouter à partir d&#39;un espace de travail existant, puis cliquez sur **Ajouter**.

Si vous utilisez l&#39;environnement Aperçu, vous pouvez cliquer sur pour sélectionner plusieurs types d&#39;enregistrements, puis cliquer sur **Ajouter**. Tous les types d’enregistrements globaux de tous les espaces de travail où ils sont disponibles s’affichent dans la liste.

Le type d’enregistrement est ajouté à l’espace de travail secondaire que vous avez sélectionné et l’icône **type d’enregistrement global** ![icône d’enregistrement global sur l’espace de travail secondaire](assets/global-icon-secondary-workspace.png) s’affiche sur la carte du type d’enregistrement.
L’icône de type d’enregistrement global comprend une flèche lorsqu’elle est affichée sur un type d’enregistrement dans l’espace de travail secondaire, pour indiquer que le type d’enregistrement a été ajouté à partir d’un type d’enregistrement existant.

Les événements suivants se produisent :

* Les informations suivantes sont également ajoutées à partir du type d’enregistrement global existant :

  * Tous les champs d’origine
  * Toutes les connexions aux enregistrements
* Vous ne pouvez pas afficher les enregistrements ajoutés depuis l’espace de travail d’origine du type d’enregistrement depuis l’espace de travail secondaire.
* Vous pouvez afficher les enregistrements ajoutés depuis l’espace de travail d’origine du type d’enregistrement dans cet espace de travail, uniquement dans l’espace de travail d’origine, si vous disposez au moins des autorisations d’affichage dans cet espace de travail.
* Le champ en lecture seule **Workspace** est ajouté à la nouvelle vue de tableau de type d&#39;enregistrement. Le champ affiche l’espace de travail dans lequel chaque enregistrement a été créé.

  >[!NOTE]
  >
  >Vous ne pouvez pas modifier l’aspect, les paramètres supplémentaires ou les champs d’origine du nouveau type d’enregistrement. Vous ne pouvez modifier le type d’enregistrement et tous ses champs et paramètres d’origine qu’à partir de l’espace de travail d’origine.
  >

  <!--
      At release, change the note above with this:
      >[!NOTE]
      >
      >In the Production environment, you cannot edit the new record type's appearance, additional settings, or original fields. You can edit the record type and all its original fields and settings only from the original workspace.
      >
      ><span class="preview">In the Preview environment you cannot edit the new record type's appearance, additional settings, or original fields, but you can add more fields to it. </span>
      >
      >For information, see [Cross-workspace record type overview](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).
      -->

1. (Facultatif) Pointez sur l’icône de type d’enregistrement global ![Icône d’enregistrement global sur l’espace de travail secondaire](assets/global-icon-secondary-workspace.png) pour afficher le nom de l’espace de travail d’origine à partir duquel le type d’enregistrement a été ajouté.
1. (Facultatif) Cliquez sur le type d’enregistrement nouvellement ajouté et déposez-le dans n’importe quelle section de l’espace de travail.
1. (Facultatif) Cliquez sur le menu **Plus** sur la carte du nouveau type d&#39;enregistrement ou à droite du nom du type d&#39;enregistrement sur sa page, puis cliquez sur l&#39;un des éléments suivants :

   * **Partager** pour partager le type d&#39;enregistrement depuis l&#39;espace de travail secondaire.
   * **Supprimer** pour supprimer le type d’enregistrement de l’espace de travail secondaire. La suppression des types d’enregistrements de l’espace de travail secondaire supprime également les enregistrements ajoutés de l’espace de travail secondaire.

     Les vues ajoutées à partir de l&#39;espace de travail secondaire ne sont pas supprimées. <!--checking with Lilit - not sure if this is by design??-->

   Pour plus d’informations, consultez la section « Supprimer des types d’enregistrements globaux » dans l’article [Supprimer des types d’enregistrements](/help/quicksilver/planning/architecture/delete-record-types.md).

<!--
This will be released later with another epic: 
1. In the table view, click the **+** icon in the upper-right corner to add new fields. For information, see [Create fields](/help/quicksilver/planning/fields/create-fields.md).
1. (Optional) Click the **More** menu ![More menu](assets/more-menu.png) in the new record type's card, or to the right of the record type's name on its page, then click **Share** to share it with other users in the same workspace, or adjust their permissions to the record type.
-->

&lt;!—vérifiez auprès de Lilit si nous pouvons ajouter des automatisations ou des formulaires de demande aux RT globaux secondaires??—ajoutez une étape avec des liens vers ces articles si / lorsque oui—>







