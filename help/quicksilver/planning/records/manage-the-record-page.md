---
title: Gestion de la mise en page des enregistrements
description: Vous pouvez modifier la disposition de la page et de l’aperçu de l’enregistrement dans Adobe Workfront Planning.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: c044b4df-f61d-48e0-be9b-e9fa151b092b
last-update: 2026-04-01T18:23:03.000Z
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
TQID: 'https://experienceleague.adobe.com/sFguOXM4KmnumOPmMdueqTMyH-UNFq01TsJG6L53fAM'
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
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '1792'
ht-degree: 6%
---

# Gérer la mise en page de la page d’enregistrement


<!--
<span class="preview">The information highlighted on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

Vous pouvez modifier la disposition de la page et de l’aperçu de l’enregistrement dans Adobe Workfront Planning.

La prévisualisation d’enregistrement est une vue plus petite de la page d’enregistrement qui s’affiche dans la vue d’un type d’enregistrement.

Lorsque vous modifiez la disposition d&#39;un aperçu d&#39;enregistrement et d&#39;une page, les modifications affectent les zones d&#39;aperçu et les pages de détails de tous les enregistrements du même type.

Cet article décrit comment modifier la disposition et l&#39;aspect d&#39;une zone d&#39;aperçu d&#39;enregistrement ou d&#39;une page d&#39;enregistrement. Pour plus d&#39;informations sur la modification des enregistrements, voir [Modifier les enregistrements](/help/quicksilver/planning/records/edit-records.md).

Vous devez créer des types d&#39;enregistrements et des enregistrements avant de pouvoir commencer à modifier les pages d&#39;enregistrement.

Pour plus d’informations, voir les articles suivants :

* [Créer des types d’enregistrement](/help/quicksilver/planning/architecture/create-record-types.md)

* [Créer des enregistrements](/help/quicksilver/planning/records/create-records.md)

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
   <td>
   <p>Autorisations de niveau Contribution ou supérieur à un espace de travail et type d’enregistrement et Gérer les autorisations d’un enregistrement </p>  
   <p>L’administration système a accès à tous les espaces de travail, y compris ceux qu’elle n’a pas créés.</p> 
  </td>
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
<p>Any</p>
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
   <td>
   <p>Standard</p>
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
   <td>
   <p>Contribute or higher permissions to a workspace and record type </a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p> 
  </td>
  </tr>
 </tbody>
</table>
-->

## Considérations relatives à l’utilisation des pages d’enregistrement

* Par défaut, la page de détails d’un enregistrement affiche tous les champs associés à l’enregistrement.

* Vous ne pouvez pas ajouter de nouveaux champs pour un enregistrement dans la page de prévisualisation ou de détails. Vous devez ajouter de nouveaux champs en mode Tableau pour les afficher dans les pages de prévisualisation et de détails.

* Vous pouvez ajouter des sections à une page d’aperçu d’enregistrement ou de détails, afin d’organiser les informations selon des critères communs et de les retrouver plus facilement.

* Les modifications suivantes affectent tous les enregistrements du même type et sont visibles par tous les utilisateurs qui accèdent à ces enregistrements :

  * Réorganisation des champs
  * Ajout ou suppression de sections
  * Ajouter ou supprimer des pages d’enregistrements connectés

* Les modifications d’affichage effectuées dans la prévisualisation de l’enregistrement sont immédiatement visibles dans la page des détails de l’enregistrement. Les modifications apportées à la page d’enregistrement sont également visibles dans la zone d’aperçu de l’enregistrement.

* L’ajout d’une image de couverture ou d’une miniature à un enregistrement ne fait pas partie de la mise en page globale de l’aperçu de l’enregistrement ou de la page. Vous pouvez ajouter des images de couverture ou des miniatures uniques à chaque enregistrement. Pour plus d’informations, voir [Ajouter une image de couverture à un enregistrement](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md) et [Ajouter une miniature à un enregistrement](/help/quicksilver/planning/records/add-thumbnails-to-records.md).

* Vous pouvez ajouter des pages supplémentaires des types suivants à la page d&#39;un enregistrement :

  * Page Enregistrements connectés

    Pour plus d&#39;informations, consultez la section [Ajouter une page Enregistrements connectés à un enregistrement](#add-a-connected-records-page-to-a-record).

## Ajouter des sections à un aperçu d’enregistrement ou à une page

Tenez compte des points suivants lors de l’ajout de sections à une page d’enregistrement :

* Vous ne pouvez ajouter des sections que lorsque vous affichez tous les champs d&#39;un enregistrement. Vous ne pouvez pas ajouter de sections lorsque vous masquez les champs masqués dans une vue de tableau.
* Le nombre de sections que vous pouvez avoir sur une page n’est pas limité.
* Une section ne peut pas être vide. Vous devez avoir au moins un champ dans une section.
* Vous pouvez faire glisser des champs d’une section à une autre. Pour plus d’informations, consultez la section [Gérer les champs dans la page d’aperçu d’enregistrement ou de détails](#manage-fields-in-the-records-details-tab) de cet article.
* Lorsque vous supprimez tous les champs d’une section, celle-ci est automatiquement supprimée et ne peut pas être récupérée.

Pour ajouter une section à une prévisualisation d’enregistrement ou à une page :

{{step1-to-planning}}

1. Cliquez sur la vignette d’un espace de travail.

   L’espace de travail s’ouvre et les types d’enregistrements s’affichent sous forme de cartes.

1. Cliquez sur la vignette d’un type d’enregistrement pour plus de détails.

   La page de type d’enregistrement s’ouvre.

1. Dans une vue de tout type, cliquez sur le nom d’un enregistrement.

   Ou

   Dans la vue du tableau, cliquez sur l’icône **Ouvrir les détails** ![Ouvrir l’icône des détails dans le champ du nom du tableau](assets/open-details-icon-in-table-name-field.png) dans la première colonne.

   L’aperçu de l’enregistrement s’ouvre dans la vue.

   ![Zone de détails](assets/details-box.png)

1. (Facultatif) Cliquez sur l’icône **Ouvrir dans un nouvel onglet** ![Ouvrir les détails dans une icône de nouvel onglet](assets/open-details-in-a-new-tab-icon.png) dans le coin supérieur droit de l’aperçu de l’enregistrement pour ouvrir la page de l’enregistrement dans un nouvel onglet.

   La page de l’enregistrement s’ouvre. L’onglet Détails s’ouvre par défaut.

   ![Page de détails](assets/details-page.png)

1. Dans l’onglet **Détails** de l’aperçu de l’enregistrement ou de la page, passez le curseur sur l’espace blanc à gauche des champs, puis cliquez sur l’icône **Ajouter une section** ![Icône Ajouter une section](assets/add-section-icon.png) pour ajouter une section.
1. Cliquez dans le nom de la section et remplacez **Section sans titre** par un nom, puis cliquez sur Entrée. Les champs affichés sous la section font automatiquement partie de la nouvelle section.
1. Commencez à faire glisser et à déposer des champs dans la nouvelle section, comme décrit dans la section [Gérer les champs dans la page d’aperçu d’enregistrement ou de détails](#manage-fields-in-the-records-details-tab) dans cet article.

1. (Facultatif) Passez la souris sur le nom d’une section et cliquez sur le menu **Plus** ![Plus](assets/more-menu.png).

   ![Autres options de menu pour la section sur la page d&#39;enregistrement](assets/more-menu-options-for-section-on-record-page.png)
1. (Facultatif) Effectuez l’une des opérations suivantes pour modifier la section :

   * Cliquez sur **Renommer** pour renommer la section

     >[!TIP]
     >
     > Vous pouvez renommer une section en ligne en cliquant sur son nom.

   * Cliquez sur **Déplacer vers le haut** pour déplacer la section d&#39;une position vers le haut

     Ou

     Cliquez sur **Déplacer vers le bas** pour déplacer la section d&#39;une position vers le bas.
     Tous les champs de la section se déplacent avec la section.

   * Cliquez sur **Supprimer** pour supprimer la section. La section est supprimée et ne peut pas être récupérée. Tous les utilisateurs accédant aux enregistrements de ce type ne verront plus la section supprimée.

1. Cliquez sur la flèche pointant vers le bas à gauche d&#39;un nom de section pour le réduire ou sur la flèche pointant vers la droite pour le développer.
Toutes les sections sont développées par défaut.

1. (Facultatif) Cliquez sur l’icône **saisir** ![Icône saisir](assets/grab-icon.png) à gauche d’un nom de section, puis faites-la glisser et déposez-la à l’endroit souhaité.

   La nouvelle position de la section est mise à jour dans l’aperçu et la page de tous les enregistrements du même type pour tous les utilisateurs qui consultent les enregistrements.

   Toutes les modifications apportées aux sections et à l’ordre des champs sont enregistrées automatiquement.

1. (Facultatif) Cliquez sur l’icône **Exporter** du menu ![Exporter dans la page des détails de l’enregistrement](assets/export-icon-in-record-details-page.png) pour exporter l’onglet Détails vers un fichier Word ou PDF. Pour plus d&#39;informations, voir [Exporter les détails d&#39;un enregistrement](/help/quicksilver/planning/records/export-the-record-page.md).

   >[!TIP]
   >
   >L’exportation n’est pas disponible pour les pages de détails personnalisés où les champs sont masqués.


1. (Facultatif) Cliquez sur l’onglet **Connexions** en regard de l’onglet **Détails**. Vous devrez peut-être cliquer sur **Plus** avant de cliquer sur l&#39;onglet **Connexions**.

   Tous les enregistrements ou objets connectés à l’enregistrement sélectionné s’affichent sous les noms du type d’enregistrement ou de l’application à laquelle ils appartiennent.

   ![Onglet Connexions enregistré dans Workfront Planning](assets/connections-tab-on-record-in-workfront-planning.png)

1. (Facultatif) Select le paramètre **Afficher tous les enregistrements** dans le coin supérieur droit de l’onglet Connexions. Tous les types d’enregistrements connectés s’affichent, y compris ceux qui n’ont pas encore d’enregistrements connectés. Par défaut, le bouton (bascule) est désélectionné et les types d’enregistrements sans enregistrements connectés sont masqués.

1. (Facultatif) Cliquez sur **Connexion** pour ajouter d&#39;autres enregistrements aux types d&#39;enregistrements connectés. Pour plus d’informations, consultez [Connecter les enregistrements](/help/quicksilver/planning/records/connect-records.md).

1. (Facultatif) Pointez sur une carte d’enregistrement, puis cliquez sur l’icône Déconnecter l’enregistrement **-**, puis sur **Déconnecter**. <!--this is copied to the Manage the Planning page in Workfront article; update in both articles-->
Voici ce qui se produit :
   * L’enregistrement n’est plus connecté à l’objet Workfront.
   * L’objet Workfront est également supprimé du champ connecté de l’enregistrement dans Workfront Planning.
   * Les valeurs des champs de recherche Workfront liés à l&#39;enregistrement Planning sont également supprimées.

<!--
1. <span class="preview">(Optional and conditional) If your workspace manager created a record type hierarchy for your workspace and if you have records connected to the current record, click the **hierarchy** icon ![Record hierarchy map icon](assets/record-hierarchy-map-icon.png) to open the record hierarchy map. </span>
   <span class="preview">For more information, see the [Manage the record hierarchy map](#manage-the-record-hierarchy-map) section in this article. </span>
-->

## Gérer les champs dans l&#39;onglet Détails de l&#39;enregistrement

{{step1-to-planning}}

1. Cliquez sur la vignette d’un espace de travail.

   L’espace de travail s’ouvre et les types d’enregistrements s’affichent sous forme de cartes.

1. Cliquez sur la vignette d’un type d’enregistrement pour plus de détails.

   La page de type d’enregistrement s’ouvre.

1. Dans une vue de tout type, cliquez sur le nom d’un enregistrement.

   Ou

   Dans la vue du tableau, cliquez sur l’icône **Ouvrir les détails** ![Ouvrir les détails dans le champ du nom du tableau](assets/open-details-icon-in-table-name-field.png) dans la première colonne.

   L’aperçu de l’enregistrement s’ouvre dans la vue.

   ![Zone de détails](assets/details-box.png)

   <!--
   1. (Optional and conditional) If you are using the Production environment, depending on which fields you want to display in the Details page, do one of the following:
      * Select the **Show all fields** setting to include all the record's fields in the **Details** page. This is the default setting. 
      * Deselect the **Show all fields** setting to exclude the record's fields that are hidden in the table view of the record from the **Details** page.
         >[!TIP]
         >
         >* The **Show all fields** setting is available only in the record's Details preview box. It is not available when the record's Details page opens in a browser window.
         >* You cannot add sections to a record's page when you exclude hidden fields in the Details preview box. 
   1. (Optional and conditional) If you are using the Preview environment, the details area opens by default in the **Selected table view fields** view. This displays only the fields that are visible in the table view. 
      >[!TIP]
      >
      >The **Selected table view fields** view is only available when you view records in the table view in the record's details preview page. 
      >The **Selected table view fields** is not available for any other record type view or for the record's details page that opens in a browser window. 
   -->



1. Pour afficher tous les champs, développez le menu déroulant des pages vues, puis sélectionnez **Tous les champs**.
1. (Facultatif) Cliquez sur **Nouveaux détails** pour ajouter une nouvelle page de détails et la personnaliser, puis procédez comme suit :

   1. Dans la zone **Créer une vue**, ajoutez un nom pour la nouvelle page de détails vue, puis cliquez sur **Créer**.
   1. Pointez sur les champs de l’affichage et cliquez sur l’icône **Masquer le champ** ![Masquer l’icône de champ](assets/hide-field-in-details-page-icon.png) à gauche des champs, pour masquer le champ.

      >[!TIP]
      >
      >* Les pages personnalisées sont visibles par toutes les personnes qui accèdent à l’enregistrement.
      >* La dernière page vue que vous choisissez sera celle qui s&#39;ouvre par défaut lorsque vous ouvrez un autre enregistrement du même type.

   1. (Facultatif) Cliquez sur l’icône **Champs** ![Icône Champs](assets/fields-icon.png) en haut de la page de détails, puis masquez ou affichez les champs sur la page Détails.

      >[!TIP]
      >
      >L’icône **Champs** n’est pas disponible lorsque vous affichez la page de détails dans la vue **Tableau sélectionné** ou la vue **Tous les champs**.

   1. (Facultatif) Pour modifier le nom d’une page de détails personnalisée, passez la souris sur le nom de la vue et cliquez sur l’icône **Plus** ![Icône Plus](assets/more-menu.png) , puis cliquez sur **Modifier**.
   1. (Facultatif) Pour supprimer une page de détails personnalisée, passez la souris sur le nom de la vue et cliquez sur l’icône **Plus** ![Icône Plus](assets/more-menu.png), puis cliquez sur **Supprimer**, puis sur **Supprimer** pour confirmer. Les pages vues détaillées supprimées ne peuvent pas être récupérées.

1. (Facultatif) Si vous souhaitez accéder à un enregistrement connecté, cliquez sur le nom de cet enregistrement dans le chemin de navigation en haut de la page des détails.

   Si le nom d&#39;un enregistrement ne s&#39;affiche pas dans le chemin de navigation, cliquez sur **Plus**. Le chemin de navigation s’affiche sur plusieurs lignes. Cliquez sur **Moins** pour raccourcir le chemin de navigation et l’afficher sur une ligne.

   >[!TIP]
   >
   >Vous devez disposer de types d’enregistrements, d’enregistrements et de hiérarchies connectés dans votre espace de travail pour pouvoir afficher les chemins de navigation dans la page des détails de l’enregistrement.

1. (Facultatif) Cliquez sur l’icône **Ouvrir dans un nouvel onglet** ![Ouvrir la zone des détails dans une icône de nouvel onglet](assets/open-details-in-a-new-tab-icon.png) <!--check the icon; they are changing it--> dans le coin supérieur droit de l’aperçu de l’enregistrement pour ouvrir la page de l’enregistrement dans un nouvel onglet.

   La page d&#39;enregistrement **Détails** s&#39;ouvre dans un nouvel onglet.

   ![Page de détails](assets/details-page.png)

1. Dans l’onglet **Détails** de l’enregistrement, cliquez sur l’icône **saisir** ![saisir l’icône](assets/grab-icon.png) à gauche d’un nom de champ, puis faites-la glisser et déposez-la à l’endroit souhaité.

   >[!TIP]
   >
   >Vous pouvez faire glisser des champs vers une autre section.
   >Vous devez avoir au moins un champ dans une section.
   >

   La nouvelle position du champ est mise à jour dans l’aperçu et la page de tous les enregistrements du même type pour tous les utilisateurs qui consultent les enregistrements.

   Toutes les modifications apportées à la disposition de l’aperçu d’enregistrement ou de la page sont enregistrées automatiquement.

## Ajouter une page Enregistrements connectés à un enregistrement

Vous pouvez afficher des informations provenant d&#39;enregistrements ou d&#39;objets connectés en ajoutant un onglet pour une page Enregistrements connectés à la zone des détails d&#39;un enregistrement. Les enregistrements connectés dans une vue Tableau ou Liste sont alors ajoutés à l’onglet.

Pour plus d&#39;informations, voir [Ajouter une page Enregistrements connectés à un enregistrement](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md).


<!--

<div class="preview">

## Manage the record hierarchy map 

Your workspace manager might create record type hierarchies for your workspaces. 

For information, see [Create workspace hierarchies ](/help/quicksilver/planning/architecture/create-workspace-hierarchies.md).

You can see the same hierarchies between the actual records of those types when they are connected. 

Consider the following when working with connected records: 

* You can view the record hierarchy in the breadcrumb of a record at the top of a record Details page. 
* You can view connected records in the Connections page of a record. 
* You can view more information about the connected records, remove them or access their Details page when you display the record hierarchy map on the Connections page. 

To view connected records in the record hierarchy map: 

1. Open a record in the workspace.
1. Go to the **Connections** page.
1. Switch between the display options at the top of the page:
   * **Cards:** Shows connected records as cards.
   * **Map:** Shows connected records as a hierarchy map, with the record you opened in the context of the hierarchy.

1. In the hierarchy man, review the connected records. The top-level record displays in the left of the map. All other records connect to the top-level record or to other records, and the dependencies are connected. 
1. (Optional) Click the **+** icon on a record card to expand the record and see its full details.
1. (Optional) Select a record to open its Details preview page.
1. To change the display of the hierarchy map, do one of the following: 

   * Click **View** to configure fields that you want to display on each card. You can select from all the visible records' fields. The name of the record and the record type display by default. 
   * Click **Expand all**, then **Expand all records** to confirm, to view all connected records in the hierarchy.
   * Click **Collapse all** to view the top-level record and its immediate connections. This is the default view. 
   * Click the **Full screen** icon ![Full screen icon](assets/full-screen-icon.png) to open the hierarchy map in full screen. 
   * Click the **Rotate icon** ![Rotate icon](assets/rotate-icon.png) to rotate the hierarchy and display the top-level record at the top of the hierarchy. All other connections display underneath it. 
   * Click the **Fit to screen icon** ![Fit to screen icon](assets/fit-to-screen-icon.png) to fit the hierarchy map to the screen, or click the magnifying glass to minimize or maximize the display of the hierarchy map. 

1. (Optional) Click **Export**.

      >[!TIP]
      >
      >Before you export, expand the cards that you want to show in full detail. Details that appear only on hover are not included in the export.

1. (Optional) Save or share the exported file.

</div>
-->

<!--

I am not seeing these - should they be added to the top??

## Preview connections from the Details page

Use the hover preview to check connections without leaving the record you're working on.

1. Open a record in the workspace.
2. On the **Details** page, find a connection field.
3. Hover over a connected record to see a preview of its connections.
4. (Optional) Select the connected record to open it.

If a connection field is controlled by a dependent connection, the preview shows which values are currently limiting the available choices.

## Related information

* Connection fields
* Set up workspace permissions
* Connections page

-->


<!--
this content has been moved to the page linked above
Consider the following when adding a Connected records page to a record: 

* You can add a Connected records page to a record after you connected record or object types to the record type from the table view of a record type.

* You can add a Connected records page from a record's preview area or the record's page.

* Connected records pages display only the connected objects or records from one object or record type in a table view. The page does not display all records of that type. 

* You can add Connected records pages for the following connected record or object types:

   * Workfront Planning record types
   * Workfront projects, programs, portfolios, groups, or companies. You can view the connected Workfront objects even when you do not have permissions to access them in Workfront. 

To add a Connected records page:

1. Click the name of the record to open it from any view of a record type page. 
1. Click **Add page** from one of the following areas: 

   * The record's preview window
   * The record's details page, after clicking the **Open in new tab** icon ![Open details in a new tab icon](assets/open-details-in-a-new-tab-icon.png) in the upper-right corner of the preview page.  

   The **Create page** box opens.

   ![Add Connected records page modal](assets/add-connection-view-page-modal.png) 

1. Add the **Page name**, click **Connected records page**, then click **Create**.

   A new connected records page is added as a new tab to the record's page.
   
   The records that are connected to the current record display in the table view.  

      >[!TIP]
      >
      >You must add connected records in the table or Details area of a record before you can display them in a connected records page.

   (^^^^^^All fields of the connected record display in the table view of the connected record's tab.^^^^^^^^)
   
   The first five fields of the connected records display by default. (^^^^No lookup fields display by default.^^^^^^^)

   ![Audience connected table view under campaign details](assets/audience-connected-table-view-under-campaign-details-page.png)

1. (Optional) Search for or click the name of a connected record or object type in the list.

1. (Optional and conditional) In the table view of the connected records page, do any of the following when viewing connected Planning records or any Workfront objects except for projects: 

   * Click the name of a record. This opens the record's page in a new tab. 

   * Click **Connect** at the bottom of the table view to connect more records, then click outside the connection box to close it. The new records are automatically added to the table. 

      For information, see [Connect records](/help/quicksilver/planning/records/connect-records.md).
   * Edit any information from the connected records inline in the table view. 

   * Hover over a connected record's name, then click the **More** menu ![More menu](assets/more-menu.png)
   
      Or 
      
      Select one of the records, then click one of the following options in the blue bar at the bottom of the list: 

      * **View** to open the record page in a new tab
      * **Copy link** to copy a link to the record page
      * **Edit thumbnail** to open the **Record thumbnail** box and edit the record's thumbnail image
      * **Duplicate** to duplicate the connected record. The duplicated record is also connected to the current record.
      * **Insert record above or below** to add new records to the connected record type. New records added here are also connected to the current record. This option is not available in the blue bar when selecting a record in the table.
      * **Delete** to delete the record. Deleting a connected record deletes it from its record type and from everywhere where the record is connected.

      For information about editing records in the table view, see [Edit records](/help/quicksilver/planning/records/edit-records.md). 

      >[!TIP]
      >
      >You can select more than one record or object to delete them.

   * Inline edit any of the Planning records in the table on the Connected records page. 
   
      All other Workfront objects display in a read-only table view and you cannot edit them. 
   
1. (Optional and conditional) In the table view of the connected records page, do any of the following when viewing connected Workfront projects:

     * Click **Connect records** in the upper-right corner of the connected record page to connect existing projects.

      For information, see [Connect records](/help/quicksilver/planning/records/connect-records.md).
     * Inline edit project information in the table.
     * Click **New row** to create a project without a template. The new project is connected to the current record immediately.

         For more information, see [Create Workfront objects from Workfront Planning as you connect them to records](/help/quicksilver/planning/records/create-workfront-objects-from-workfront-planning.md)
     * Hover over a project and click the **More** menu [More menu](assets/more-menu.png)
     
         Or

         Select one or more projects, and notice the blue bar at the bottom of the list, then click one of the following:
         
         * **Delete** to delete the project. Deleting a project disconnects it from the record and moves it to the Workfront's Recycle Bin. 
         * **Disconnect** to disconnect the project from the record. Disconnecting a project removes it and all the values of its lookup fields from the current record.
      
1. (Optional) Double-click the name of the **Connected records page** tab

   Or

   Hover over the name of the tab, then click **More** ![More menu](assets/more-menu.png), then click **Rename** to rename to new Connected view tab.
1. (Optional) Use any of the following view elements in the toolbar of a connected record page to manage the table view:

   * Filters
   * Sort
   * Grouping
   * Fields, to display, hide, or rearrange fields
   * Row height
   * Search

   For information, see [Manage the table view](/help/quicksilver/planning/views/manage-the-table-view.md). 

   >[!NOTE]
   >
   >You cannot create, edit, or delete fields in the table view of a connected record's tab.
   
1. (Optional)  Hover over the name of the Connected records page tab, click **More** ![More menu](assets/more-menu.png), then click **Delete** to remove to tab.
-->


<!--
## Add a Brief page to a record

(^^^^^^^^^^move this content to its own article, like you did above - leave the header here with a link^^^^^^^^^^^^)

You can add a Brief page to the record's preview or pages. 

Brief pages contain the same information as the Details tab, in a read-only format. edit this when we can remove fields from this page
-->

<!--
1. From a record's page view, click the name of a record to open its preview or page.
1. Click **Add page** > **Brief**. 
1. Add the **Page name**, then click **Create**. 
-->
