---
title: Gestion de la vue Liste dans Adobe Workfront Planning
description: Vous pouvez afficher les objets et leurs champs dans une vue Liste, lorsque vous y accédez dans la page Enregistrements connectés d’un enregistrement, dans Adobe Workfront Planning. Cet article décrit comment créer ou modifier une vue Liste dans la page Enregistrements connectés d’un enregistrement.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 1c7e6973-6e9e-4c93-9d3b-89ed90df9d14
last-update: 2026-04-01T18:23:03.000Z
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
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
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '2189'
ht-degree: 1%
---

# Gestion de la vue Liste dans Adobe Workfront Planning

<!--
although list views in Planning are very similar to Workfront enhanced lists, keep this one separate with all the information, because of Planning standalone; some information here is also duplicated in this main Glist article: help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md
-->

<!--If the List view in Project connected pages and request forms stays the same after GTable rolls out - keep this as the List view and change the Table view to "Table redesigned view" for now; keep it "the table view" there for later-->

<span class="preview">Les informations mises en évidence sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles en général. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Vous pouvez afficher les objets dans la vue Liste dans Adobe Workfront Planning dans les zones suivantes :

* Une page d&#39;enregistrements connectée pour les projets dans la zone des détails d&#39;un enregistrement

  ![Projets sur la page des enregistrements connectés dans la vue Liste](assets/projects-on-connected-records-page-list-view.png)

* Une liste de formulaires de demande au niveau du type d’enregistrement

  ![Formulaires de demande dans la vue Liste](assets/request-forms-in-list-view.png)

Cet article décrit comment naviguer dans une vue de liste, la créer ou la modifier dans Workfront Planning.

Pour plus d’informations sur toutes les autres vues disponibles dans Workfront Planning, consultez [Gérer les vues d’enregistrement](/help/quicksilver/planning/views/manage-record-views.md).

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

## Considérations relatives aux vues Liste

* Tenez compte des points suivants pour la vue Liste de pages des enregistrements connectés :

  * Vous pouvez uniquement afficher les projets dans la vue Liste dans la page Enregistrements connectés d’un enregistrement. La vue Liste n&#39;est disponible pour aucun autre objet ou type d&#39;enregistrement dans une page d&#39;enregistrements connectée.

  Pour plus d&#39;informations sur la création d&#39;une page d&#39;enregistrements connectés, voir [Ajouter une page d&#39;enregistrements connectés à un enregistrement](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md).
  * Avant de pouvoir afficher une vue Liste dans une page Enregistrements connectés d’un enregistrement, vous devez connecter les projets Workfront aux types d’enregistrements Planning. Pour plus d’informations, consultez la section [Connecter des types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).
  * Vous pouvez créer plusieurs vues de liste pour les projets dans la page d&#39;enregistrements connectés d&#39;un enregistrement.

* Tenez compte des points suivants pour la vue Liste des formulaires de demande :

  * Vous ne pouvez pas créer ou modifier des vues de liste supplémentaires pour les formulaires de demande Planning. Workfront crée une vue Liste pour les formulaires de demande. <!--this will change-->

    Pour plus d&#39;informations sur les formulaires de demande, voir [Créer et gérer un formulaire de demande dans Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).
* Selon l’emplacement d’affichage, toutes les vues de liste ne comportent pas tous les éléments décrits dans cet article.

## Gestion d’une vue de liste {#manage-a-list-view}

>[!NOTE]
>
>Toutes les zones qui s’affichent dans une vue de liste ne comportent pas tous les éléments décrits dans cette section.

Les vues Liste Workfront Planning sont similaires aux listes améliorées de Workfront. La plupart des éléments des vues améliorées existent également dans les vues Liste de Workfront Planning.

Pour plus d&#39;informations, voir [Utiliser des listes améliorées](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

<!--
Removed - more direct steps below: 
{{step1-to-planning}}

1. (Conditional) To access a projects connected page, do the following: 

    1. Click a workspace card, then click a record type card. 
    1. From any view, click the name of a record to open the record's preview or details page. 
    1. Add a **Connected records page** for connected projects as described in the article [Add a Connected records page to a record](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md).

    The Connected records page displays projects connected to the record in the list view. 

    ![Projects on connected records page in list view](assets/projects-on-connected-records-page-list-view.png)

1. (Conditional) To access a list of request forms, do the following: 

    1. {{step1-to-planning}}

    1. (Conditional) To access a projects connected page, do the following: 

    1. Click a workspace card, then click a record type card.
    1. Click the **More** menu ![More menu](assets/more-menu.png) to the right of the record name in the header, then click **Manage request forms**.

        A list of request forms displays.

-->

1. Accédez à une vue Liste dans l’une des zones suivantes :

   * Une page d&#39;enregistrements connectée pour les projets dans la zone des détails d&#39;un enregistrement
   * Page Formulaires de demande d’un type d’enregistrement

   >[!TIP]
   >
   ><span class="preview">Le nombre d&#39;éléments dans la liste s&#39;affiche à gauche de la zone de recherche rapide dans le coin supérieur droit de la liste. Le nombre reflète le nombre d’éléments affichés avec des filtres appliqués à la liste. Les éléments que vous n’êtes pas autorisé à consulter ne sont pas comptabilisés. </span>


1. (Conditionnel) Si disponible, effectuez l’une des opérations suivantes pour modifier la vue Liste :

   1. Développez le menu des vues déroulantes dans le coin supérieur gauche de la liste pour sélectionner une autre vue, ou cliquez sur **Nouvelle vue** et créez-en une autre.

      Les vues s’affichent dans l’une des sections suivantes :

      * **Vues du système**, créées par Workfront.
      * **Vues partagées**, partagées avec vous par d&#39;autres personnes.
      * **Mes vues**, créées par vous.

      >[!TIP]
      >
      >Les vues sont partagées dans l’ensemble du système. Si vous créez une vue Projets pour un type d’enregistrement, vous pouvez l’afficher sur d’autres types d’enregistrement qui affichent les projets connectés.
      ><span class="preview">Vous pouvez créer des sections personnalisées pour vos vues. Pour plus d’informations, voir [Gérer les vues d’enregistrement](/help/quicksilver/planning/views/manage-record-views.md). </span>

   1. Passez la souris sur le nom d&#39;un affichage existant et cliquez sur le menu **Plus** ![Plus](assets/more-menu.png), puis, selon le type d&#39;affichage auquel vous accédez, cliquez sur l&#39;un des éléments suivants :
      * **Renommer** pour donner un nouveau nom à la vue. Cette option est disponible uniquement pour **Mes vues**.
      * **Partager**, pour partager la vue avec d&#39;autres personnes. Lorsqu&#39;une personne partage une vue avec vous, elle s&#39;affiche dans la zone **Vues partagées** du menu déroulant des vues. Disponible pour **Mes vues** et **Vues partagées**.
      * **Supprimer**, pour supprimer la vue. Non disponible pour **Vues du système**.
      * <span class="preview">**Copier**, pour copier la vue.</span>
      * **Copier avec préférences** <span class="preview"> ou **Copier avec mes modifications**</span>, pour copier l&#39;affichage avec les modifications que vous avez apportées au lieu de copier l&#39;affichage d&#39;origine qui a été partagé avec vous. Cette option est disponible uniquement sur les **vues du système** et les **vues partagées**.
      * <span class="preview">Déplacez vers la section pour déplacer la vue vers une section existante ou nouvelle que vous créez. Pour plus d’informations, voir [Gérer les vues d’enregistrement](/help/quicksilver/planning/views/manage-record-views.md). </span>



      >[!NOTE]
      >
      >* Vous devez disposer d’autorisations de niveau Gérer sur une vue pour pouvoir la modifier, la partager ou la supprimer.
      >
      >* Vous ne pouvez pas modifier les vues système.
      >
      >* Vous pouvez réinitialiser un affichage partagé avec vous et pour lequel vous disposez uniquement d&#39;autorisations d&#39;affichage, après l&#39;avoir modifié pour restaurer ses préférences d&#39;origine, ou vous pouvez le copier avec vos modifications et partager la copie. Pour plus d&#39;informations, voir [Utiliser des listes améliorées](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

   1. Cliquez sur l’icône **Filtre** ![Icône Filtre](assets/filter-icon.png) pour ajouter un filtre à la vue. Les résultats sont immédiatement filtrés dans la liste. Vous ne pouvez pas enregistrer ni nommer les filtres. Les filtres sont mémorisés lorsque vous accédez à la page ultérieurement et ils font partie des vues partagées.

      >[!TIP]
      >
      >* Pour appliquer un filtre personnalisé, sélectionnez l’une des options suivantes pour une valeur de champ :
      >
      >   * **Me (utilisateur connecté)** pour faire référence à l&#39;utilisateur connecté dans les champs faisant référence aux utilisateurs.
      >
      >   * **Mes équipes** ou **Mon équipe interne** pour faire référence à vos équipes dans les champs faisant référence aux équipes.
      >
      >   * **Mes groupes** ou **Mon groupe principal** pour faire référence à vos groupes dans les champs faisant référence à des groupes.
      >
      >   * **Ma société** pour faire référence à votre société dans les champs qui font référence à des sociétés.
      > 
      >   * **Mes rôles** ou **Mon rôle principal** pour faire référence à vos fonctions dans les champs faisant référence à des rôles.
      <!--
        >* <span class="preview">When you filter by date, you can apply relative dates to make the filter more flexible. The results update every time the view loads without having to modify the filter. Choose from the following relative dates: </span>
        >
        >    <div class="preview">
        >
        >   * **Is today**
        >   * **Is yesterday**
        >   * **Is tomorrow**
        >   * **Is this month**
        >   * **Is last month**
        >   * **Is next month**
        >
        >  </div>
        -->

   1. Cliquez sur l’icône **Colonnes** ![Icône Colonnes](assets/columns-icon.png) pour sélectionner les colonnes à afficher ou à masquer dans l’affichage.
   1. Pointez sur le nom d’une colonne, puis cliquez sur la flèche vers le bas située à gauche du nom de la colonne, puis cliquez sur l’une des options suivantes :
      * **Renommer** pour ajouter un **libellé personnalisé** pour la colonne. Le nom du champ d’origine dans Workfront ne change pas.
      * **Trier**, pour trier la liste selon le champ sélectionné. Une icône de tri indiquant le sens du tri est ajoutée à l’en-tête de colonne.
   1. Cliquez sur l’en-tête d’une colonne, puis faites-la glisser et déposez-la à un autre emplacement de la liste.

      Impossible de déplacer la première colonne.
   1. Cliquez sur l’icône **+** dans le coin supérieur droit de la liste pour ajouter ou supprimer des colonnes dans la liste, puis cliquez sur **Enregistrer**.

      Le **gestionnaire de colonnes** s’ouvre.

      Vous ne pouvez ajouter que des champs existants à la vue Liste.
      Vous ne pouvez pas supprimer le champ principal dans la vue Liste qui s’affiche dans la première colonne.

   1. Cliquez sur l’icône **Formater les cellules** ![Formater les cellules](assets/format-cells-icon.png). La zone **Format** s&#39;ouvre. <!--change the name of the box when they update it-->
      Procédez comme suit :

      1. Cliquez sur **Ajouter une condition**.
      1. Dans la ligne **If**, sélectionnez un champ, choisissez une valeur de champ et ajoutez un modificateur. Les modificateurs changent en fonction du type de champ choisi.

         >[!TIP]
         >
         >Seuls les champs visibles dans la vue Liste sont disponibles pour la mise en forme conditionnelle.

      1. (Facultatif) Au lieu d’ajouter une valeur de champ, cliquez sur l’icône **Comparer à un autre champ** ![Comparer à un autre champ](assets/compare-to-another-field-icon.png) et sélectionnez un champ dont vous souhaitez comparer la valeur à celle du champ sélectionné. Vous pouvez, par exemple, comparer les champs Propriétaire du projet et Sponsor du projet .

         >[!TIP]
         >
         >Seuls les champs visibles dans la vue Liste sont disponibles pour la mise en forme conditionnelle. Les champs comparés doivent être du même type.

      1. (Facultatif) Cliquez sur **Ajouter une condition** dans la ligne **If** pour ajouter d’autres conditions à la même règle.

         >[!TIP]
         >
         >Vous pouvez ajouter jusqu’à 10 conditions dans une règle de conditionnement et vous pouvez avoir jusqu’à 20 règles pour un champ.

      1. Cliquez sur le connecteur **Or** entre les conditions pour passer à **And** et indiquer que plusieurs conditions doivent être remplies en même temps. **Ou** est le connecteur par défaut.
      1. Dans la ligne **Format**, sélectionnez un champ pour indiquer la colonne qui sera formatée. <!--edit this area, if it changes names??-->
      1. (Facultatif) Cliquez sur l’icône **cercle de couleur** ![icône de cercle de couleur](assets/color-circle.png) en regard du champ sélectionné, pour le développer et choisir une autre couleur dans la zone **Remplissage de cellule** pour modifier la couleur de l’arrière-plan dans une cellule ou sélectionnez une couleur dans la zone **Couleur du texte** pour modifier la couleur du texte dans une cellule.
      1. Cliquez sur l’icône **Format de texte** ![Icône Format de texte](assets/text-format-icon.png) et sélectionnez l’une des options suivantes pour formater le texte dans une cellule :
         * Gras
         * Italiques

      1. Activez le paramètre **Appliquer à la ligne** pour appliquer la mise en forme à l’ensemble de la ligne du champ qui répond aux conditions.
      1. (Facultatif) Cliquez sur **Ajouter une condition** dans la zone **Format** pour ajouter une autre règle pour un autre champ et répétez les étapes ci-dessus.
      1. (Facultatif) Cliquez sur **Effacer tout** pour supprimer toute mise en forme.
      1. Cliquez en dehors de la zone **Format** pour la fermer.

         Vous revenez alors à la vue Liste.
         La mise en forme est appliquée immédiatement à la vue Liste.
         Un point bleu se trouve en regard de l’icône **Formater les cellules** pour indiquer que la vue a une mise en forme spéciale appliquée.

   1. (Facultatif) Cliquez sur l’icône **Regroupement** ![Icône de regroupement](assets/grouping-icon.png) pour regrouper les éléments de la liste par un champ commun. Select l’une des options ou utilisez la barre de recherche pour rechercher un champ.

      Le champ doit être une colonne de la liste pour que vous puissiez effectuer un regroupement. Tous les types de champ ne peuvent pas être utilisés pour les regroupements.

   1. Cliquez sur l’icône **Hauteur de ligne** ![Icône de hauteur de ligne](assets/row-height-icon.png) pour mettre à jour la longueur verticale d’une ligne. Choisissez l’une des options suivantes :

      * Court
      * Standard. Il s’agit du choix par défaut.
      * Moyen
      * Grand

      <!--leave these here, although they duplicate for Enhanced lists in Workfront-->

1. (Facultatif) Ajoutez un mot-clé dans la zone de recherche située dans le coin supérieur droit de la liste pour rechercher un élément.

   Les éléments qui correspondent à votre terme de recherche sont mis en surbrillance dans la liste.

   <span class="preview">La liste est filtrée pour afficher uniquement les éléments qui correspondent à la recherche. </span>

1. (Facultatif et conditionnel) Dans la page connectée des projets <!--change projects to items here when more items will display in the Glist-->, pour ajouter d&#39;autres éléments à la liste et les connecter automatiquement à l&#39;enregistrement sélectionné, effectuez l&#39;une des opérations suivantes :

   * Cliquez sur **Connecter des enregistrements** dans le coin supérieur droit de la liste pour ajouter des éléments existants.
   * Cliquez sur **Nouvelle ligne** au bas de la liste pour ajouter de nouveaux éléments.
1. Cliquez sur le nom d’un élément de la liste pour l’ouvrir dans un autre onglet du navigateur.
1. Double-cliquez à l&#39;intérieur d&#39;une cellule de la liste pour modifier les informations d&#39;un champ, puis appuyez sur Entrée pour enregistrer vos modifications.

   Certains champs sont en lecture seule. Par exemple, le pourcentage d’achèvement d’un projet est un champ calculé par le système et que vous ne pouvez pas modifier manuellement.

1. (Conditionnel) Pour sélectionner des champs de type, utilisez les flèches de votre clavier pour parcourir la liste des options, puis appuyez sur la barre d’espace pour sélectionner le bon choix.

   Utilisez la ligne **Rechercher** dans certains types de champs pour trouver l&#39;option appropriée.

   Vous pouvez ajouter de nouvelles options directement à partir de la cellule du champ si aucun résultat n’est trouvé. Cette fonctionnalité peut ne pas être disponible sur toutes les listes.

1. Pointez sur le nom d’un élément dans la liste, cliquez sur le menu **Plus** [Plus](assets/more-menu.png) et cliquez sur **Afficher** pour ouvrir l’élément dans un autre onglet

   Ou

   Select un ou plusieurs éléments, remarquez la barre d’actions située en bas de la liste, puis cliquez sur l’un des éléments suivants, le cas échéant.

   Selon la zone à partir de laquelle vous accédez à la vue Liste, cliquez sur l’une des options suivantes :

   * **Supprimer** pour supprimer l’élément. La suppression d’un projet le déconnecte de l’enregistrement et le déplace vers la Corbeille de Workfront. Les administrateurs et administratrices de Workfront peuvent récupérer les projets supprimés jusqu’à 30 jours après leur suppression. La suppression d’un formulaire ne supprime pas les demandes ou les enregistrements créés lors de l’envoi du formulaire.
   * **Déconnecter** dans la page de connexion des projets, pour déconnecter un projet de l&#39;enregistrement. La déconnexion d’un projet supprime cet enregistrement et toutes les valeurs de ses champs de recherche de l’enregistrement actif.

     ![Barre d&#39;actions dans la vue Liste des enregistrements connectés](assets/actions-bar-connected-records-page-list-view.png)

   * **Modifier le formulaire** : ouvre un formulaire de demande Planning et vous permet de le modifier.
   * **Dépublier** : dépublie un formulaire de demande. Le formulaire est supprimé de la zone des Demandes et les utilisateurs et utilisatrices ne peuvent plus ajouter de demandes à ce type d’enregistrement.
   * **Partager** : ouvre la boîte Partage d&#39;un formulaire de demande que vous pouvez partager avec d&#39;autres utilisateurs.
   * **Copier le lien** : copie un lien vers un formulaire de demande Planning afin que vous puissiez le partager avec d&#39;autres utilisateurs. Si le formulaire est partagé publiquement, vous pouvez partager le lien avec des personnes en dehors de Workfront Planning.

     ![Barre d&#39;actions dans la liste des demandes Planning](assets/actions-bar-in-inake-forms-list.png)



