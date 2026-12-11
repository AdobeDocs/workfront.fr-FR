---
title: Présentation des champs Planification de Workfront
description: Vous pouvez ajouter de nouveaux champs dans la planification Adobe Workfront qui reflètent le cycle de vie de votre entreprise. Les champs sont des attributs des types d’enregistrement.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: a1ad5ada-5010-4dec-934e-a49a3e28aa5f
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/jiru3zJiLp4ucCSjSRkDC-9OFRYvFVtqKz6-uPFNHOc'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '542'
ht-degree: 59%
---
# Présentation des champs Workfront Planning

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->


{{planning-important-intro}}

Vous pouvez ajouter de nouveaux champs dans la planification Adobe Workfront qui reflètent le cycle de vie de votre entreprise. Les champs sont des attributs des types d’enregistrement.


## Remarques relatives aux champs de la planification Adobe Workfront

* Vous ne pouvez créer des champs qu’à partir de la vue de tableau d’une page de type enregistrement. Les champs s’affichent sous forme de colonnes dans la vue de tableau. Tous les champs associés à un type d’enregistrement s’affichent également dans la page d’enregistrement.

  Pour plus d’informations sur la gestion des colonnes de tableau (ou des champs d’enregistrement), voir [Gérer la vue de tableau](/help/quicksilver/planning/views/manage-the-table-view.md).

  Pour plus d’informations sur la gestion des champs, reportez-vous également aux articles suivants :

  * [Modifier des paramètres des champs](/help/quicksilver/planning/fields/edit-fields.md)
  * [Supprimer des champs](/help/quicksilver/planning/fields/delete-fields.md)

* Les noms de champ sont uniques pour un type d’enregistrement.

<!--
<div class="preview">

* Field names have the following restrictions: 

    * They cannot contain brackets, parentheses, colons, braces.
    * They cannot contain formula expressions. For information, see [Formula fields](/help/quicksilver/planning/fields/formula-fields.md).

</div>
-->

* Les champs associés à un type d’enregistrement peuvent être associés à tous les enregistrements de ce type. <!--will this change and will the fields be available for other record types, too?! Also, the next bullet might need to change too if this one changes -->

* Les champs associés à un type d’enregistrement ne peuvent pas être ajoutés à un autre type d’enregistrement. <!-- this will change when they open the Field library tab when creating a field-->

* Les champs ajoutés à un type d’enregistrement global sont automatiquement ajoutés à un espace de travail secondaire où ce type d’enregistrement a été précédemment importé.

<div class="preview">

* Les champs ajoutés à l’espace de travail secondaire d’un type d’enregistrement n’existent que dans l’espace de travail secondaire. Ils ne sont pas ajoutés à l’espace de travail principal du type d’enregistrement global.

</div>

* Vous pouvez créer des champs manuellement ou automatiquement des manières suivantes :

  * Manuellement :

    * Lorsque vous ajoutez des colonnes dans la vue Tableau d’une page de type d’enregistrement. Les colonnes du tableau sont les champs associés au type d’enregistrement. Il s’agit des mêmes champs que ceux affichés sur la page d’un enregistrement.

      Vous ne pouvez pas créer de champs à partir de la page de l’enregistrement.

    * Lorsque vous connectez des types d’enregistrements. Vous pouvez créer des champs d’enregistrement liés lorsque vous ajoutez une nouvelle connexion entre deux types d’enregistrement ou un type d’enregistrement et des types d’objet à partir d’autres applications.

      Pour plus d’informations sur la connexion des types d’enregistrement, voir [Connecter des types d’enregistrement](/help/quicksilver/planning/architecture/connect-record-types.md).

    * Lorsque vous importez des champs existants depuis Workfront.

      Pour plus d’informations, voir [Importer des champs depuis Adobe Workfront](/help/quicksilver/planning/fields/import-fields-from-workfront.md).


  * Automatiquement :

    * Lorsque vous créez un type d’enregistrement :

      * Nom
      * Description
      * Date de début
      * Date de fin
      * Statut. Les valeurs par défaut des statuts des enregistrements sont les suivantes :
        * Développement
        * Prévu
        * Actif
        * Terminé
        * Suspendu

      Vous pouvez ajouter d’autres valeurs ou renommer les valeurs existantes.

    * Lorsque vous créez un espace de travail à partir d’un modèle.

      Pour plus d’informations, voir [Créer des espaces de travail](/help/quicksilver/planning/architecture/create-workspaces.md).

    * Lorsque vous importez des types d’enregistrements à l’aide d’un fichier Excel ou CSV.

      Pour plus d’informations, voir la section [Créer des types d’enregistrements](/help/quicksilver/planning/architecture/create-record-types.md).

* Les champs de la planification Workfront ne sont pas accessibles à partir de Workfront.

* Les champs des objets Workfront sont accessibles à partir de Workfront Planning uniquement lorsque vous connectez des types d&#39;enregistrements à des types d&#39;objets Workfront et ajoutez des champs liés ou de recherche à partir d&#39;objets Workfront. Pour plus d’informations, voir [Connecter des types d’enregistrement](/help/quicksilver/planning/architecture/connect-record-types.md).

* Vous pouvez afficher et mettre à jour les paramètres des champs que vous ou tout autre utilisateur avez créés, si vous disposez des autorisations de niveau Gérer sur l’espace de travail et du type d’enregistrement auxquels le champ appartient.

* Vous pouvez avoir jusqu’à 500 champs pour un type d’enregistrement.

* Les noms de champ peuvent contenir jusqu’à 250 caractères.

* Lors de la suppression d’un type d’enregistrement ou d’un espace de travail, tous les champs qui y sont associés, ainsi que les valeurs des champs, sont également supprimés et ne peuvent pas être récupérés. <!-- this might change with a possible recycle bin solution?!-->
* Lorsque vous supprimez des champs qui font partie d&#39;une expression de formule, le champ de formule change.
* Lorsque vous modifiez une expression de formule et que ce champ de formule est référencé dans d&#39;autres champs de formule, les formules supplémentaires sont également affectées.
