---
title: Créer des champs
description: Dans la planification Adobe Workfront, vous pouvez créer des champs personnalisés pour chaque type d’enregistrement. Vous pouvez ensuite associer le champ à des enregistrements de la planification Workfront.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 7e2bb0ee-5f25-4307-9fec-876590c0ae1a
last-update: '2026-04-01T18:23:03.000Z'
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
TQID: 'https://experienceleague.adobe.com/S5Cb-wdfeCKuogJgIlfVZ-J3rUn0ca0NG1-SSD2SPJA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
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
source-wordcount: '6351'
ht-degree: 33%
---
<!--
Should the structure of this article be like this other one: https://experienceleague.adobe.com/docs/workfront/using/administration-and-setup/customize/custom-forms/custom-form-builder/use-the-custom-form-builder/add-a-custom-field-to-a-custom-form.html?lang=en ??
-->

<!--
will they add a way to create fields elsewhere than in a table?! - how will that change the structure of this article? 
-->

<!--
Do we need this for FORMULAS: when we release permissions to RECORDS and we release referring lookup fields in a formula field, update considerations to say that lookup fields from linked records depends on the permissions to the record; if they have no permissions to view a linked record, they won't be able to use that records's lookup fields in a formula - not sure is needed??
-->

# Créer des champs


<span class="preview">Les informations mises en surbrillance sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Dans la planification Adobe Workfront, vous pouvez créer des champs personnalisés pour des types d’enregistrements. Vous pouvez ensuite associer les champs à des enregistrements de la planification Workfront afin d’améliorer les informations d’enregistrement.

Vous devez créer des types d’enregistrements avant de pouvoir créer des champs à associer à ceux-ci. Pour plus d’informations, consultez [Créer des types d’enregistrements](/help/quicksilver/planning/architecture/create-record-types.md).

Dans Workfront Planning, vous pouvez créer des champs des manières suivantes :

* [À partir de zéro](#create-fields-from-scratch)
* [En connectant des types d’enregistrement](#create-fields-by-connecting-record-types)
* [En créant un type d’enregistrement](#create-fields-by-creating-a-record-type)
* [En créant un espace de travail à partir d’un modèle](#create-fields-by-creating-a-workspace-from-a-template)
* [En important des types d’enregistrements à l’aide d’un fichier Excel ou CSV](#create-fields-when-importing-record-types-from-a-csv-or-excel-file)
* [En important des copies de champs Workfront existants](#create-fields-by-importing-them-from-workfront)

Pour plus d’informations sur les champs Workfront Planning, consultez la [présentation des champs Workfront Planning](/help/quicksilver/planning/fields/fields-overview.md).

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
   <td><p> Standard </p>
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
   <td>   <p>Manage permissions to a workspace and record type</a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create.</p> </td> 
  </tr> 
</tbody> 
</table>
-->


## Considérations relatives aux champs d’enregistrement

* Vous ne pouvez créer des champs qu’à partir de la vue Tableau.
* Dans l’environnement de production , les nouveaux champs ajoutés sont visibles depuis toutes les vues du tableau.

  <span class="preview">Dans l&#39;environnement Aperçu, les nouveaux champs ajoutés sont ajoutés en tant que champs masqués dans toutes les vues de tableau qui les contiennent. Les nouveaux champs sont visibles dans la vue que vous utilisez pour les ajouter. </span>
* Pour obtenir une liste complète des points à prendre en compte concernant les champs d’enregistrement, consultez [Présentation des champs Workfront Planning](/help/quicksilver/planning/fields/fields-overview.md).

## Créer des champs en connectant des types d’enregistrement

Vous pouvez créer des champs d’enregistrement liés lorsque vous ajoutez une nouvelle connexion entre deux types d’enregistrement ou un type d’enregistrement et des types d’objet à partir d’autres applications.

Pour plus d’informations sur la connexion des types d’enregistrements Workfront Planning, voir [Connecter des types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).

<!--

## Create fields by importing record types using an Excel or CSV file
For more information, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md).
-->

## Créer des champs en créant un type d’enregistrement

Lorsque vous créez un type d’enregistrement, plusieurs champs associés au nouveau type d’enregistrement sont également créés par défaut. Pour plus d’informations, consultez la section [Créer des types d’enregistrements](/help/quicksilver/planning/architecture/create-record-types.md).

## Créer des champs en créant un espace de travail à partir d’un modèle

La planification Adobe Workfront crée des champs pour les types d’enregistrement lorsque vous créez un espace de travail à partir d’un modèle.

Pour plus d’informations, consultez la section [Créer des espaces de travail](/help/quicksilver/planning/architecture/create-workspaces.md).



## Créer des champs lors de l’importation de types d’enregistrements à partir d’un fichier CSV ou Excel

Vous pouvez importer des champs lorsque vous importez des types d’enregistrements à l’aide d’un fichier CSV ou Excel.

Pour plus d’informations, consultez la section [Créer des types d’enregistrement](/help/quicksilver/planning/architecture/create-record-types.md).

## Créer des champs en les important depuis Workfront

>[!IMPORTANT]
>
>La création de champs par importation à partir de Workfront n&#39;est pas disponible pour les clients qui ont acheté Planning en tant que produit autonome.

Vous pouvez importer des copies de champs Workfront existants.

L’importation de champs depuis Workfront crée une copie de chaque champ pour un type d’enregistrement Workfront Planning.

Une fois les champs copiés, ils sont indépendants les uns des autres et n’échangent pas d’informations.

Pour plus d’informations, voir [Importer des champs depuis Workfront](/help/quicksilver/planning/fields/import-fields-from-workfront.md).


## Créer des champs à partir de zéro {#create-fields-from-scratch}

<!--in a table (not sure if this can be done elsewhere?!-->

<!--the first 3 steps are the same as in Import fields from Workfront-->

{{step1-to-planning}}

1. Cliquez sur l’espace de travail pour lequel vous souhaitez créer des champs.

   L’espace de travail et les types d’enregistrement s’affichent.

   >[!TIP]
   >
   >Vous ne pouvez pas créer de champs pour les types d’enregistrements globaux dans leurs espaces de travail secondaires dans l’environnement de production.
   >
   ><span class="preview">Vous pouvez créer des champs pour un type d&#39;enregistrement global dans l&#39;espace de travail secondaire de l&#39;environnement Aperçu. Les champs locaux d’un espace de travail secondaire ne sont visibles qu’à partir de cet espace de travail. </span>


1. Cliquez sur la carte d’un type d’enregistrement.

   Tous les enregistrements existants associés au type d’enregistrement s’affichent dans les lignes de la vue Tableau.

   >[!TIP]
   >
   >    Si aucun enregistrement ne s’affiche, il se peut que vous n’ayez encore aucun enregistrement ou qu’un filtre appliqué limite ce que vous voyez à l’écran.

   Tous les champs existants associés au type d’enregistrement s’affichent dans les colonnes de la vue Tableau.

   >[!TIP]
   >
   >    Certains champs peuvent être masqués. Cliquez sur Champs et activez le bouton (bascule) des champs que vous souhaitez afficher en tant que colonnes dans la vue Tableau.

1. Cliquez sur l’icône **+** dans le coin supérieur droit de la vue Tableau

   Ou

   Pointez sur l’en-tête d’une colonne, cliquez sur la flèche pointant vers le bas après le nom du champ, puis cliquez sur **Insérer à gauche** ou **Insérer à droite** pour ajouter le nouveau champ.
1. Dans l’onglet **Nouveau champ**, recherchez un type de champ dans la case **Type de champ** ou effectuez une sélection parmi les types de champ suivants :

   Dans l’onglet **Nouveau champ**, recherchez un type de champ dans la zone **Type de champ** à l’aide d’un mot-clé associé ou sélectionnez l’un des types de champs répertoriés ci-dessous.

   >[!TIP]
   >
   >    Vous pouvez taper « Budget » et les types de champs Nombre et Devise s’affichent dans une liste courte.



   * [Texte à une ligne](#single-line-text)
   * [Paragraphe](#paragraph)
   * [Sélection multiple](#multi-select)
   * [Sélection unique](#single-select)
   * [Date](#date)
   * [Nombre](#number)
   * [Pourcentage](#percentage)
   * [Devise](#currency)
   * [Case à cocher](#checkbox)
   * [Formule](#formula)
   * [Personnes](#people)
   * [Créé par](#created-by)
   * [Date de création](#created-date)
   * [Dernière modification par](#last-modified-by)
   * [Date de dernière modification](#last-modified-date)
   * [ID de l’enregistrement](#record-id)
   <!--
    * [Approved date](#approved-date)
    * [Approved by](#approved-by)
    -->
   <!--
    * [Object](#object-field-type)
    
    <div class="preview">

    * [Document](#document)

    </div>
    -->

   >[!IMPORTANT]
   >
   >* Les noms de champ doivent être uniques par type d’enregistrement.
   >
   ><!--* <span class="preview">Field names cannot contain brackets, parentheses, colons, braces, or formula expressions.</span>-->
   >
   >* Une fois enregistré, vous ne pouvez pas modifier le type de champ.
   >
   >* Vous pouvez utiliser n’importe quel mot-clé associé à l’un des noms de type de champ. Par exemple, une recherche pour « Budget » affichera le type de champ Numéro ou Devise.

1. Poursuivez en ajoutant chaque champ, comme décrit dans les sections ci-dessous.
1. (Facultatif et conditionnel) Après avoir ajouté un champ, passez la souris sur le nom du champ dans l’en-tête de colonne de la vue Tableau et cliquez sur le menu déroulant **Plus**, puis **Modifier le champ** pour modifier le champ.

   Pour plus d’informations, voir [Modifier les champs](/help/quicksilver/planning/fields/edit-fields.md).
1. (Facultatif et conditionnel) Après avoir ajouté un champ, passez la souris sur le nom du champ dans l’en-tête de colonne de la vue Tableau et cliquez sur le menu déroulant **Plus**, puis **Supprimer** pour supprimer le champ.

   Pour plus d’informations, voir [Supprimer des champs](/help/quicksilver/planning/fields/delete-fields.md).

1. (Facultatif et conditionnel) Après avoir ajouté un champ, passez la souris sur le nom du champ dans l’en-tête de colonne de la vue Tableau et cliquez sur le menu déroulant **Plus**, puis **Partager le champ** pour partager le champ.

   Pour plus d&#39;informations, voir [Partager les champs](/help/quicksilver/planning/access/share-fields.md).

### Texte à une ligne {#single-line-text}

Les champs de texte d’une seule ligne capturent des informations alphanumériques limitées. Vous pouvez, par exemple, capturer les informations de la personne propriétaire, des parties prenantes, de l’équipe ou de l’entité organisationnelle dans un champ de texte d’une seule ligne. Le contenu d’un champ de texte d’une seule ligne peut avoir jusqu’à 1 000 caractères. <!-- used to be 250 but just tested with 1000 and it allowed this as a maximum. -->

1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Texte à une ligne**.

   ![Type de champ de texte monoligne](assets/single-line-text-field-type.png)

1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :
   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans un tableau ou dans la page Détails de l&#39;enregistrement. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur l&#39;en-tête de colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.

   * <span class="preview">**Rendre uniques les valeurs de ce champ pour tous les enregistrements** : activez ce paramètre si vous souhaitez que les valeurs de champ pour tous les enregistrements de ce type soient uniques. Par exemple, si ce champ stocke un identifiant de texte unique comme Code série, le code doit être unique pour chaque enregistrement. Si le champ est importé dans un espace d&#39;enregistrement secondaire d&#39;un type d&#39;enregistrement global, la restriction de champ s&#39;applique également dans l&#39;espace de travail secondaire. Toutefois, les valeurs sont limitées uniquement aux enregistrements appartenant au même espace de travail. Lorsque vous créez ou modifiez des enregistrements, toutes les valeurs en double sont mises en surbrillance avec un avertissement. L’avertissement s’applique à tous les enregistrements, quelle que soit la manière dont vous les créez ou les modifiez (manuellement, par le biais de leur importation, à l’aide du formulaire de demande ou du serveur MCP Workfront). </span>

   * **Accès au champ** : indiquez les autorisations que vous souhaitez que d’autres utilisateurs aient sur ce champ.
1. Cliquez sur **Créer**.

   Le nouveau champ à une seule ligne est ajouté sous la forme d’une colonne au type d’enregistrement et ses valeurs peuvent être associées aux enregistrements.


### Paragraphe {#paragraph}

Les champs de paragraphe capturent des informations alphanumériques supplémentaires sur un enregistrement, comme le champ Description.

>[!TIP]
>
>* Vous pouvez avoir un maximum de 20 champs de paragraphe pour un type d’enregistrement.
>
>* Le contenu d’un champ de paragraphe peut avoir jusqu’à 10 000 caractères.
>* Vous pouvez utiliser la mise en forme Texte enrichi pour améliorer le contenu des champs de paragraphe lorsqu’ils s’affichent dans la vue Tableau ou la page Détails d’un enregistrement. Pour plus d’informations, voir [Modifier des enregistrements](/help/quicksilver/planning/records/edit-records.md).
>


1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Paragraphe**.

   ![Type de champ de paragraphe](assets/paragraph-field-type.png)


1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :
   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans un tableau ou dans la page Détails de l&#39;enregistrement. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.
   * **Accès au champ** : indiquez les autorisations que vous souhaitez que d’autres utilisateurs aient sur ce champ.
1. Cliquez sur **Créer**.

   Le nouveau champ de paragraphe est ajouté sous la forme d’une colonne au type d’enregistrement et ses valeurs peuvent être associées aux enregistrements.


### Sélection multiple {#multi-select}

Vous pouvez utiliser un champ à sélection multiple pour capturer des informations supplémentaires dans n’importe quel format en sélectionnant plusieurs options dans un menu déroulant.

>[!NOTE]
>
>En plus de la fonctionnalité décrite dans cette section, vous pouvez ajouter de nouveaux choix lors de la modification en ligne de la valeur du champ à sélection multiple d’un enregistrement, dans la vue Tableau. Pour plus d’informations, consultez la section « Modifier les informations sur les champs à sélection unique ou multiple » de l’article [Modifier des enregistrements](/help/quicksilver/planning/records/edit-records.md).
>

1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Sélection multiple**.

   ![Type de champ à sélection multiple](assets/multi-select-field-type.png)


1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :
   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans un tableau ou dans la page Détails de l&#39;enregistrement. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.
   * **Choix** : options que les utilisateurs peuvent sélectionner lors de la mise à jour de ce champ. Vous pouvez utiliser des chiffres et des lettres pour le nom de chaque choix.
1. Cliquez sur **Ajouter un choix** pour ajouter d&#39;autres choix. Le nombre de choix que vous pouvez ajouter à un champ à sélection multiple est illimité.
1. (Facultatif) Effectuez un glisser-déposer manuel de chaque choix dans l’ordre souhaité, ou sélectionnez l’option
   **Trier les choix dans l’ordre alphabétique** si vous souhaitez que les choix soient automatiquement répertoriés dans l’ordre alphabétique. <!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. (Facultatif) Pour supprimer un choix, cliquez sur l’icône **x** à droite de celui-ci.
1. Cliquez sur l’échantillon de couleur à gauche d’un choix pour développer le sélecteur de couleurs et personnaliser la couleur de chaque option.

1. Cliquez sur **Nuanciers** pour sélectionner une couleur prédéfinie

   Ou

   Cliquez sur **Personnalisé** pour sélectionner une couleur personnalisée à l’aide d’un sélecteur de couleurs ou d’un code hexadécimal.
1. Cliquez en dehors de la zone de couleur pour la fermer.

1. Dans le champ **Choix par défaut**, sélectionnez par défaut les choix que vous souhaitez afficher dans ce champ. Vous pouvez choisir plusieurs options. Les utilisateurs peuvent supprimer les choix par défaut lorsqu’ils mettent à jour ce champ.

1. Cliquez sur **Créer**.

   Le nouveau champ à sélection multiple est ajouté sous la forme d’une colonne au type d’enregistrement et ses valeurs peuvent être associées aux enregistrements.

1. (Facultatif) Pointez sur le nom du champ dans la vue Tableau, cliquez sur le menu déroulant à droite du nom du champ, puis cliquez sur **Modifier le champ**.
1. Activez le paramètre **Afficher les valeurs** pour afficher les valeurs de chaque choix. Les valeurs sont les noms de chaque choix, tels qu’ils apparaissent dans la base de données Workfront.

   >[!NOTE]
   >
   >* Workfront attribue des valeurs uniques pour chaque choix.
   >
   >* Les valeurs correspondent au nom du choix au format minuscule. Plusieurs mots sont séparés par un trait de soulignement.
   >
   >* Les valeurs peuvent être répétées entre plusieurs champs, mais elles doivent être uniques pour un champ.
   >
   > ![Afficher le bouton bascule des valeurs](assets/show-values-toggle-and-choices-with-values.png)

1. (Facultatif) Utilisez les valeurs de choix dans vos appels API et autres intégrations.
1. Mettez à jour le champ **Accès au champ** pour indiquer les autorisations que vous souhaitez que d’autres utilisateurs aient sur ce champ.

### Sélection unique {#single-select}

Les champs à sélection unique capturent des informations supplémentaires dans n’importe quel format en sélectionnant une option dans un menu déroulant.

>[!NOTE]
>
>En plus de la fonctionnalité décrite dans cette section, vous pouvez ajouter de nouveaux choix lors de la modification en ligne de la valeur de champ à sélection unique d’un enregistrement, dans la vue Tableau. Pour plus d’informations, consultez la section « Modifier les informations sur les champs à sélection unique ou multiple » de l’article [Modifier des enregistrements](/help/quicksilver/planning/records/edit-records.md).
>

1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Sélection simple**.

   ![Type de champ à sélection unique](assets/single-select-field-type.png)

1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :
   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans un tableau ou dans la page Détails de l&#39;enregistrement. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.
   * **Choix** : options disponibles pour la sélection dans le menu déroulant après l’enregistrement du champ. Vous pouvez avoir des nombres et des lettres pour le nom de chaque choix.

1. Cliquez sur **Ajouter un choix** pour ajouter d&#39;autres choix. Le nombre de choix que vous pouvez ajouter à un champ à sélection unique n’est pas limité.
1. (Facultatif) Effectuez un glisser-déposer manuel de chaque choix dans l’ordre souhaité, ou sélectionnez l’option **Trier les choix de A-Z** si vous souhaitez que les choix soient automatiquement répertoriés dans l’ordre alphabétique. <!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. (Facultatif) Pour supprimer un choix, cliquez sur l’icône **x** à droite de celui-ci.
1. Cliquez sur l’échantillon de couleur à gauche d’un choix pour développer le sélecteur de couleurs et personnaliser la couleur de chaque option.
1. Cliquez sur **Nuanciers** pour sélectionner une couleur prédéfinie

   Ou

   Cliquez sur **Personnalisé** pour sélectionner une couleur personnalisée à l’aide d’un sélecteur de couleurs ou d’un code hexadécimal.

1. Dans le champ **Choix par défaut**, sélectionnez par défaut le choix que vous souhaitez afficher dans ce champ. Vous ne pouvez choisir qu&#39;un seul choix. Les utilisateurs peuvent supprimer le choix par défaut lorsqu’ils mettent à jour ce champ.

1. Cliquez en dehors de la zone de couleur pour la fermer.
1. Cliquez sur **Créer**.

   Le nouveau champ à sélection unique est ajouté sous la forme d’une colonne au type d’enregistrement et ses valeurs peuvent être associées aux enregistrements.

1. (Facultatif) Pointez sur le nom du champ dans la vue Tableau, cliquez sur le menu déroulant à droite du nom du champ, puis cliquez sur **Modifier le champ**.
1. Activez le paramètre **Afficher les valeurs** pour afficher les valeurs de chaque choix. Les valeurs sont les noms de chaque choix, tels qu’ils apparaissent dans la base de données Workfront.

   >[!NOTE]
   >
   >* Workfront attribue des valeurs uniques pour chaque choix.
   >
   >* Les valeurs correspondent au nom du choix au format minuscule. Plusieurs mots sont séparés par un trait de soulignement.
   >
   >* Les valeurs peuvent être répétées entre plusieurs champs, mais elles doivent être uniques pour un champ.
   >
   > ![Afficher le bouton bascule des valeurs](assets/show-values-toggle-and-choices-with-values.png)

1. (Facultatif) Utilisez les valeurs de choix dans vos appels API et autres intégrations.
1. Mettez à jour l’accès au champ **&#x200B;**&#x200B;pour indiquer les autorisations que vous souhaitez que d’autres utilisateurs aient sur ce champ.

### Date {#date}

Vous pouvez utiliser un champ de date pour capturer des informations supplémentaires au format date et heure.

1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Date**.

   ![Type de champ de date](assets/date-field-type.png)


1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :

   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans une table ou la page d&#39;enregistrement. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.
   * **Format de date** : type de format de date à afficher dans ce champ. <!--update this casing - submitted bug for it-->
   * Sélectionnez l’un des formats suivants :
     * **Court** : 6/9/26
     * **Medium** : 9 Juin 2026
     * **Long** 9 Juin 2026
     * **Inclure l’heure** : Select cette option si vous souhaitez inclure un horodatage. Cette option est désélectionnée par défaut. Vous ne pouvez pas inclure d’heure après l’enregistrement du champ.

   * Sélectionnez l’une des options suivantes :

     * **24h** : par exemple : 18:00
     * **12h** : par exemple : 18h00
     * **Afficher le même fuseau horaire à tous les utilisateurs**, puis sélectionner un **fuseau horaire** : Select ceci si vous souhaitez afficher le même horodatage pour toutes les personnes qui consultent le champ, quel que soit le fuseau horaire de leur utilisateur. Le fuseau horaire sélectionné est ajouté à l&#39;en-tête de colonne de ce champ.
   * **Accès au champ** : indiquez les autorisations que vous souhaitez que d’autres utilisateurs aient sur ce champ.

1. Cliquez sur **Créer**.

   Le nouveau champ de date est ajouté sous la forme d’une colonne au type d’enregistrement et ses valeurs peuvent être associées aux enregistrements.

### Nombre {#number}

Les types de champ Nombre capturent les informations au format numérique.

>[!TIP]
>
>Les champs numériques s’affichent sous la forme d’un type de champ de texte monoligne dans un créateur de formulaires de demande.
>
>Cependant, le format des champs est conservé et les valeurs de ces champs s’affichent sous forme de nombres une fois la demande soumise, dans le type d’enregistrement et dans la page des détails de la demande.
>Pour plus d&#39;informations, voir [Création et gestion d&#39;un formulaire de demande dans Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).


1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Nombre**.

   ![Type de champ numérique](assets/number-field-type.png)
1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :

   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans une table ou la page d&#39;enregistrement.
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.

   * <span class="preview">**Rendre uniques les valeurs de ce champ pour tous les enregistrements** : activez ce paramètre si vous souhaitez que les valeurs de champ pour tous les enregistrements de ce type soient uniques. Par exemple, si ce champ stocke un identifiant de numéro unique comme Numéro de série, le numéro doit être unique pour chaque enregistrement. Si le champ est importé dans un espace d&#39;enregistrement secondaire d&#39;un type d&#39;enregistrement global, la restriction de champ s&#39;applique également dans l&#39;espace de travail secondaire. Toutefois, les valeurs sont limitées uniquement aux enregistrements appartenant au même espace de travail. Lorsque vous créez ou modifiez des enregistrements, toutes les valeurs en double sont mises en surbrillance avec un avertissement. L’avertissement s’applique à tous les enregistrements, quelle que soit la manière dont vous les créez ou les modifiez (manuellement, par le biais de leur importation, à l’aide du formulaire de demande ou du serveur MCP Workfront). </span>

   * **Précision** : nombre de décimales que vous souhaitez enregistrer pour le champ. Vous pouvez afficher jusqu’à 6 décimales.
   * **Autoriser les nombres négatifs** : sélectionnez cette option si vous souhaitez autoriser les nombres négatifs dans ce champ. Cette option n’est pas sélectionnée par défaut.
   * **Accès au champ** : indiquez les autorisations que vous souhaitez que d’autres utilisateurs aient sur ce champ.

   >[!NOTE]
   >
   >    Si vous sélectionnez Autoriser les nombres négatifs et que les valeurs négatives sont stockées sur les enregistrements auxquels le champ est associé, vous ne pouvez plus désélectionner ce paramètre à l’avenir.

1. Cliquez sur **Créer**.

   Le nouveau champ numérique est ajouté sous la forme d’une colonne au type d’enregistrement et ses valeurs peuvent être associées aux enregistrements.

### Pourcentage {#percentage}

Les types de champ en pourcentage capturent les informations au format numérique, suivis d’un signe de pourcentage.

>[!TIP]
>
>Les champs de pourcentage s’affichent sous la forme d’un type de champ de texte monoligne dans un créateur de formulaires de demande.
>
>Cependant, le format des champs est conservé et les valeurs de ces champs s’affichent sous forme de pourcentages une fois la demande soumise, sur le type d’enregistrement et dans la page des détails de la demande.
>Pour plus d&#39;informations, voir [Création et gestion d&#39;un formulaire de demande dans Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).


1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Pourcentage**.

   ![Type de champ de pourcentage](assets/percentage-field-type.png)

1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :
   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans une table ou la page d&#39;enregistrement.
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.
   * **Précision** : nombre de décimales que vous souhaitez enregistrer pour le champ. Vous pouvez afficher jusqu’à 6 décimales.
   * **Autoriser les nombres négatifs** : sélectionnez cette option si vous souhaitez autoriser les valeurs en pourcentage négatif dans ce champ. Cette option n’est pas sélectionnée par défaut.

     >[!NOTE]
     >
     >Si vous sélectionnez Autoriser les nombres négatifs et que les valeurs négatives sont stockées sur les enregistrements auxquels le champ est associé, vous ne pouvez plus désélectionner ce paramètre à l’avenir.

   * **Afficher comme** : dans le menu déroulant, choisissez comment vous souhaitez que les valeurs de pourcentage s&#39;affichent en mode Tableau. Sélectionnez l’une des options suivantes :
     * **Nombre** : la valeur de pourcentage s&#39;affiche sous la forme d&#39;un nombre suivi du signe de pourcentage.
     * **Barre** : la valeur de pourcentage s’affiche sous forme de barre en regard du nombre de pourcentage. La couleur de remplissage de la barre indique la valeur de pourcentage. Il s’agit de la sélection par défaut.
     * **Cercle** : la valeur de pourcentage s&#39;affiche comme le contour d&#39;un cercle à côté du nombre en pourcentage. La couleur de remplissage du contour du cercle indique la valeur de pourcentage.
   * **Accès au champ** : indiquez les autorisations que vous souhaitez que d’autres utilisateurs aient sur ce champ.

   >[!NOTE]
   >
   >* La sélection que vous effectuez dans le champ Afficher sous s’applique uniquement à la valeur de pourcentage visible dans la vue Tableau. La valeur en pourcentage du champ s’affiche sous la forme d’un nombre suivi du signe de pourcentage partout ailleurs dans Workfront Planning. Cela s&#39;applique également au champ de type pourcentage lorsqu&#39;il s&#39;affiche en tant que champ de recherche dans les vues de table d&#39;autres enregistrements.
   >* Vous pouvez modifier la sélection Afficher comme lors de la modification ultérieure du champ.

1. Cliquez sur **Créer**.

   Le nouveau champ de pourcentage est ajouté sous la forme d’une colonne au type d’enregistrement et ses valeurs peuvent être associées aux enregistrements.

### Devise {#currency}

Les types de champ de devise capturent les informations dans un format numérique précédé d’un symbole monétaire.

>[!TIP]
>
>Les champs de devise s’affichent sous la forme d’un type de champ de texte monoligne dans un créateur de formulaires de demande.
>
>Cependant, le format des champs est conservé et les valeurs de ces champs s’affichent en tant que devise une fois la demande soumise, sur le type d’enregistrement et dans la page des détails de la demande.
>Pour plus d&#39;informations, voir [Création et gestion d&#39;un formulaire de demande dans Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Devise**.

   ![Type de champ Devise](assets/currency-field-type.png)

1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :
   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans une table ou la page d&#39;enregistrement. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.
   * **Devise** : type de devise à afficher dans ce champ. Il s&#39;agit d&#39;une liste de devises selon l&#39;Organisation internationale de normalisation (ISO).
   * **Précision** : nombre de décimales que vous souhaitez enregistrer pour le champ. Vous pouvez afficher jusqu’à 6 décimales.

   <div class="preview">

   * **Type d’accès aux données financières** : Select offre l’option pour le type d’accès aux données financières que les utilisateurs doivent avoir dans leur niveau d’accès avant de pouvoir afficher ou modifier ce champ. Select parmi les options suivantes :

     * **Aucune autorisation requise** : ils n’auront pas besoin d’accéder aux données financières pour accéder à ce champ.
     * **Général** : s’il dispose de **Afficher les finances générales**, il peut afficher le champ ; s’il dispose de **Modifier les finances générales**, il peut modifier les valeurs du champ.
     * **Facturation** : s’il dispose de **Afficher les taux de facturation**, il peut afficher le champ ; s’il dispose de **Modifier les taux de facturation**, il peut modifier les valeurs du champ.
     * **Coût** : s’il dispose de **Afficher les taux de coût**, il peut afficher le champ ; s’il dispose de **Modifier les taux de coût**, il peut modifier les valeurs du champ.

   </div>

   >[!NOTE]
   >
   ><span class="preview">Seuls les champs de type Devise nécessitent des autorisations pour les données financières. Pour plus d&#39;informations, voir [Accorder l&#39;accès aux données financières](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-financial.md).</span>


   * **Autoriser les nombres négatifs** : sélectionnez cette option si vous souhaitez autoriser les valeurs de devise négatives dans ce champ. Cette option n’est pas sélectionnée par défaut.
   * **Accès au champ** : indiquez les autorisations que vous souhaitez que d’autres utilisateurs aient sur ce champ.

   >[!NOTE]
   >
   >    Si vous sélectionnez Autoriser les nombres négatifs et que les valeurs négatives sont stockées sur les enregistrements auxquels le champ est associé, vous ne pouvez plus désélectionner ce paramètre à l’avenir.

1. Cliquez sur **Créer**.

   Le nouveau champ de devise est ajouté sous la forme d’une colonne au type d’enregistrement et ses valeurs peuvent être associées aux enregistrements.

### Case à cocher

Vous pouvez utiliser le type de champ Case à cocher pour ajouter une seule option de case à cocher à un enregistrement. Vous pouvez utiliser ce champ pour indiquer un attribut ou un statut spécifique pour cet enregistrement particulier. Vous pouvez l’utiliser, par exemple, comme indicateur pour suivre l’achèvement, l’approbation ou tout autre attribut binaire de chaque enregistrement.

1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Case à cocher**.

   ![Type de champ de case à cocher](assets/checkbox-field-type.png)

1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :
   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans une table ou la page d&#39;enregistrement. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.
   * **Accès au champ** : indiquez les autorisations que vous souhaitez que d’autres utilisateurs aient sur ce champ.
1. Cliquez sur **Créer**.

   Le nouveau champ de case à cocher est ajouté sous la forme d’une colonne au type d’enregistrement et ses valeurs peuvent être associées aux enregistrements.

### Formule

Les champs de type formule génèrent une nouvelle valeur en utilisant des valeurs existantes provenant d’autres champs d’un type d’enregistrement et une fonction qui indique comment les valeurs existantes doivent être calculées.

Pour plus d’informations, voir [Vue d’ensemble des champs de formule](/help/quicksilver/planning/fields/formula-fields.md).

1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Formule**.

   ![Nouveau champ de formule avec liste d&#39;expressions](assets/new-formula-field-with-list-of-expressions.png)

1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :

   * **Nom** : saisissez le nom du nouveau champ.
   * **Description** : ajoutez des informations sur le nouveau champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.
   * **Formule** : commencez à saisir au moins un caractère pour accéder à une expression, puis sélectionnez-la lorsqu’elle s’affiche dans la liste.
   * **Accès au champ** : indiquez les autorisations que vous souhaitez que d’autres utilisateurs aient sur ce champ.

1. Cliquez sur l’expression sélectionnée pour afficher la définition et afficher sa mise en forme.

   ![Description de l&#39;expression de formule](assets/description-of-formula-expression.png)

   Pour plus d&#39;informations sur les expressions prises en charge, consultez [Présentation des champs de formule](/help/quicksilver/planning/fields/formula-fields.md).


   >[!TIP]
   >
   >Vous recevrez un message d&#39;avertissement lors de la modification ou de la création d&#39;un champ de formule qui peut entraîner une référence circulaire à lui-même ou à des champs partagés. Vous ne pouvez pas enregistrer un champ de formule qui fait référence à lui-même ou à des éléments référencés dans son calcul.


1. Ajoutez les noms de champ tels qu&#39;ils s&#39;affichent dans Workfront Planning pour les référencer dans une formule.

   >[!NOTE]
   >
   >* Vous ne pouvez pas ajouter de champs de type Sélection multiple dans une formule.
   >
   >
   >* Vous devez épeler le nom des champs que vous incluez dans les formules comme vous les voyez dans Workfront Planning. La syntaxe du mode texte et les caractères génériques de Workfront ne sont pas pris en charge dans les formules Workfront Planning.
   >
   >* Vous pouvez référencer un champ contenant jusqu’à 4 champs (et objets) différents du type d’enregistrement actuel. Par exemple, si vous créez un champ de formule pour un type d’enregistrement Activité (1) et que l’Activité est connectée au type d’enregistrement Campagne (2) qui est connecté à un projet Workfront (3), vous pouvez référencer le champ Budget du projet (4) dans la formule que vous créez pour le type d’enregistrement Activité.
   >
   >![Exemple de formule de budget de projet quatre champs supprimés &#x200B;](assets/formula-example-project-budget-four-fields-removed.png)
   >

1. (Facultatif) Cliquez sur **Agrandir** pour ouvrir la zone Formule dans une zone plus grande.

   La zone Formule s&#39;ouvre dans une fenêtre plus grande.
1. (Facultatif et conditionnel) Si vous avez ouvert la zone de formule dans une zone plus grande, cliquez sur **Réduire** pour revenir à la zone de champ de formule d&#39;origine.

1. Dans le champ **Format**, sélectionnez l&#39;une des options suivantes pour identifier le format du résultat affiché dans le champ de type formule :

   * **Texte** : le résultat du champ de formule s’affiche en texte brut.
   * **Nombre** : le résultat du champ de formule s’affiche sous la forme d’un nombre.
   * **Pourcentage** : le résultat du champ de formule s&#39;affiche sous la forme d&#39;un nombre suivi d&#39;un symbole de pourcentage.
   * **Devise** : le résultat du champ de formule s’affiche sous la forme d’un nombre précédé ou suivi d’un symbole de devise.
   * **Balises** : le résultat du champ de formule s’affiche sous la forme d’une balise avec le nom de l’objet.

     >[!TIP]
     >
     >Nous vous recommandons d’utiliser des balises pour les champs qui affichent des tableaux. Dans ce cas, chaque membre du tableau s’affiche sous la forme d’une balise distincte.

     ![liste des formats de champ de formule avec la balise sélectionnée en surbrillance](assets/formula-field-formats-list-with-tag-selected-highlighted.png)

   * **Date** : le résultat du champ de formule s’affiche sous forme de date.

     Un aperçu du résultat s&#39;affiche sous le champ **Format**.

     >[!WARNING]
     >
     >Si le résultat de la formule ne correspond pas au format sélectionné, le champ affiche un message d’erreur à l’endroit où il s’affiche.

1. &#x200B;
   * Mettez à jour le champ **Accès au champ** pour indiquer les autorisations que vous souhaitez que d’autres utilisateurs aient sur ce champ.

1. Cliquez sur **Créer**.

   Le nouveau champ de formule est ajouté sous la forme d’une colonne au type d’enregistrement et ses valeurs peuvent être associées aux enregistrements.

### Personnes

Vous pouvez utiliser le type de champ Personnes pour ajouter un utilisateur à un enregistrement. Il s’agit d’un champ de saisie semi-automatique. Vous ne pouvez ajouter que des utilisateurs<!--, roles, or teams--> qui existent déjà dans votre instance Workfront.

>[!TIP]
>
>* Lorsque vous ajoutez le nom d’un utilisateur dans un champ Personnes , sa fonction principale et son adresse e-mail s’affichent également dans le champ. Le paramètre Afficher les informations de contact doit être activé pour que l’objet Utilisateurs de votre niveau d’accès puisse voir l’e-mail de l’utilisateur.
>
>* Seuls les utilisateurs qui ont été ajoutés au Adobe Admin Console s’affichent dans les champs Personnes . Les utilisateurs de Workfront ne s’affichent pas lorsqu’ils tentent de les ajouter dans un champ Personnes .
>
>* Les champs de personne s’affichent comme un type de champ de référence (ou de connexion) dans un créateur de formulaires de demande.
>
>Pour plus d&#39;informations, voir [Création et gestion d&#39;un formulaire de demande dans Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Personnes**.

   ![Type de champ Personnes](assets/people-field-type.png)

1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :
   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans une table ou la page d&#39;enregistrement.
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.
   * **Autoriser plusieurs valeurs** : sélectionnez cette option si vous souhaitez permettre aux personnes d’ajouter plusieurs utilisateurs et utilisatrices dans ce champ. Cette option n’est pas sélectionnée par défaut.

   >[!NOTE]
   >
   >    Si vous sélectionnez Autoriser plusieurs valeurs et que plusieurs personnes sont stockées dans les enregistrements auxquels le champ est associé, vous ne pouvez plus désélectionner le paramètre à l’avenir lors de la modification de ce champ.

1. Dans le champ **Utilisateur par défaut** ou **Utilisateurs par défaut**, sélectionnez par défaut les utilisateurs que vous souhaitez afficher dans ce champ.

   Vous pouvez choisir plusieurs utilisateurs si vous avez également sélectionné le paramètre **Autoriser les valeurs multiples**.

   Les utilisateurs peuvent supprimer les utilisateurs par défaut lorsqu’ils mettent à jour ce champ.

   >[!TIP]
   >
   >La désactivation des utilisateurs sélectionnés comme utilisateurs par défaut dans ce paramètre conserve les noms des utilisateurs par défaut. Cela ne supprime pas l’utilisateur désactivé de la valeur du champ et rien n’indique que l’utilisateur a été désactivé.

1. Mettez à jour le champ **Accès au champ** pour indiquer les autorisations que vous souhaitez que d’autres utilisateurs aient sur ce champ.

1. Cliquez sur **Créer**.

   Le nouveau champ de type Personnes est ajouté sous la forme d’une colonne au type d’enregistrement et ses valeurs peuvent être associées aux enregistrements.

### Créé par

Vous pouvez utiliser le type de champ Créé par pour ajouter à un enregistrement la personne qui a créé l’enregistrement. Il s’agit d’un champ en lecture seule qui s’affiche automatiquement avec le nom de la personne connectée lors de la création de l’enregistrement.

1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Créé par**.

   ![Créé par type de champ](assets/created-by-field-type.png)

1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :

   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans une table ou la page d&#39;enregistrement. <!--this might change and they might prepopulate it with "Created by"-->
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.

1. Cliquez sur **Créer**.

   Le nouveau champ de type Créé par est ajouté en tant que colonne au type d’enregistrement et ses valeurs sont préremplies avec le nom de la personne qui a créé chaque enregistrement.


### Date de création

Vous pouvez utiliser le type de champ Date de création pour ajouter la date à laquelle l&#39;enregistrement a été créé à un enregistrement. Il s’agit d’un champ en lecture seule qui est automatiquement renseigné avec la date (et éventuellement avec l’heure) de création de l’enregistrement.

1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Date de création**.

   ![Type de champ de date créé](assets/created-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :

   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans une table ou la page d&#39;enregistrement. <!--this might change and they might prepopulate it with "Created date"-->
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.
   * **Format de date** : sélectionnez l’un des formats suivants :

     * **Paramètres régionaux** : correspond aux paramètres régionaux de votre navigateur.
     * **Standard** : 05/16/2023
     * **Long** : 16 mai 2023
     * **Européen** : 16/05/2023
     * **ISO** : 2023-05-16
   * **Inclure l’heure** : sélectionnez cette option si vous souhaitez inclure un horodatage. Cette option est désélectionnée par défaut. Vous ne pouvez pas inclure d’heure après l’enregistrement du champ.

     Sélectionnez l’une des options suivantes :

     * **24h** : par exemple : 18:00
     * **12h** : par exemple : 18h00

1. Cliquez sur **Créer**.

   Le nouveau champ de type Date de création est ajouté en tant que colonne au type d’enregistrement et ses valeurs sont préremplies avec la date (ou la date et l’heure) de création de l’enregistrement.

### Dernière modification par

Vous pouvez utiliser le champ Dernière modification par type pour ajouter à un enregistrement la personne qui a modifié l’enregistrement pour la dernière fois. Il s’agit d’un champ en lecture seule qui se remplit automatiquement avec le nom de la personne connectée lors de la dernière mise à jour de l’enregistrement.

1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **Dernière modification par**.

   ![Dernière modification par type de champ](assets/last-modified-by-field-type.png)

1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :

   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans une table ou la page d&#39;enregistrement. <!--this might change and they might prepopulate it with "Created by"-->
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.

1. Cliquez sur **Créer**.

   Le nouveau champ de type Dernière modification par est ajouté en colonne au type d’enregistrement et ses valeurs sont préremplies avec le nom de la personne qui a modifié chaque enregistrement pour la dernière fois.

### Date de dernière modification

Vous pouvez utiliser le type de champ Date de dernière modification pour ajouter à un enregistrement la date de dernière modification d’un enregistrement. Il s’agit d’un champ en lecture seule qui s’affiche automatiquement avec la date (et éventuellement avec l’heure) de la dernière modification de l’enregistrement.

1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) de cet article, puis sélectionnez le type de champ **Date de création**.

   ![Type de champ de date de dernière modification](assets/last-modified-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :

   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans une table ou la page d&#39;enregistrement. <!--this might change and they might prepopulate it with "Created date"-->
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.
   * **Format de date** : sélectionnez l’un des formats suivants :

     * **Paramètres régionaux** : correspond aux paramètres régionaux de votre navigateur.
     * **Standard** : 05/16/2023
     * **Long** : 16 mai 2023
     * **Européen** : 16/05/2023
     * **ISO** : 2023-05-16
   * **Inclure l’heure** : sélectionnez cette option si vous souhaitez inclure un horodatage. Cette option est désélectionnée par défaut. Vous ne pouvez pas inclure d’heure après l’enregistrement du champ.

     Sélectionnez l’une des options suivantes :

     * **24h** : par exemple : 18:00
     * **12h** : par exemple : 18h00

1. Cliquez sur **Créer**.

   Le nouveau champ de type Date de la dernière modification est ajouté en tant que colonne au type d’enregistrement et ses valeurs sont préremplies avec la date (ou la date et l’heure) de la dernière modification de l’enregistrement.
<!--

### Approved date

You can use the Approved date field type to add the date when a request was approved and it resulted in the creation of the record. This is a read-only field, and it automatically populates with the date (and optionally with the time) when the request was approved by the last approver. In this case, the approval date should coincide with the date the record was created. 

>[!TIP]
>
>The Approved date field populates with information only for records that were created by submitting a request form associated with approvers. 
>
>If the form is associated with more than one approver, only the date of the last approval decision is recorded in the Approved date field.

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.
 
   ![Approved date field type](assets/approved-date-field-type.png)

   1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Date Format**: Select from the following formats:

        * **Locale**: Matches the locale of your browser.
        * **Standard**: 05/16/2023
        * **Long**: May 16, 2023
        * **European**: 16/05/2023
        * **ISO**: 2023-05-16
     
     * **Include time**: Select this option if you want to include a time stamp. This is unselected by default. You cannot include a time after you save the field.  
    
        Select from the following options:
        
        * **24hr**: For example: 18:00
        * **12hr**: For example: 6:00 PM 
    
1. Click **Create**.

    The new Approved date-type field is added as a column to the record type and its values are prefilled with the date (or date and time) when the record request was approved, if the record was created by submitting a request associated with approvers. 

### Approved by

You can use the Approved by field type to add the user who last approved the request to create a record. This is a read-only field, and it automatically populates with the name of the user who approved the request to create the record.

>[!TIP]
>
>The Approved by field populates with information only for records that were created by submitting a request form associated with approvers.
>
>If the form is associated with more than one approver, the name of all approvers are recorded in the Approved date field, separated by commas.
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Approved by** field type.
 
   ![Approved by field type](assets/approved-by-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
    
1. Click **Create**.

    The new Approved by-type field is added as a column to the record type and its values are prefilled with the name of the user who last modified each record.  

-->

## ID de l’enregistrement

Vous pouvez utiliser le type de champ ID d’enregistrement pour afficher un identifiant généré par le système et en lecture seule pour chaque enregistrement.

Une fois créé, le champ ID d’enregistrement est automatiquement renseigné avec une valeur alphanumérique. Vous pouvez l’utiliser dans les champs de formule et dans les intégrations d’API pour identifier de manière unique chaque enregistrement.

Vous ne pouvez pas modifier manuellement la valeur d’un champ ID d’enregistrement .

1. Commencez à créer un champ comme décrit dans la section [Créer des champs à partir de zéro](#create-fields-from-scratch) dans cet article, puis sélectionnez le type de champ **ID d’enregistrement**.

   ![Type de champ d’ID d’enregistrement](assets/record-id-field-type.png)

1. Ajoutez les informations suivantes dans l’onglet **Nouveau champ** :

   * **Nom** : nom du champ, tel qu&#39;il apparaîtra dans une table ou la page d&#39;enregistrement.
   * **Description** : informations complémentaires sur le champ. La description d&#39;un champ s&#39;affiche lorsque vous pointez sur la colonne du champ dans un tableau ou lorsque vous cliquez sur l&#39;icône d&#39;informations située à côté du nom du champ dans la page de détails de l&#39;enregistrement.

1. Cliquez sur **Créer**.

   Le nouveau champ de type ID d’enregistrement est ajouté sous la forme d’une colonne au type d’enregistrement et ses valeurs sont préremplies avec une valeur alphanumérique.

<!--
<div class="preview">

## Document

You can use the Document field type to store and attach documents to records. 

(************add something about the limits - how many documents, what kind/ format are allowed*************)
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Document** field type.
 
(************add screen shot************ )

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Field access**: Indicate the permissions you want other users to have to this field.
    
1. Click **Create**.

    The new Record ID-type field is added as a column to the record type and its values are prefilled with an alpha-numeric value. 

</div>
-->
<!--

## Object field type

You can use the Object field type when you need to store several fields that might include several pieces of information. For example, you can store the source, code, error message, or details of an object in one field. In this case, instead of having several separate single-line text fields for that, you can use an Object field to store all information in one place. 

For example, when using an Object-type field, you can store the following type of information: 

```
"{
""source"": ""string"",
""code"": ""string"",
""subCode"": ""string"",
""message"": ""string"",
""details"": ""string""
}"

```

You can also store an array of values in one field and you would rather rely on user input for each element of the array, instead of using a multi-select field type for the same purpose. For example, you can store information in the following format: 

`["EMEA", "APAC"] `

Consider the following when using Object-type fields:

* In addition to strings and arrays, you can store other value formats like HTML.
* There is no format validation for this field. 
* Object-type fields have a limit of 10,000 characters.

Create an Object field: 

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.

    ![Object field type](assets/object-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. (***********this might change and they might prepopulate it with "Created date"********)
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.

1. Click **Create**.

    The new Object-type field is added as a column to the record type.

-->




