---
title: Gérer les vues d’enregistrement
description: Vous pouvez afficher les enregistrements dans une vue Tableau, Chronologie ou Calendrier lors de l'utilisation d'Adobe Workfront Planning. Cet article décrit comment créer une vue et modifier une vue existante.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 77342724-0182-4134-903b-4428d54cdceb
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Uq0-7VfCb4nKr2xCXKmtJgwh0q-0iwTfu8mP2DgVBSU'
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
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '1653'
ht-degree: 27%
---
# Gérer les vues d’enregistrement

<span class="preview">Les informations mises en surbrillance sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Après avoir sélectionné un type d&#39;enregistrement dans la zone Adobe Workfront Planning, vous pouvez afficher tous les enregistrements de ce type de différentes manières.

Vous pouvez afficher les enregistrements dans des vues de plusieurs formats qui vous donnent la possibilité d’explorer et de comprendre les informations de la manière qui vous convient le mieux. Que vous souhaitiez un aperçu structuré, une histoire chronologique, une mise en page basée sur la date ou une simple liste défilable, chaque vue offre un point de vue unique.

Les enregistrements peuvent être affichés dans les vues suivantes :

* Tableau

  Pour plus d’informations, voir [Gérer la vue de tableau](/help/quicksilver/planning/views/manage-the-table-view.md).

* Journal

  Pour plus d’informations, voir [Gérer la vue chronologique](/help/quicksilver/planning/views/manage-the-timeline-view.md).

* Calendrier

  Pour plus d’informations, voir [Gérer la vue de calendrier](/help/quicksilver/planning/views/manage-the-calendar-view.md).

* Liste

  Vous pouvez afficher les enregistrements dans une page Enregistrement connecté dans une vue Liste.

  >[!IMPORTANT]
  >
  >Vous ne pouvez pas appliquer une vue Liste à une liste d&#39;enregistrements sur une page de type d&#39;enregistrement. Vous pouvez uniquement appliquer une vue Liste dans une page Enregistrement connecté d’un enregistrement à une liste de projets connectés. <!--this will change-->

  Pour plus d’informations, consultez les articles suivants :

  * [Ajouter une page Enregistrements connectés à un enregistrement](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md)
  * [Gestion de la vue Liste](/help/quicksilver/planning/views/manage-the-list-view.md)

Cet article présente les informations suivantes sur les vues d’enregistrement :

* [Créer et modifier une vue](#create-or-edit-record-views)
* [Activer les indicateurs de présence en temps réel dans une vue](#enable-the-real-time-presence-indicator-in-a-view)
  <!--* [Add a view as a favorite](#add-a-view-as-a-favorite) - not possible yet-->

Pour plus d’informations sur la gestion des vues d’enregistrement Workfront Planning, consultez également les articles suivants :

* [Supprimer les vues d’enregistrement](/help/quicksilver/planning/views/delete-record-views.md)
* [Dupliquer les vues d’enregistrement](/help/quicksilver/planning/views/duplicate-record-views.md)
* [Partager des affichages](/help/quicksilver/planning/access/share-views.md)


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
   </td> </tr>

<tr> 
   <td role="rowheader"><p>Licence Adobe Workfront</p></td> 
   <td><p>Workflow léger ou supérieur</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licence Adobe Planning</p></td> 
   <td><p> Planning Standard pour créer et supprimer des vues</p>
   <p>Planning Contributor ou version ultérieure pour mettre à jour les éléments d'affichage</p>
   <p><b>NOTE</b><p>
   <p>Tous les clients ne disposent pas de licences Planning Contributor</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Configuration du niveau d’accès</p></td> 
   <td> <p>Vous devez ajouter un workflow et un type de licence Planning au niveau d'accès lorsque vous disposez à la fois d'un workflow et d'un package Planning</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Autorisations d’objet</p></td> 
   <td>   <p>Gérer les autorisations pour une vue</p>  
   <p>Autorisations d’affichage d’une vue pour modifier temporairement les paramètres d’affichage ou la dupliquer</p> </td> 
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
   <td><p> Standard to create and delete views</p>
   <p>Contributor or higher to update view elements</p>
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
   <td>   <p>Manage permissions to a view</p>  
   <p>View permissions to a view to temporarily change the view settings or to duplicate it</p> </td> 
  </tr> 
<tr>
   <td role="rowheader"><p>Layout template</p></td>
   <td> Users with a Light or Contributor license must be assigned a layout template that includes Planning.
   <p>Standard users and System Administrators have the Planning areas enabled by default.</p></div></li></ul>
</td>
  </tr>
</tbody> 
</table>
-->

## Remarques concernant l’utilisation des vues d’enregistrement

* Les vues de la planification Workfront sont spécifiques au type d’enregistrement. Vous ne pouvez pas appliquer la même vue à deux types d’enregistrements différents.
* Les vues que vous créez sont visibles uniquement par vous et les personnes avec lesquelles vous les partagez.
* Lorsque vous modifiez ou supprimez une vue, elle est modifiée et supprimée pour toutes les personnes disposant d’autorisations sur la vue.
* Chaque utilisateur peut créer un maximum de 100 vues. Vous pouvez afficher plus de 100 vues pour un type d’enregistrement, mais un utilisateur ne peut créer que 100 vues.
* Bien que certains éléments de vue puissent être appliqués à plusieurs vues pour le même enregistrement, ils sont propres à chaque vue d’enregistrement :

  * Filtre
  * Tri (pour la vue Tableau)
  * Couleurs des lignes (pour la vue Tableau)
  * Champs (pour la vue Tableau)
  * Répartition (pour la vue Chronologie)
  * Regroupement (pour les vues Tableau et Chronologie)
  * Apparence des barres (pour les vues Chronologie et Calendrier)
  * Hauteur de ligne (pour le tableau et la vue Calendrier mensuelle)

  Par exemple, lors de la création d’un filtre dans une vue Tableau, les résultats du filtre sont visibles uniquement dans la vue sélectionnée (vue Tableau) et pas dans toutes les vues associées au type d’enregistrement.

  >[!TIP]
  >
  >Certains éléments de vue ne sont pas disponibles pour toutes les vues.

<div class="preview">

* Par défaut, les vues d’enregistrement sont organisées dans les sections suivantes :

  * **Mes vues** : vues que vous avez créées.
  * **Vues partagées** : vues partagées avec vous par d&#39;autres utilisateurs.
  * **Vues du système** : vues créées par le système. Les vues système ne sont disponibles que pour les vues Liste.

  Vous ne pouvez pas renommer ni modifier les sections d&#39;affichage par défaut.

* Vous pouvez créer des sections personnalisées pour vos vues et déplacer vos vues ou les vues partagées avec vous vers les sections personnalisées. Vous ne pouvez pas déplacer les vues système vers une vue personnalisée.

</div>


## Similarités et différences entre les vues d’enregistrement

Le tableau suivant présente les similitudes et les différences entre les vues de tableau, chronologique et de calendrier :

<!--some of these are NOT available right now; if you make this public, comment out the ones not there-->

| Fonctionnalité | Vue de tableau | Vue chronologique | Vue de calendrier | Vue Liste |
|-----------------------------------------------------------------------|------------|---------------|--------------|---------|
| Afficher les enregistrements sous forme de tableau | ✓ |              | | ✓ |
| Afficher tous les champs sous forme de colonnes dans un tableau ou une liste | ✓ |              |    | ✓ |
| Masquer ou afficher des champs (ou des colonnes) | ✓ |               |    | ✓ |
| Modifier les valeurs de champ de chaque enregistrement | ✓ |               |             | ✓ |
| Ajouter des enregistrements en tant que nouvelles lignes dans la vue | ✓ |               |        | ✓ |
| Ajouter des champs en tant que nouvelles colonnes dans la vue | ✓ |               |         | ✓ |
| Copier des lignes d’une liste externe et les coller dans un tableau | ✓ |               |          | ✓ |
| Afficher des enregistrements dans une chronologie |            | ✓ |             |  |
| Filtrer des enregistrements | ✓ | ✓ | ✓ | ✓ |
| Afficher des enregistrements sur un calendrier |           |              | ✓ |  |
| Regrouper les enregistrements | ✓ | ✓ |  |  |
| Trier les enregistrements | ✓ |              |  | ✓ |
| Attribuer des couleurs aux enregistrements | ✓ | ✓ | ✓ |  |
| Attribuer des couleurs aux regroupements |           | ✓ |  |  |
| Rechercher des enregistrements spécifiques | ✓ | ✓ |  | ✓ |
| Partager la vue avec d&#39;autres personnes | ✓ | ✓ | ✓ | ✓ |
| Ouvrir la page de l’enregistrement à partir de la vue. | ✓ | ✓ |    | ✓ |
| Afficher les enregistrements par année et par trimestre |           | ✓ |    |  |
| Afficher les enregistrements par mois |           | ✓ | ✓ |  |
| Afficher les enregistrements par semaine |           |               | ✓ |  |
| Exporter les informations d’une vue | ✓ |               |    |  |
| Afficher en plein écran | ✓ | ✓ | ✓ |  |
| Créer des enregistrements dans la vue | ✓ | ✓ | ✓ | ✓ |
| Répartir les enregistrements en fonction de leurs connexions |          | ✓ |    |  |
| Copier ou dupliquer la vue | ✓ | ✓ | ✓ | ✓ |
| <span class="preview">Afficher les sections personnalisées</span> | ✓ | ✓ | ✓ | ✓ |

## Créer ou modifier des vues {#create-or-edit-views}

Les informations de cette section s&#39;appliquent aux types d&#39;affichage suivants :

* Tableau
* Journal
* Calendrier

Pour plus d&#39;informations sur les vues de liste, voir [Gérer la vue de liste](/help/quicksilver/planning/views/manage-the-list-view.md).

{{step1-to-planning}}


1. Cliquez sur la vignette d’un espace de travail.

   L’espace de travail s’ouvre et les types d’enregistrements s’affichent sous forme de cartes.

1. Cliquez sur la vignette d’un type d’enregistrement pour plus de détails.

   La page de type d’enregistrement s’ouvre.

   Par défaut, tous les enregistrements du type sélectionné s’affichent dans la vue tableau.

1. Cliquez sur l&#39;icône de liste déroulante ![Icône de liste déroulante](assets/drop-down-icon.png) en regard du nom de la vue actuelle, puis cliquez sur **+Nouvelle vue**.

1. Choisissez parmi les types de vues suivants :

   * Tableau
   * Journal
   * Calendrier

1. Choisissez un type d&#39;affichage, puis cliquez sur **Créer**. Une nouvelle vue est ajoutée au menu déroulant <span class="preview"> dans la section **Mes vues**</span>.

   <span class="preview">Les vues partagées sont répertoriées sous la section **Vues partagées**. </span>

   >[!TIP]
   >
   >Lorsque vous créez un type d’enregistrement, la vue de tableau est également créée par défaut.
   >
   >Pour créer une vue de calendrier ou de chronologie, le type d’enregistrement pour lequel vous créez la vue doit comporter au moins deux champs de date.
   >
   >Dans le cas contraire, les options Chronologie et Calendrier sont grisées.
   >  

   ![Créer une zone d&#39;affichage](assets/create-view-box.png)


1. <span class="preview">(Facultatif) Depuis une vue que vous avez créée ou qui est partagée avec vous, passez la souris sur le nom de la vue, puis cliquez sur le menu **Plus** ![Menu Plus](assets/more-menu.png) > **Déplacer vers la section** > choisir une section pour déplacer la vue vers une autre section</span>

   <span class="preview">Ou</span>

   <span class="preview">Cliquez sur **Nouvelle section** pour créer une section.</span>

   <span class="preview">La boîte **Nouvelle section** s&#39;ouvre.</span>

1. <span class="preview">(Conditionnel) Dans la zone **Nouvelle section**, ajoutez un nom pour la section, puis cliquez sur **Créer**.</span>

   <span class="preview">![Nouvelle zone de section pour les vues](assets/new-section-box-with-create-button.png)</span>

   <span class="preview">La vue que vous avez sélectionnée est placée sous la nouvelle section. Vous pouvez déplacer des vues entre les sections à tout moment.</span>

   <span class="preview">Les sections créées ne sont visibles que par vous. Les autres utilisateurs peuvent créer leurs propres sections.</span>

1. <span class="preview">(Facultatif) Pointez sur le nom d’une section, cliquez sur le menu **Plus** ![Plus](assets/more-menu.png), puis cliquez sur **Renommer** pour renommer une section.</span>

1. (Facultatif) Pour modifier une vue existante, cliquez sur le menu déroulant à droite du nom de la vue actuelle, puis tapez le nom d&#39;une vue dans le champ **Rechercher** et appuyez sur Entrée sur votre clavier.

   >[!TIP]
   >
   >Vous pouvez utiliser la combinaison de clavier suivante pour ouvrir la zone de recherche globale à partir de n’importe quelle page Workfront Planning et rechercher des vues :
   >
   >* CTRL+K pour Windows
   >* ⌘+K pour Mac
   >
   >![Zone de recherche globale](assets/global-search-box.png)

1. (Facultatif) Dans le menu déroulant Affichage , faites glisser et déposez les vues dans l’ordre de votre préférence.

   ![Liste déroulante des types de vue à partir de la liste des types d’enregistrement](assets/view-types-drop-down-from-record-type-list.png)

1. (Le cas échéant) Cliquez sur **Suivant** lors de la création d’une vue chronologique ou de calendrier.

   Par défaut, Workfront donne à la vue l’un des noms suivants :

   * `Table < number >`
   * `Timeline < number >`
   * `Calendar < number >`

   Le nombre est un incrément généré automatiquement.

1. (Le cas échéant) Sélectionnez les **dates de début** et **de fin** pour les enregistrements qui s’afficheront dans la vue chronologique ou de calendrier.

   >[!NOTE]
   >
   >    Vous pouvez effectuer un choix parmi les champs de date d’enregistrement ou les champs de date de recherche parmi les types d’objet ou d’enregistrement connectés.
   >
   >Vous devez utiliser des agrégateurs pour les champs de date (MAX ou MIN) lorsque vous sélectionnez des champs de recherche lors de la connexion des types d’enregistrements. Seul l’ajout des agrégateurs vous permet d’utiliser les dates des connexions comme dates de début et de fin pour les vues chronologique et Calendrier.
   >
   >Pour plus d’informations, consultez la section [Connecter des types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).

1. Cliquez sur **Créer**.

   La vue s’affiche dans un nouvel onglet. Les vues s’affichent dans l’ordre chronologique à partir du moment où elles ont été créées ou partagées avec vous.
1. (Facultatif) Cliquez sur le menu **Plus** ![Autres vues d&#39;icône en forme de flèche](assets/more-caret-down-icon-views.png) en regard de la dernière vue pour afficher toutes les vues pour le type d&#39;enregistrement sélectionné.

1. (Facultatif) Pour renommer une vue après sa création, cliquez sur le menu déroulant de la vue, puis sur le menu **Plus** ![Menu supplémentaire](assets/more-menu.png) > **Renommer** pour mettre à jour le nom de la vue

   Ou

   Double-cliquez sur le nom de la vue et commencez à saisir le nouveau nom. <!--ensure there is not another saving step here?!-->

1. (Facultatif) Cliquez sur l’icône **Plein écran** ![Icône Ouvrir le plein écran](assets/open-full-screen-icon.png) pour ouvrir un affichage en plein écran, puis sur l’icône **Quitter le plein écran** ![Icône Quitter le plein écran](assets/exit-full-screen-icon.png) ou sur la touche Échap du clavier pour quitter le plein écran.

1. (Facultatif) Pour gérer un type de vue spécifique, consultez les articles suivants :

   * [Gérer la vue de tableau](/help/quicksilver/planning/views/manage-the-table-view.md)
   * [Gérer la vue chronologique](/help/quicksilver/planning/views/manage-the-timeline-view.md)
   * [Gérer la vue de calendrier](/help/quicksilver/planning/views/manage-the-calendar-view.md)

## Activation de l&#39;indicateur de présence en temps réel dans une vue

Vous pouvez voir si d’autres utilisateurs modifient des enregistrements en même temps que vous en suivant les indicateurs de présence en temps réel dans la vue.

>[!NOTE]
>
>Vous ne pouvez pas afficher les indicateurs de présence en temps réel dans une vue Liste.

Par défaut, les avatars d’autres utilisateurs qui modifient les informations d’enregistrement en même temps que vous s’affichent dans le coin supérieur droit de toutes les vues d’enregistrement.

Lorsque vous affichez la vue Tableau, vous pouvez également voir quel champ un autre utilisateur est en train de modifier au moment où vous affichez l’enregistrement.

Pour plus d’informations, consultez la section [Gérer la vue en tableau](/help/quicksilver/planning/views/manage-the-table-view.md).



<!--## Add a view as a favorite - this is not possible yet-->
