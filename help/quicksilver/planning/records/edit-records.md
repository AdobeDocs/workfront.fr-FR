---
title: Modifier des enregistrements
description: Vous pouvez modifier les informations d’enregistrement dans la planification Adobe Workfront. Vous devez créer des types d’enregistrement avant de pouvoir commencer à créer et modifier des enregistrements.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 981b8e44-b548-4f94-bf89-5f5dec3a6166
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/yrm4kF5GdUGyOaR1AraNwLk3HHpEm1lEkT6r9HQsd4Q'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '3314'
ht-degree: 25%
---
# Modifier des enregistrements


<span class="preview">Les informations mises en surbrillance sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Vous pouvez modifier les informations d&#39;enregistrement dans Adobe Workfront Planning en modifiant les valeurs des champs associés aux enregistrements.

Vous devez créer des types d’enregistrements avant de pouvoir commencer à créer et modifier des enregistrements.

Pour plus d’informations, consultez [Créer des types d’enregistrements](/help/quicksilver/planning/architecture/create-record-types.md).

Pour plus d’informations sur la création d’enregistrements, voir [Créer des enregistrements](/help/quicksilver/planning/records/create-records.md).

&lt;!— indiquez ici que les champs de la vue Détails sont identiques à ceux de la vue Tableau — cet article est lié à partir de la vue Gérer les enregistrements pour faire référence à ces informations—>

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
   <td role="rowheader"><p>Configuration de licence Adobe Workfront</p></td> 
   <td><p><span class="preview">Vous devez disposer d’un accès en modification aux données financières pour modifier les champs de type devise</span></p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Autorisations d’objet</p></td> 
   <td>   <p>Accorder des autorisations supérieures ou égales à un espace de travail, un type d’enregistrement et gérer les autorisations d’un enregistrement</p>  
   <p>L’administration système a accès à tous les espaces de travail, y compris ceux qu’elle n’a pas créés.</p> </td> 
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
   <td> <p>Standard</p> 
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
   <td>  <p>Contribute or higher permissions to a workspace and record type </a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>  </td> 
  </tr>
  -->

## Remarques concernant la modification des enregistrements

* Vous pouvez modifier les enregistrements que vous avez créés ou qui ont été créés par d’autres personnes, si des autorisations vous ont été accordées à l’espace de travail.
* Vous pouvez modifier les champs d’enregistrement à partir des zones suivantes :

  * Aperçu de l’enregistrement dans une vue d’enregistrement
  * Page des détails de l’enregistrement
  * En ligne, dans une vue de tableau
  * La vue Calendrier et Chronologie, lors du redimensionnement ou du déplacement des enregistrements. Cette opération met à jour les dates des enregistrements.

* Lorsque l’utilisateur modifie un enregistrement dans une vue, les modifications sont immédiatement visibles dans toutes les vues et dans les pages d’enregistrement pour tous les autres utilisateurs.

* Les types de champs suivants sont automatiquement mis à jour et vous ne pouvez pas modifier leurs valeurs manuellement :
  * Champs liés à partir d’autres enregistrements
  * Champs de type Formule
  * Champs système (Créé par, Date de création, Dernière modification par, Date de dernière modification, Date d’approbation, Approuvé par , ID d’enregistrement)
* Si les enregistrements que vous affichez sont liés à d&#39;autres enregistrements, les nouvelles informations des enregistrements que vous modifiez sont répercutées sur les enregistrements liés dans tous les espaces de travail où cet enregistrement est lié.
* Vous ne pouvez pas modifier les enregistrements en masse. <!--this will probably change-->
* Les URL sont reconnues en tant que liens dans des types de champ de texte d’une seule ligne uniquement lorsqu’elles commencent par ce qui suit : http://, https://, ftp:// ou <www>. .
* Vous pouvez ajouter une image de couverture à chaque enregistrement. L’image est unique pour chaque enregistrement et ne s’applique pas à tous les enregistrements en même temps. Pour plus d&#39;informations, voir [Ajouter une image de couverture à un enregistrement](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md).
* Vous pouvez modifier l’ordre des champs dans la page de détails d’un enregistrement. Pour plus d&#39;informations, voir [Gérer la mise en page de la page d&#39;enregistrement](/help/quicksilver/planning/records/manage-the-record-page.md).
* Vous pouvez modifier les dates de début et de fin d&#39;un enregistrement en redimensionnant ou en repositionnant les enregistrements dans les vues Chronologie et Calendrier.

  Vous ne pouvez pas redimensionner ou repositionner des enregistrements lorsque les dates de début et de fin que vous avez choisies pour l&#39;enregistrement sont en lecture seule. Par exemple, vous ne pouvez pas redimensionner ou repositionner l&#39;enregistrement dans une vue chronologique et calendrier lors de l&#39;utilisation de champs de recherche ou de formule pour les dates de début et de fin d&#39;un enregistrement. <!--this also repeats below, for the timeline and the calendar views; also update there, if this changes-->

  Pour modifier les dates des enregistrements, consultez l’une des sections suivantes de cet article :

  * [Modifier un enregistrement dans la vue Calendrier d’un type d’enregistrement](#edit-a-record-in-the-calendar-view-of-a-record-type)
  * [Modifier un enregistrement dans la vue chronologique d’un type d’enregistrement](#edit-a-record-in-the-timeline-view-of-a-record-type)

<div class="preview">

* Les champs de texte et de nombre d’une seule ligne peuvent être définis pour avoir des valeurs uniques. Les valeurs en double sont mises en surbrillance avec un avertissement et ne sont pas enregistrées.

  Les valeurs vides sont ignorées.

  Les doublons ne sont pas mis en surbrillance dans la page Détails de l&#39;enregistrement.

  Pour plus d’informations, consultez [Créer des champs](/help/quicksilver/planning/fields/create-fields.md).

</div>

## Modifier des enregistrements

Vous pouvez modifier un enregistrement à partir des zones suivantes :

* [Vue Tableau](#edit-a-record-inline-in-the-table-view-of-a-record-type)
* [La vue Chronologie](#edit-a-record-in-the-timeline-view-of-a-record-type)
* [La vue Calendrier](#edit-a-record-in-the-calendar-view-of-a-record-type)
* [Aperçu de l’enregistrement dans une vue](#edit-a-record-from-the-records-preview-in-a-view)
* [La page de l’enregistrement](#edit-a-record-from-the-records-page)
* [Objet Workfront dans la section Planning](#edit-a-record-from-a-workfront-object-in-the-planning-section)

### Modifier un enregistrement en ligne dans la vue de tableau d’un type d’enregistrement

Lorsque vous modifiez des enregistrements dans la vue Tableau, le champ qui est modifié par d’autres utilisateurs au moment où vous affichez l’enregistrement est indiqué.

Pour plus d’informations, consultez la section [Gérer les vues des enregistrements](/help/quicksilver/planning/views/manage-record-views.md).

Lorsque vous ajoutez un nouvel enregistrement après le dernier enregistrement d&#39;un regroupement ou d&#39;un sous-regroupement, Workfront met automatiquement à jour les champs inclus dans les regroupements pour les nouveaux enregistrements. Si nécessaire, vous pouvez modifier manuellement ces champs, afin que les enregistrements puissent être supprimés du regroupement.

Pour plus d’informations, voir [Créer des enregistrements](/help/quicksilver/planning/records/create-records.md).

{{step1-to-planning}}

1. Cliquez sur l’espace de travail dont vous souhaitez modifier les enregistrements

   L’espace de travail s’ouvre et les types d’enregistrements s’affichent sous forme de cartes.
1. Cliquez sur la vignette d’un type d’enregistrement pour plus de détails.

   La page de type d’enregistrement s’ouvre.
1. (La cas échéant) Cliquez sur l’onglet d’une vue de tableau ou sur **+ Affichage** pour créer une vue de tableau. La vue de tableau doit être la vue par défaut, sauf si vous avez consulté le type d’enregistrement dans un autre type de vue lors de votre dernier accès.

   Les enregistrements associés au type d’enregistrement sélectionné s’affichent dans la vue Tableau.

1. (Facultatif) Cliquez sur la zone de recherche et ajoutez un mot-clé pour trouver un enregistrement à modifier.

   <!--
    >[!TIP]
    >
    >You can use the following keyboard combination to open the global search box from any Workfront Planning page and search for records:
    >
    >* CTRL+K for Windows
    >* ⌘+K for Mac
    >
    >![Global search box](assets/global-search-box.png)
    -->

   <!--update the screen shot above-->

1. Cliquez dans la ligne d’un enregistrement pour commencer à modifier les informations sur l’enregistrement intégré.

   >[!TIP]
   >
   >  Vous ne pouvez pas modifier les informations des champs suivants, car ils sont en lecture seule et Workfront les met automatiquement à jour :
   >  
   >  * Champs de recherche de connexion créés en connectant des types d’enregistrements et en ajoutant des champs de recherche. Pour plus d’informations, consultez la section [Connecter des types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).
   >  * Champs des types suivants : Créé par, Date de création, Dernière modification par, Date de dernière modification et Formule

1. (Facultatif et la cas échéant) Lorsque vous modifiez un champ de type Paragraphe, utilisez les options de mise en forme de **Texte enrichi** suivantes :

   * Gras
   * Italiques
   * Souligner
   * Ajouter un lien
   * Ajouter une liste à puces
   * Ajouter une liste numérotée

   ![Barre d’outils de texte enrichi sur le champ de paragraphe](assets/rich-text-toolbar-on-paragraph-field.png)


1. <span class="preview">(Facultatif) Cliquez sur l’icône **Développer l’éditeur** ![icône Développer](assets/expand-icon.png) dans le coin supérieur droit de la zone d’édition de texte enrichi pour l’agrandir, ajouter vos modifications, puis cliquez sur **Enregistrer**.</span>


1. (facultatif) Double-cliquez sur un champ d’enregistrement connecté pour ajouter des enregistrements ou des objets connectés à un autre enregistrement. Pour plus d’informations, consultez [Connecter des enregistrements](/help/quicksilver/planning/records/connect-records.md).
1. Appuyez sur **Entrée** sur votre clavier ou cliquez en dehors d’une ligne pour enregistrer vos modifications. Les modifications sont enregistrées automatiquement. Un indicateur **Enregistré** s’affiche brièvement dans le coin supérieur droit de la vue Tableau pour indiquer que les modifications ont été enregistrées.

1. (Facultatif) Pour copier et coller des informations d’un champ vers un autre, effectuez l’une des opérations suivantes :

   * Copiez une ou plusieurs valeurs existantes d&#39;un champ, puis collez-les dans un champ du même type sur un autre enregistrement
   * Cliquez sur l’en-tête de colonne d’une colonne pour la sélectionner et la copier, puis cliquez sur l’en-tête de colonne d’une autre colonne et collez le contenu de la colonne copiée. Les colonnes doivent contenir des types de champ similaires.
   * Lorsque vous appuyez sur la touche Maj, cliquez pour sélectionner plusieurs lignes d’un tableau, copiez les informations des lignes sélectionnées, puis cliquez sur une autre ligne et collez les informations sélectionnées dans la nouvelle ligne, puis sur les lignes suivantes. Cela n’est pas possible dans l’environnement de Prévisualisation.
   * Copiez les informations d’une cellule, puis sélectionnez plusieurs cellules et collez les mêmes informations dans plusieurs cellules. Vous pouvez sélectionner plusieurs cellules et coller les mêmes informations dans plusieurs cellules à partir de lignes et de colonnes adjacentes.
   * Select le coin inférieur droit d’une cellule existante contenant les informations à copier, puis faites-la glisser sur les cellules adjacentes dans lesquelles vous souhaitez coller les mêmes informations. Toutes les cellules doivent contenir le même type d’informations.

     ![Coin inférieur droit glissable pour le copier-coller en mode Tableau](assets/dragable-lower-right-corner-for-copy-paste-in-table-view.png)

   * Copiez une ou plusieurs cellules d’une source externe (par exemple, un fichier Excel), puis collez-les dans l’un des types de champs suivants :

     * Champs Personnes. Seuls les champs comportant une seule valeur sont pris en charge.
     * Champs de texte.
     * Sélectionnez des champs.
     * Champs numériques, de pourcentage et monétaires.

   Vous ne pouvez pas copier d’informations provenant d’une source externe et les coller dans d’autres types de champs, y compris les champs de connexion de Workfront ou d’autres applications.

   <!--
    * Workfront Planning connection fields.  
        This is not possible in the Preview environment.
    -->


   >[!NOTE]
   >
   >Tenez compte des points suivants :
   >
   >* Utilisez les raccourcis clavier suivants pour copier et coller des informations :
   >   * Copier : Ctrl + C (⌘ + C pour Mac)
   >   * Coller : Ctrl + V (⌘ + V pour Mac)
   >
   >* Vous ne pouvez pas copier et coller des valeurs de champ dans la page des détails de l’enregistrement. Cette fonctionnalité n’est prise en charge que dans la vue de tableau d’un type d’enregistrement.
   >* Vous ne pouvez pas copier et coller les valeurs des champs suivants :
   >
   >    * Champs de recherche créés lors de la connexion de types d’enregistrements. Vous pouvez copier et coller des champs d’enregistrement liés. Pour plus d’informations, voir [Connecter des types d’enregistrement](/help/quicksilver/planning/architecture/connect-record-types.md).
   >    * Champs des types suivants : Créé par, Date de création, Dernière modification par, Date de dernière modification
   >* Lorsque vous copiez et collez des champs de connexion ou sélectionnez des valeurs de champ, les valeurs que vous copiez doivent d&#39;abord exister dans Workfront Planning.

1. (Facultatif) Utilisez les raccourcis clavier suivants pour annuler ou rétablir la modification ou la copie et le collage des informations d’enregistrement :

   * Ctrl + Z (⌘ + Z pour Mac) pour annuler une modification
   * Ctrl + Maj + Z (⌘ + Maj + Z pour Mac) pour rétablir une modification

   >[!TIP]
   >
   >Vous pouvez utiliser les raccourcis clavier plusieurs fois de suite pour annuler plusieurs modifications.

1. (Facultatif) Cliquez sur le menu **Plus** ![Plus](assets/more-menu.png) à droite du nom de l’enregistrement et choisissez l’une des options suivantes :

   * **Afficher** ou **Ouvrir dans un nouvel onglet** : la page d’enregistrement s’ouvre.
   * **Copier le lien** : pour copier un lien vers la page de l’enregistrement.
   * **Modifier la miniature** : pour ajouter une miniature à un enregistrement.
     Pour plus d’informations, voir [Ajouter une miniature à un enregistrement](/help/quicksilver/planning/records/add-thumbnails-to-records.md).
   * **Dupliquer** : cela crée un doublon identique de l’enregistrement.
   * **Insérer un enregistrement ci-dessus/ Insérer un enregistrement ci-dessous** : ajoute une nouvelle ligne afin que vous puissiez ajouter un nouvel enregistrement. Cela n’est pas possible dans l’environnement de Prévisualisation.
   * **Supprimer** : pour supprimer l’enregistrement. Les enregistrements supprimés sont enregistrés dans la zone Récemment supprimés pendant 30 jours au maximum.


### Modifier un enregistrement dans la vue chronologique d’un type d’enregistrement

<!--add another step about drag and drop here when that is available-->

1. Ouvrez la page de type d’enregistrement dans une vue chronologique. Pour plus d’informations, consultez [Gérer la vue chronologique](/help/quicksilver/planning/views/manage-the-timeline-view.md).

1. Pointez sur les extrémités de la barre d&#39;un enregistrement, cliquez, faites glisser et déposez sa marge sur une autre date. Cette opération met automatiquement à jour la date de début ou de fin de l’enregistrement.

   ![Barre à gauche en mode Chronologie à redimensionner](assets/left-end-bar-handle-to-resize-timeline-view.png)

1. Cliquez et maintenez une barre d’enregistrement enfoncée, puis faites-la glisser et déposez-la à un autre emplacement pour mettre à jour sa chronologie et ses dates. Les dates de début et de fin de l’enregistrement sont mises à jour automatiquement.

   >[!IMPORTANT]
   >
   >Vous ne pouvez pas faire glisser et déposer les extrémités d&#39;une barre d&#39;enregistrement, ni faire glisser et déposer l&#39;enregistrement vers une autre date lorsque les dates de début et de fin que vous avez choisies pour l&#39;enregistrement sont en lecture seule. Par exemple, vous ne pouvez pas redimensionner ou repositionner l&#39;enregistrement dans une vue chronologique lors de l&#39;utilisation de champs de recherche ou de formule pour les dates de début et de fin d&#39;un enregistrement. <!--this also repeats in Considerations and in editing in the calendar view; also update there, if this changes-->

1. Cliquez sur la barre d’un enregistrement pour ouvrir sa zone de détails et modifier tous les champs.

   Pour plus d&#39;informations, consultez la section [Modifier un enregistrement à partir de l&#39;aperçu de l&#39;enregistrement dans une vue](#edit-a-record-from-the-records-preview-in-a-view) de cet article.

### Modifier un enregistrement dans la vue Calendrier d’un type d’enregistrement

1. Ouvrez la page de type d’enregistrement dans une vue Calendrier. Pour plus d&#39;informations, consultez [Gérer la vue Calendrier](/help/quicksilver/planning/views/manage-the-calendar-view.md).
1. (Conditionnel) Pointez sur les extrémités de la barre d’un enregistrement dans la vue Calendrier, puis cliquez sur ses marges, faites-les glisser et déposez-les vers une autre date. Cette opération met automatiquement à jour la date de début ou de fin de l’enregistrement.

   ![Barre à gauche de la vue Calendrier à redimensionner](assets/left-end-bar-handle-to-resize-calendar-monthly-view.png)

1. Cliquez et maintenez une barre d’enregistrement enfoncée, puis faites-la glisser et déposez-la à un autre emplacement pour mettre à jour sa chronologie et ses dates. Les dates de début et de fin de l’enregistrement sont mises à jour automatiquement.

   >[!IMPORTANT]
   >
   >Vous ne pouvez pas faire glisser et déposer les extrémités d&#39;une barre d&#39;enregistrement, ni faire glisser et déposer l&#39;enregistrement vers une autre date lorsque les dates de début et de fin que vous avez choisies pour l&#39;enregistrement sont en lecture seule. Par exemple, vous ne pouvez pas redimensionner ou repositionner l&#39;enregistrement dans une vue Calendrier lors de l&#39;utilisation de champs de recherche ou de formule pour les dates de début et de fin d&#39;un enregistrement. <!--this also repeats in Considerations and in editing in the timeline view; also update there, if this changes-->

1. Cliquez sur la barre d’un enregistrement pour ouvrir sa zone de détails et modifier tous les champs.

   Pour plus d&#39;informations, consultez la section [Modifier un enregistrement à partir de l&#39;aperçu de l&#39;enregistrement dans une vue](#edit-a-record-from-the-records-preview-in-a-view) de cet article.

### Modifier un enregistrement à partir de l&#39;aperçu de l&#39;enregistrement dans une vue

{{step1-to-planning}}

1. Cliquez sur l’espace de travail dont vous souhaitez modifier les enregistrements

   L’espace de travail s’ouvre et les types d’enregistrements s’affichent sous forme de cartes.

1. Cliquez sur la vignette d’un type d’enregistrement pour plus de détails.

   La page de type d’enregistrement s’ouvre.

1. Dans une vue de n’importe quel type, cliquez sur l’enregistrement

   Ou

   Dans la vue du tableau, cliquez sur l’icône **Ouvrir les détails** ![Ouvrir l’icône des détails dans le champ du nom du tableau](assets/open-details-icon-in-table-name-field.png) dans la première colonne. L’aperçu de l’enregistrement s’ouvre dans la vue.

   ![Zone de détails](assets/details-box.png)

1. (Facultatif) Cliquez sur le menu **Plus** à droite du titre de l&#39;enregistrement, puis cliquez sur **Renommer**. Cette action met à jour le champ qui s’affiche en tant que titre de l’enregistrement.

   Le titre de l’enregistrement est le champ principal de l’enregistrement lorsqu’il est affiché dans une vue Tableau. Pour plus d&#39;informations, consultez [Présentation des champs de Principal](/help/quicksilver/planning/fields/primary-field-overview.md).

1. Commencez à modifier les informations du champ dans l’aperçu de l’enregistrement.

   >[!TIP]
   >
   >  Vous ne pouvez pas modifier les informations des champs suivants, car ils sont en lecture seule et Workfront les met automatiquement à jour :
   >  
   >  * Champs de recherche d&#39;autres enregistrements créés en connectant des types d&#39;enregistrements. Pour plus d’informations, consultez la section [Connecter des types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).
   >  * Champs des types suivants : Créé par, Date de création, Dernière modification par, Date de dernière modification et Formule

1. (Facultatif) Cliquez sur le cercle de couleur à gauche du nom d’enregistrement pour modifier la couleur d’enregistrement.
Les enregistrements sont automatiquement affectés de couleurs lors de leur création. Cliquez sur **Nuanciers** ou **Personnalisés** pour sélectionner une nouvelle couleur.

1. (Facultatif) Cliquez sur **Ajouter une couverture** pour ajouter une image de couverture à l’enregistrement. Pour plus d&#39;informations, voir [Ajouter une image de couverture à un enregistrement](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md).

1. (Facultatif) Pointez sur l’icône de miniature, puis cliquez sur **Plus** ![Menu Plus](assets/more-menu.png) > **Modifier la miniature** pour ajouter une image de miniature. Pour plus d’informations, voir [Ajouter une miniature à un enregistrement](/help/quicksilver/planning/records/add-thumbnails-to-records.md).

   Workfront enregistre automatiquement vos modifications.

1. (Facultatif) Cliquez sur l’**indicateur en temps réel** ![icône d’indicateur en temps réel](assets/real-time-indicator-icon.png) dans le coin supérieur droit de la zone de prévisualisation de l’enregistrement, puis activez le paramètre **Afficher les collaborateurs** pour mettre en surbrillance les champs modifiés par d’autres personnes en temps réel.

   Les noms et avatars de tous les utilisateurs accédant à l’enregistrement en même temps s’affichent dans cette zone.

   Lorsque le paramètre est désactivé, les avatars et les noms sont répertoriés dans la zone des indicateurs en temps réel, et les champs en cours d’édition ne sont pas mis en surbrillance.

   ![Zone d&#39;aperçu d&#39;enregistrement développé de l&#39;indicateur en temps réel](assets/real-time-indicator-expanded-record-preview-box.png)

1. (Facultatif) Cliquez sur le menu **Exporter** ![Icône Exporter dans la page des détails de l&#39;enregistrement](assets/export-icon-in-record-details-page.png) pour exporter les détails de l&#39;enregistrement. Pour plus d&#39;informations, voir [Exporter les détails d&#39;un enregistrement](/help/quicksilver/planning/records/export-the-record-page.md).

1. (Facultatif) Cliquez sur l’icône **Ouvrir dans un nouvel onglet** ![Ouvrir les détails dans une icône de nouvel onglet](assets/open-details-in-a-new-tab-icon.png) <!--check the icon; they are changing it--> dans le coin supérieur droit de l’aperçu de l’enregistrement pour ouvrir la page de l’enregistrement dans un nouvel onglet. Poursuivez la modification de l’enregistrement, comme décrit dans la section [Modifier un enregistrement à partir de la page de l’enregistrement](#edit-a-record-from-the-records-page) de cet article.

### Modifier un enregistrement à partir de la page de l’enregistrement

{{step1-to-planning}}

1. Cliquez sur l’espace de travail dont vous souhaitez modifier les enregistrements

   L’espace de travail s’ouvre et les types d’enregistrements s’affichent sous forme de cartes.

1. Cliquez sur la vignette d’un type d’enregistrement pour plus de détails.

   La page de type d’enregistrement s’ouvre.

1. Utilisez l’une des méthodes suivantes :

   * Depuis n&#39;importe quel affichage, accédez à l&#39;aperçu de l&#39;enregistrement, comme décrit dans la section [Modifier un enregistrement à partir de l&#39;aperçu de l&#39;enregistrement dans un affichage](#edit-a-record-from-the-records-preview-in-a-view) de cet article, puis cliquez sur l&#39;icône **Ouvrir dans un nouvel onglet** ![Ouvrir les détails dans une icône de nouvel onglet](assets/open-details-in-a-new-tab-icon.png) <!--check the icon; they are changing it--> dans le coin supérieur droit de l&#39;aperçu de l&#39;enregistrement pour ouvrir la page de l&#39;enregistrement dans un nouvel onglet.

   * Dans la vue **Tableau**, passez la souris sur le nom d&#39;un enregistrement, puis cliquez sur le menu **Plus** ![Plus](assets/more-menu.png), puis cliquez sur **Affichage**

     ![Menu contextuel pour la ligne d&#39;enregistrement](assets/contextual-menu-for-record-row.png)

     La page de l’enregistrement s’ouvre.

     ![Page de détails](assets/details-page.png)

1. (Facultatif) Cliquez sur le menu **Plus** à droite du titre de l&#39;enregistrement, puis cliquez sur **Renommer**. Cette action met à jour le champ qui s’affiche en tant que titre de l’enregistrement.

   Le titre de l’enregistrement est le champ principal de l’enregistrement lorsqu’il est affiché dans une vue Tableau. Pour plus d’informations, consultez la section [Gérer la vue en tableau](/help/quicksilver/planning/views/manage-the-table-view.md).

1. Cliquez sur un champ modifiable de la page d’enregistrement pour le modifier.

   >[!TIP]
   >
   >  Vous ne pouvez pas modifier les informations des champs suivants, car ils sont en lecture seule et Workfront les met automatiquement à jour :
   >  
   >  * Champs liés créés par la connexion des types d’enregistrements. Pour plus d’informations, consultez la section [Connecter des types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).
   >  * Champs des types suivants : Créé par, Date de création, Dernière modification par, Date de dernière modification et Formule

1. (Facultatif) Cliquez sur l’icône d’information située à droite de n’importe quel champ qui l’affiche pour afficher la description d’un champ.
1. (Facultatif) Cliquez sur le cercle de couleur à gauche du nom d’enregistrement pour modifier la couleur d’enregistrement.
Les enregistrements sont automatiquement affectés de couleurs lors de leur création. Cliquez sur **Nuanciers** ou **Personnalisés** pour sélectionner une nouvelle couleur.

   ![Zone du sélecteur de couleurs pour la zone des détails de l’enregistrement](assets/color-picker-box-for-record-color-in-details-page.png)

1. (Facultatif) Cliquez sur **Ajouter une couverture** pour ajouter une image de couverture à l’enregistrement

   Ou

   Pointez sur l’image de couverture existante, puis cliquez sur le menu **Plus** ![Plus](assets/more-menu.png) > **Charger** pour ajouter une nouvelle image de couverture pour l’enregistrement.

   Pour plus d&#39;informations, voir [Ajouter une image de couverture à un enregistrement](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md).

1. (Facultatif) Pointez sur une miniature existante ou sur l’**icône de miniature** ![Icône d’enregistrement de miniature sur la page de détails](assets/record-thumbnail-icon-on-details-page.png), puis cliquez sur le menu **Plus** ![Plus](assets/more-menu.png) > **Modifier la miniature** pour ajouter une miniature à l’enregistrement.

   Pour plus d’informations, voir [Ajouter une miniature à un enregistrement](/help/quicksilver/planning/records/add-thumbnails-to-records.md).

   Workfront enregistre automatiquement vos modifications.

1. (Facultatif) Cliquez sur l’icône **indicateur en temps réel** ![indicateur en temps réel](assets/real-time-indicator-icon.png) dans le coin supérieur droit de la page de l’enregistrement, puis activez le paramètre **Afficher les collaborateurs** pour mettre en surbrillance les champs modifiés par d’autres utilisateurs en temps réel.

   Les noms et avatars de tous les utilisateurs accédant à l’enregistrement en même temps s’affichent dans cette zone.

   Lorsque le paramètre est désactivé, les avatars et les noms sont répertoriés dans la zone des indicateurs en temps réel, et les champs en cours d’édition ne sont pas mis en surbrillance.

   ![Zone d&#39;aperçu d&#39;enregistrement développé de l&#39;indicateur en temps réel](assets/real-time-indicator-expanded-record-preview-box.png)

1. (Facultatif) Cliquez sur le menu **Exporter** ![Icône Exporter dans la page des détails de l&#39;enregistrement](assets/export-icon-in-record-details-page.png) pour exporter les détails de l&#39;enregistrement. Pour plus d&#39;informations, voir [Exporter les détails d&#39;un enregistrement](/help/quicksilver/planning/records/export-the-record-page.md).


## Modifier un enregistrement à partir d&#39;un objet Workfront dans la section Planning

Après avoir connecté des enregistrements à des objets Workfront, vous pouvez modifier les enregistrements Workfront Planning dans Workfront à partir de la section Planning de l’objet.

Pour plus d&#39;informations, voir [Gérer les connexions d&#39;enregistrement à partir d&#39;objets Workfront](/help/quicksilver/planning/records/manage-records-in-planning-section.md).

## Modifier les paramètres de champ à sélection unique ou multiple lors de la mise à jour de leurs valeurs

<!--some of this information is also available in Edit fields article - update both when necessary-->

Lorsque vous mettez à jour les informations d’un champ à sélection unique ou multiple, vous pouvez ajouter de nouveaux choix au champ, sans avoir à modifier le champ.

>[!IMPORTANT]
>
>La fonctionnalité décrite dans cette section n’est disponible que dans la vue Tableau. Il n’est disponible dans aucune autre zone où des champs à sélection unique ou multiple s’affichent.

**EXEMPLE**

Vous pouvez avoir un champ à sélection unique appelé Statut qui comporte les choix Nouveau et Fermé, et vous souhaitez ajouter un choix pour un statut En cours . Vous pouvez ajouter ce choix en effectuant l’une des opérations suivantes :

* Modification du champ. Pour plus d’informations, voir [Modifier les champs](/help/quicksilver/planning/fields/edit-fields.md)
* Ajout d’une nouvelle option lors de la modification de l’enregistrement en mode Tableau, comme décrit ci-dessous.

Pour ajouter un nouveau choix à un champ de sélection existant lors de la modification d’un enregistrement :

1. Accédez à une page de type d’enregistrement et ouvrez la vue Tableau .
1. Ajoutez le champ à sélection unique ou multiple auquel vous souhaitez ajouter un choix en mode Tableau sous la forme d’une nouvelle colonne. Pour plus d’informations, consultez [Créer des champs](/help/quicksilver/planning/fields/create-fields.md).
1. Commencez à modifier le champ en ligne en double-cliquant sur la cellule du champ.
1. Saisissez le nom du choix que vous souhaitez ajouter, puis cliquez sur **Ajouter un choix**.

   ![Ajouter un choix dans un champ à sélection unique en mode Tableau](assets/add-choice-in-table-view-for-single-select-field.png)

   Le nouveau choix est ajouté immédiatement au champ à sélection unique.

   Une nouvelle valeur de choix est également ajoutée à chaque choix. Vous pouvez utiliser les valeurs de choix dans les appels API ou d’autres intégrations. Pour plus d’informations, consultez [Créer des champs](/help/quicksilver/planning/fields/create-fields.md).


