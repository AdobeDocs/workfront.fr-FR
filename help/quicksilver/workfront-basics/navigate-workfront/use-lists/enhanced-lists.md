---
navigation-topic: get-started-with-workfront
title: Utiliser des listes améliorées
description: Les listes améliorées utilisent un format de tableau pour afficher les éléments de liste et leur aspect est différent de celui des listes standard.
author: Lisa
feature: Get Started with Workfront
exl-id: 4c25ed54-b147-4fd3-8d00-6f1ba61bbd38
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/2h2QsF799S3w-QTA1sswerywOQvdO9uWZppf5Y-tZvk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0765c0f585fe3ac1f055d601ce2aa21fbe2da3d1
workflow-type: tm+mt
source-wordcount: '4295'
ht-degree: 2%
---
# Utiliser les listes améliorées

{{preview-fast-release-general}}

Des listes améliorées sont disponibles dans certaines parties d’Adobe Workfront. Ces listes utilisent un format de tableau pour afficher les éléments de liste et leur aspect est différent de celui des listes standard. La gestion des vues est également améliorée, notamment le filtrage, le regroupement, la gestion des colonnes et la recherche.

Pour plus d&#39;informations sur les listes standard, consultez [Prise en main des listes dans Adobe Workfront](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/view-items-in-a-list.md).

>[!NOTE]
>
>Chaque liste améliorée peut être configurée différemment pour vous aider à afficher les données dont vous avez besoin. Chaque liste n’utilise pas toutes les fonctionnalités décrites dans cet article. En outre, certaines listes peuvent comporter des fonctionnalités spécifiques qui s’appliquent uniquement à cette liste.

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
   <td>
   <p>Contributeur ou supérieur</p>
   <p>Requête ou supérieure</p></td>
  </tr>
 </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Objets utilisant des listes améliorées

Vous trouverez ci-dessous certains types de listes d’objets Workfront qui utilisent le format de liste amélioré et certaines des zones où elles s’affichent par défaut lorsque vous disposez des droits pour afficher l’objet.

>[!NOTE]
>
>Cette liste n’est pas exhaustive. Chacune de ces listes d’objets peut également apparaître dans un rapport ou un tableau de bord. Par exemple, un rapport de requête ou un tableau de bord contenant un rapport de requête affiche également une liste de requêtes.

| Liste Workfront | Emplacement de la liste d’objets |
| --- | --- |
| Priorités | <ul><li>Accueil > sélectionnez l’icône Priorités dans le menu de gauche</li><li>Menu principal > Priorités</li></ul> |
| Liste des requêtes | <ul><li>Menu principal > Demandes (nouvelle expérience uniquement)</li><li>Widget Mes demandes sur l’Accueil</li></ul> |
| Listes de statuts, priorités, gravités, conditions et taux de change dans la configuration | <ul><li>Configuration > Préférences du projet > Statuts</li><li>Configuration > Préférences du projet > Priorités</li><li>Configuration > Préférences du projet > Gravités</li><li>Configuration > Préférences du projet > Conditions</li><li>Configuration > Préférences du projet > Taux de change</li></ul> |
| Listes d’actions et de champs suivis dans les Flux de mise à jour | <ul><li>Onglet Configuration > Interface > Mettre à jour les flux > Champs suivis</li> <li>Onglet Configuration > Interface > Mettre à jour les flux > Actions</li></ul> |
| Liste des cartes de performance | Configuration > Cartes de performance |
| Liste des types de risques | Configuration > Types de risques |
| Liste des fonctions et taux sur une carte tarifaire | Configuration > Cartes tarifaires > sélectionner une carte tarifaire > Fonctions et taux |
| Liste des emplacements | Configuration > Emplacements |
| Liste des traductions | Configuration > Localisation |
| Listes des intégrations | <ul><li>Configuration > Documents > Intégration SharePoint</li><li>Configuration > Documents > Intégration personnalisée</li><li>Configuration > Documents > Experience Manager Assets</li></ul> |
| <span class="preview">Liste des modèles de mise en page</span> | <span class="preview">Configuration > Interface > Modèles De Disposition</span> |
| <span class="preview">Liste des notifications d’événement</span> | <ul><li><span class="preview">Configuration > E-Mail > Notifications > Notifications D’Événement</span></li><li><span class="preview">Page Détails du groupe > Notifications d’événement</span></li></ul> |
| Liste des rapports | Menu principal > Rapports (**Les dossiers partageables** doivent être activés) |
| Listes de rubriques de file d’attente, de groupes de rubriques et de règles de routage | <ul><li>Projet ou modèle > Rubriques de file d&#39;attente</li><li>Projet ou modèle > Groupes de sujets</li><li>Projet ou modèle > Règles de transmission</li></ul> |
| Liste des instantanés | Projet > Instantanés |
| Liste des ressources pour la facturation | Projet > Ressource pour la facturation |
| Liste des prédécesseurs | Configuration > Tâche ou tâche de modèle > Tâches antérieures |
| Nouvelles affectations avancées pour une tâche | Tâche > Affectations > Avancé |
| Vue Toutes les versions d’un document | Projet > Documents > Détails du document > Toutes les versions |
| Vue Administration des forums | Panoramas > Vue Administration |
| Documents sur l’espace de stockage dans le cloud d’Adobe | Projet, tâche, événement, portefeuille, programme, modèle, tâche de modèle > Documents |
| Listes des plans de scénario <!--and initiatives--> | Menu principal > Scénarios |
| Listes des profils de feuilles de temps et des types d&#39;heures | <ul><li>Configuration > Feuilles de temps et heures > Profils de feuilles de temps</li><li>Configuration > Feuilles de temps et heures > Types d&#39;heures</li></ul> |

<!--
| Lists of goals and progress indicators | <ul><li>Main Menu > Goals</li><li>Main Menu > Goals > Progress Indicators</li></ul> |
| <span class="preview">List of iterations</span> | <span class="preview">Team > Iterations</span> |
| <span class="preview">List of risks on a project</span> | <span class="preview">Project > Risks</span> |
| <span class="preview">List of schedules</span> | <span class="preview">Setup > Schedules</span> |
| <span class="preview">List of group schedules</span> | <span class="preview">Setup > Groups > Group > Schedules</span> |
| <span class="preview">List of access levels</span> | <span class="preview">Setup > Access Levels</span> |
| <span class="preview">List of Email Templates</span> | <span class="preview">Setup > Email > Notifications > Email Templates</span> |
| <span class="preview">List of Reminder Notifications</span> | <span class="preview">Setup > Email > Notifications > Reminder Notifications</span> |
| <span class="preview">List of Expense Types</span> | <span class="preview">Setup > Expense Types</span> |
| <span class="preview">List of Billing records for a project</span> | <span class="preview">Project > Billing records</span> |
| <span class="preview">List of Milestone Paths</span> | <span class="preview">Setup > Processes > Milestone Paths</span> |
-->
<!--
| List of expense types | Setup > Expense Types |
| List of rate cards | Setup > Rate Cards |
-->


<!--

| <span class="preview">List of layout templates</span> | <ul><li><span class="preview">Setup > Interface > Layout Templates</span></li><li><span class="preview">Group Detail page > Layout Templates</span></li></ul> |

Under Locations?
| <span class="preview">Lists of timesheet profiles and hour types</span> | <span class="preview"><ul><li>Setup > Timesheets and Hours > Timesheet Profiles</li><li>Setup > Timesheets and Hours > Hour Types</li></ul></span> |

Last, under Scenario Planner
| <span class="preview">Lists of goals and progress indicators</span> | <ul><li><span class="preview">Main Menu > Goals</span></li><li><span class="preview">Main Menu > Goals > Progress Indicators</span></li></ul> |

-->

## Ajouter des éléments à une liste améliorée

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

Selon la liste améliorée que vous consultez, effectuez l’une des opérations suivantes :

1. Cliquez sur le bouton **Nouveau** ou **Ajouter** bleu en haut à droite de la liste. Cette option ouvre une boîte de dialogue dans laquelle vous pouvez saisir des informations. Les données sont enregistrées en tant que nouvelle ligne dans le tableau.

   Ou

1. Cliquez sur **Nouvelle ligne** en bas de la liste. Cette option ajoute une nouvelle ligne au tableau. Double-cliquez dans une cellule pour y saisir des informations. Chaque cellule représente un champ pour l’élément de liste. Les champs doivent exister avant de les voir dans la liste.

   Les listes améliorées prennent en charge les types de champs suivants :

   * Texte d’une seule ligne : vous pouvez saisir des informations alphanumériques limitées.
   * Nombre : Vous devez saisir les informations sous forme numérique.
   * Devise : vous devez saisir les informations sous la forme d&#39;un nombre précédé d&#39;un symbole de devise.
   * Date : utilisez le calendrier pour sélectionner une date.
   * Date et heure : utilisez le calendrier pour sélectionner une date et une heure.
   * Liste déroulante à sélection unique ou multiple : sélectionnez une ou plusieurs options dans un menu déroulant. Si elle est prise en charge sur une liste, vous pouvez créer de nouvelles options directement à partir de la liste déroulante lorsqu’aucun résultat n’est trouvé.
   * Saisie semi-automatique : saisissez le nom d’un objet existant (par exemple, le nom d’un groupe ou d’un projet) et choisissez le nom dans la liste de suggestions.
   * Paragraphe : vous pouvez saisir plusieurs lignes d’informations alphanumériques.
   * Personne désignée (une ou plusieurs) : sélectionnez un ou plusieurs utilisateurs en tant que personne désignée pour l’élément de liste.
   * Sélecteur de couleurs : sélectionnez une couleur dans le sélecteur ou saisissez un code tel qu’un code hexadécimal ou RGB.

   Les champs déroulants Désignation, Sélection unique et Sélection multiple prennent en charge les commandes clavier suivantes :

   * Utilisez les flèches vers le haut et vers le bas de votre clavier pour vous déplacer dans la liste des éléments.
   * Appuyez sur la barre d’espace pour sélectionner un élément.
   * Appuyez sur la touche Supprimer pour supprimer un élément sélectionné.

   >[!NOTE]
   >
   >Chaque type de champ possède ses propres options de modification. Certains champs peuvent être en lecture seule.
   >
   >Notez que toutes les listes ne prennent pas en charge tous les types de champ.

![Exemple de liste améliorée](assets/glist-exchange-rates.png)

## Modifier les éléments intégrés

Certaines listes améliorées vous permettent de modifier des objets en ligne. Lorsque vous modifiez les informations sur les objets affichés dans une liste, l&#39;objet est immédiatement mis à jour.

Dans la liste :

1. Recherchez l’élément à modifier, puis cliquez dans n’importe quel champ de la liste.
1. Modifiez les informations dans cette cellule, puis appuyez sur Entrée.
1. Appuyez sur la touche de tabulation pour accéder à la cellule modifiable suivante.
1. Une fois toutes les cellules modifiées, appuyez sur Entrée pour enregistrer les modifications.

![Modifier la liste améliorée en ligne](assets/edit-enhanced-list-inline.png)

## Modifier les éléments à l’aide de la barre d’actions

Vous pouvez utiliser la barre d’actions d’une liste améliorée pour modifier des éléments de la liste. Toutes les barres d’actions n’incluent pas les mêmes options. En outre, certaines listes peuvent ne pas vous permettre de sélectionner des éléments et la barre d’actions n’est pas disponible.

1. Cochez la case en regard d’un élément d’une liste améliorée.

   La barre d’actions s’affiche en bas de l’écran.

   >[!NOTE]
   >
   >Selon la liste que vous modifiez, vous pouvez sélectionner un ou plusieurs éléments pour utiliser la barre d’actions.

1. Cliquez sur une action de la barre pour modifier des éléments. Voici quelques exemples d’actions :

   * Afficher
   * Modifier
   * Supprimer
   * Copier
   * Déplacer vers le dossier
   * Partager

   Si aucune action n’est disponible pour l’élément sélectionné, la barre d’actions indique « Aucune action disponible ».

   ![Exemple de barre d&#39;actions](assets/glist-action-bar-statuses.png)

1. Pointez sur le champ principal d’un élément de liste, puis cliquez sur l’icône de menu **Plus** ![Plus](assets/more-icon.png) pour afficher des actions supplémentaires. Certaines actions peuvent être spécifiques à cette liste.

   >[!TIP]
   >
   >Le champ principal s’affiche dans la première colonne de la liste.

   ![Exemple de menu supplémentaire](assets/glist-more-menu-priorities.png)

## Personnaliser les colonnes

Selon les objets que vous consultez dans une liste améliorée, vous pouvez masquer, afficher ou réorganiser les colonnes de la liste.

1. Cliquez sur **Colonnes** au-dessus de la liste.

   ![Exemple d’affichage des colonnes](assets/display-columns-090126.png)

1. Utilisez les boutons pour afficher ou masquer des colonnes dans la liste.

   Vous pouvez rechercher une colonne dans la zone de recherche.

1. Pour réorganiser les colonnes, cliquez sur l’icône **Faire glisser** ![Faire glisser l’icône](assets/drag-icon.png) et déplacer une colonne vers l’emplacement souhaité. Le déplacement de colonnes modifie automatiquement la liste.

   >[!NOTE]
   >
   >Le champ principal est la première colonne de la liste. Il est fixe en première position et vous ne pouvez pas modifier sa colonne. Si le nombre de colonnes est important, le champ principal est figé à gauche et lorsque vous faites défiler l’écran horizontalement, il est toujours visible.
   >
   >L’icône en regard d’un nom de champ affiche le type de champ, tel que du texte ou un champ de date.

   Un indicateur s’affiche sur le bouton **Colonnes** lorsque les colonnes sont masquées. L’indicateur n’apparaît pas lorsque vous réorganisez les colonnes.

   ![Indicateur de colonnes masquées](assets/glist-columns-hidden-indicator.png)

   Certaines listes vous permettent également de faire glisser les colonnes elles-mêmes dans l’ordre souhaité.

### Renommer les colonnes

Certaines colonnes vous permettent d’enregistrer un nom personnalisé pour le titre de la colonne.

1. Pointez sur la colonne, puis cliquez sur la flèche vers le bas et sélectionnez **Renommer**.

   ![Sélectionner Renommer sur la colonne](assets/glist-rename-or-sort-column.png)

1. Dans la boîte de dialogue **Renommer**, saisissez le nom de la colonne dans le champ **Libellé personnalisé**, puis cliquez sur **Enregistrer**.

   Le nouveau nom de colonne apparaît dans la liste.

### Ajouter et supprimer des colonnes à l’aide du gestionnaire de colonnes

Vous pouvez utiliser le **Gestionnaire de colonnes** dans certaines listes améliorées pour ajouter et supprimer facilement des colonnes de la liste. Vous pouvez ajouter ou supprimer des champs système et personnalisés qui existent déjà dans Workfront sous forme de colonnes à une liste améliorée.

Pour ajouter et supprimer des colonnes :

1. Cliquez sur l’icône + dans le coin supérieur droit du tableau pour ouvrir la zone **Gestionnaire de colonnes**.
1. Recherchez un champ d’objet existant dans la colonne **Disponible**, puis cliquez sur + à droite du nom du champ pour l’ajouter à la colonne **Sélectionné**.
1. Cliquez sur - à droite d’un champ de la colonne **Sélectionné** pour le supprimer de la liste.

   >[!NOTE]
   >
   >Certains champs peuvent être corrigés et ne peuvent pas être supprimés.

   <!-- Add info about Properties and KPIs when something gets released with those options -->

1. (Facultatif) Pour réorganiser les colonnes, passez la souris sur un nom de colonne dans la section **Sélectionné** et cliquez sur l’icône **Faire glisser** ![Faire glisser](assets/drag-icon.png). Déplacez les colonnes verticalement pour les placer dans l’ordre.
1. Cliquer sur **Enregistrer**.

   ![Gestionnaire de colonnes](assets/glist-column-manager.png)

   La liste met à jour les colonnes en fonction des choix que vous avez effectués.

## Personnaliser les lignes

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

Pour afficher le nombre total d’éléments dans une liste, effectuez l’une des opérations suivantes :

* Dans l’environnement de production :

  1. Ouvrez une liste améliorée.
  1. Faites défiler jusqu’au bas de la liste.

     Le nombre total d’éléments, en prenant en compte les filtres appliqués, s’affiche dans le coin inférieur droit de la liste.

<div class="preview">

* Dans l’environnement de Prévisualisation :

  1. Ouvrez une liste améliorée.
  1. Le cas échéant, affichez le nombre total d’éléments à gauche de la zone de recherche rapide, dans le coin supérieur droit de la liste.
  1. (Conditionnel) Si certains éléments ne s’affichent pas à l’écran par défaut, faites défiler la page pour en afficher plus.

</div>

Pour modifier la hauteur de ligne dans une vue :

1. Cliquez sur l’icône **Hauteur de ligne** ![Icône de hauteur de ligne](assets/row-height-icon.png) dans une liste améliorée.

   Cette option met à jour la longueur verticale d’une ligne. Choisissez l’une des options suivantes :
   * Court
   * Standard. Il s’agit du choix par défaut.
   * Moyen
   * Grand

Pour modifier l&#39;ordre des lignes :

1. Faites glisser et déposez des lignes dans l’ordre de votre choix.

   >[!NOTE]
   >
   >Si un tri est appliqué, vous ne pouvez pas modifier manuellement l&#39;ordre des lignes.

## Mise à jour des éléments de liste améliorés

Les éléments suivants sont des composants d’une liste améliorée :

* **Affichage** : définit les colonnes, filtres et regroupements de la liste avec des paramètres prédéfinis
* **Filtres** : limite la quantité d&#39;informations affichées dans la liste
* **Regroupements** : organisez les éléments de la liste en fonction de champs communs
* **Trier** : organise les éléments d&#39;une liste selon l&#39;ordre que vous avez identifié pour un champ donné
* **Rechercher** : recherche rapide un élément à l’aide d’un mot-clé de recherche

### Application et création de vues

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

Pour appliquer ou créer une vue :

1. Cliquez sur la liste déroulante **Vues** et sélectionnez une vue existante à appliquer à la liste

   Ou

   Cliquez sur **Nouvelle vue** pour en créer une.

1. (Conditionnel) Pour ajouter une nouvelle vue, saisissez un nom pour la vue, puis cliquez sur **Créer**.
1. (Facultatif) Masquez, affichez ou réorganisez les colonnes. Pour plus d&#39;informations, voir [Personnaliser les colonnes dans une liste améliorée](#customize-columns-in-an-enhanced-list).
1. (Facultatif) Filtrez la liste. Pour plus d&#39;informations, voir [Filtrer les éléments dans une liste améliorée](#filter-items-in-an-enhanced-list).
1. (Facultatif) Regroupez les éléments de la liste. Pour plus d&#39;informations, consultez la section [Regrouper des éléments dans une liste améliorée](#group-items-in-an-enhanced-list) dans cet article.

   Les modifications apportées aux vues sont enregistrées automatiquement. La prochaine fois que vous appliquerez cette vue, les paramètres de colonne et de filtre resteront tels que vous les avez définis.

### Partager une vue

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

Dans la liste déroulante **Vues**, vous pouvez voir les vues organisées en trois sections :

* **Vues du système** : vues que l&#39;administrateur système vous a affectées. Vous ne pouvez pas partager de vues système.
* **Vues partagées** : vues qui ont été partagées avec vous par d&#39;autres utilisateurs.
* **Mes vues** : vues que vous avez créées et que vous pouvez partager avec d&#39;autres utilisateurs. Vous pouvez partager des vues avec d’autres utilisateurs, équipes ou groupes.

Lorsque vous partagez une vue, tous les éléments de vue (colonnes, filtres et regroupements) sont inclus.

<span class="preview">Vous pouvez également créer des sections personnalisées. Pour plus d’informations, consultez la section [Créer des sections personnalisées pour les vues](#create-custom-sections-for-views) de cet article.</span>

Pour partager une vue :

1. Dans la liste déroulante **Vues**, passez la souris sur la vue dans **Mes vues** que vous souhaitez partager, cliquez sur le menu **Plus** ![Plus](assets/more-icon.png), puis cliquez sur **Partager**.
1. Dans la boîte de dialogue Partager, saisissez les noms des utilisateurs, des équipes, des groupes, des sociétés ou des fonctions avec lesquels vous souhaitez partager la vue, puis sélectionnez-les dans la liste lorsqu’ils apparaissent.

   Vous pouvez accorder les autorisations suivantes aux destinataires :

   * **Affichage** : les utilisateurs peuvent appliquer l&#39;affichage à la liste, mais ne peuvent pas le partager.

     Lorsque les utilisateurs disposant d’un accès en lecture seule mettent à jour la vue, ces modifications sont enregistrées dans leurs préférences personnelles. Un point bleu sur le nom de la vue (dans les **Vues partagées** de l&#39;utilisateur) indique que des mises à jour personnelles sont appliquées à la vue.

   * **Gérer** : les utilisateurs peuvent renommer, partager ou supprimer la vue, et modifier ses éléments.

     Lorsque les utilisateurs disposant d&#39;un accès de niveau Gérer apportent des modifications à la vue, tous les utilisateurs qui ont la vue partagée avec eux verront ces mises à jour lorsque la vue sera appliquée à la liste.

1. Cliquez sur **Enregistrer**.

   Si vous partagez une vue avec un utilisateur et que vous supprimez ensuite cet accès, la vue est supprimée des **vues partagées** de l&#39;utilisateur. Si la vue partagée est appliquée à la liste lorsque l’accès de l’utilisateur est supprimé, la vue système par défaut est appliquée.

### Copier une vue

En fonction de l&#39;environnement utilisé pour copier une vue, effectuez l&#39;une des actions suivantes, décrites dans les deux sections suivantes.

#### Copie d’une vue dans l’environnement de production

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

Lorsqu’une vue est partagée avec vous et que vous n’avez pas l’autorisation de la modifier, vous pouvez la copier et l’enregistrer sous un nouveau nom. Vous devez d&#39;abord apporter des modifications à la vue avant de pouvoir la copier.

1. Dans la liste déroulante Vues, pointez sur la vue dans **Vues partagées** dont vous avez modifié les paramètres et que vous souhaitez copier, cliquez sur le menu **Plus** ![Plus](assets/more-icon.png), puis sur **Copier avec des préférences**.

   Une nouvelle vue est créée automatiquement. Le nom de la vue copiée suit le modèle `Original view name (copy)` et s’affiche dans la section **Mes vues** des vues.

   Vous êtes le propriétaire de cette vue et vous pouvez la renommer, la modifier, la partager ou la supprimer. Si le propriétaire de la vue d’origine supprime votre accès partagé à cette vue, vous avez toujours accès à la vue que vous avez créée en copiant la vue d’origine partagée.

   >[!NOTE]
   >
   >L&#39;option **Copier avec des préférences** n&#39;est disponible que lorsque vous avez apporté des modifications à une vue qui a été partagée avec vous.

<div class="preview">

#### Copie d’une vue dans l’environnement Aperçu

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

Il existe deux manières de copier une vue :

* Copiez une vue avec ses paramètres d’origine. Cette option de copie est disponible pour les vues que vous gérez, dans la section **Mes vues**, ainsi que pour les vues que vous n&#39;êtes pas autorisé à modifier, telles que les vues système et les vues partagées avec vous.

  Cette option supprime tous les paramètres que vous avez modifiés dans la vue et copie les paramètres d’origine.

* Copiez une vue que vous avez modifiée. Cette option de copie est disponible pour les vues que vous n&#39;êtes pas autorisé à modifier, telles que les vues système et les vues partagées avec vous.

  Cette option copie toutes les modifications que vous avez apportées aux paramètres d’affichage.

Pour copier une vue avec ses paramètres d&#39;origine :

1. Dans la liste déroulante Vues, pointez sur la vue dans **Vues du système**, **Vues partagées** ou **Mes vues** que vous souhaitez copier, cliquez sur le menu **Plus** ![Plus](assets/more-icon.png), puis cliquez sur **Copier**.

   Une nouvelle vue est créée automatiquement. Le nom de la vue copiée suit le modèle `Original view name (copy)` et s’affiche dans la section **Mes vues** des vues.

   Vous êtes le propriétaire de cette vue et vous pouvez la renommer, la modifier, la partager ou la supprimer. Si la vue d’origine a été partagée avec vous et que son propriétaire supprime votre accès partagé à cette vue, vous avez toujours accès à la vue que vous avez créée en copiant la vue d’origine.

   >[!NOTE]
   >
   >L’option **Copier** est disponible dans toutes les vues.

Pour copier une vue avec vos modifications :

1. Dans la liste déroulante Vues, pointez sur la vue dans **Vues du système** ou **Vues partagées** dont vous avez modifié les paramètres et que vous souhaitez copier, cliquez sur le menu **Plus** ![Plus](assets/more-icon.png), puis cliquez sur **Copier avec mes modifications**.

   Une nouvelle vue est créée automatiquement. Le nom de la vue copiée suit le modèle `Original view name (copy)` et s’affiche dans la section **Mes vues** des vues.

   Vous êtes le propriétaire de cette vue et vous pouvez la renommer, la modifier, la partager ou la supprimer. Si le propriétaire de la vue d’origine supprime votre accès partagé à cette vue, vous avez toujours accès à la vue que vous avez créée en copiant la vue d’origine.

   >[!NOTE]
   >
   >L&#39;option **Copier avec mes modifications** n&#39;est disponible que lorsque vous avez apporté des modifications à une vue système ou une vue partagée avec vous.

</div>

<!--
Old info - replaced - Dec 3, 2026: 
### Copy a view

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

When a view is shared with you to which you do not have permission to edit, you can copy the view and save it with a new name. You must first make changes to the view before you can copy it.

1. In the Views dropdown, hover over the view in **Shared Views** that you modified the settings of and which want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy with preferences** .

   A new view is created automatically. The name of the copied view follows the following pattern: `Original view name (copy)`and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the owner of the original view removes your shared access to that view, you still have access to the view that you created by copying the shared original.

   >[!NOTE]
   >
   >The **Copy with preferences**  option is only available when you have made changes to a view that was shared with you.
-->


### Réinitialisation d’une vue

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

Lorsqu’une vue est partagée avec vous et que vous n’avez pas l’autorisation de la modifier et que vous la mettez à jour, vous pouvez la réinitialiser à la vue d’origine.

1. Dans la liste déroulante **Vues**, passez le curseur sur la vue dans **Vues partagées** que vous souhaitez réinitialiser, cliquez sur le menu **Plus** ![Plus](assets/more-icon.png), puis cliquez sur **Réinitialiser aux valeurs par défaut**.

   Les éléments d’affichage (colonnes, filtres et regroupements) sont réinitialisés à leurs paramètres d’origine qui ont été partagés avec vous.

   >[!NOTE]
   >
   >L&#39;option **Réinitialiser aux valeurs par défaut** n&#39;est disponible que lorsque vous avez apporté des modifications à une vue partagée avec vous.

   ![Copier et réinitialiser des options d&#39;affichage](assets/glist-copy-view-shared-with-you.png)

### Appliquer une mise en forme conditionnelle dans une vue

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

La mise en forme conditionnelle permet de mettre en évidence des informations importantes dans la vue en fonction de critères communs.

1. Cliquez sur l’icône **Formater les cellules** ![Formater les cellules](assets/format-cells-icon.png). La zone **Format** s&#39;ouvre.

1. Cliquez sur **Ajouter une condition**.
1. Dans la ligne **If**, sélectionnez un champ, choisissez une valeur de champ et ajoutez un modificateur. Les modificateurs changent en fonction du type de champ choisi.

   >[!TIP]
   >
   >Seuls les champs visibles dans la liste améliorée sont disponibles pour la mise en forme conditionnelle.

1. (Facultatif) Au lieu d’ajouter une valeur de champ, cliquez sur l’icône **Comparer à un autre champ** ![Comparer à un autre champ](assets/compare-to-another-field-icon.png) et sélectionnez un champ dont vous souhaitez comparer la valeur à celle du champ sélectionné. Par exemple, vous pouvez comparer les champs Objet et Description sur les éléments de requête.

   >[!TIP]
   >
   >Seuls les champs visibles dans la vue Liste sont disponibles pour la mise en forme conditionnelle. Les champs comparés doivent être du même type.

1. (Facultatif) Cliquez sur **Ajouter une condition** dans la ligne **If** pour ajouter d’autres conditions à la même règle.

   >[!TIP]
   >
   >Vous pouvez ajouter jusqu’à 10 conditions dans une règle de conditionnement et vous pouvez avoir jusqu’à 20 règles pour un champ.

1. Cliquez sur le connecteur **Or** entre les conditions pour passer à **And** et indiquer que plusieurs conditions doivent être remplies en même temps. **Ou** est le connecteur par défaut.
1. Dans la ligne **Format**, sélectionnez un champ pour indiquer la colonne qui sera formatée.
1. (Facultatif) Cliquez sur l’icône **cercle de couleur** ![icône de format de couleur](assets/color-format-icon.png) à côté du champ sélectionné, pour le développer et choisir une autre couleur dans la zone **Remplissage de cellule** pour modifier la couleur de l’arrière-plan dans une cellule ou sélectionnez une couleur dans la zone **Couleur du texte** pour modifier la couleur du texte dans une cellule.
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

### Filtrer les éléments dans une liste améliorée

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

Les filtres vous aident à réduire la quantité d’informations que vous affichez dans la liste.

1. Cliquez sur **Filtrer** au-dessus de la liste.
1. Dans la zone Filtre, cliquez sur **Ajouter une condition**.
1. Sélectionnez un champ en fonction duquel effectuer le filtrage.
1. Sélectionnez un modificateur de filtre, tel que « Est l’un des », « N’est aucun des », « Est avant » ou « Est après ». Les options des modificateurs sont différentes selon le type de champ en fonction duquel vous effectuez le filtrage.

   <!--

   >[!TIP]
   >
   >   <span class="preview">When you filter by date, you can apply relative dates to make the filter more flexible. The results update every time the view loads without having to modify the filter. Choose from the following relative dates: </span>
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

1. Sélectionnez la ou les valeurs du champ. Selon le type de champ en fonction duquel vous effectuez le filtrage, vous pouvez être invité à sélectionner l’élément dans une liste, à le rechercher ou à utiliser un calendrier pour sélectionner une période.

   ![Filtrer dans les listes améliorées](assets/glist-filter-with-options.png)

   Le filtre est automatiquement appliqué à la liste.

   >[!TIP]
   >
   >Pour appliquer un filtre personnalisé, sélectionnez l’une des options suivantes pour une valeur de champ :
   >
   >* **Me (utilisateur connecté)** pour faire référence à l&#39;utilisateur connecté dans des champs faisant référence à des utilisateurs.
   >
   >* **Mes équipes** ou **Mon équipe interne** pour faire référence à vos équipes dans les champs faisant référence aux équipes.
   >
   >* **Mes groupes** ou **Mon groupe principal** pour faire référence à vos groupes dans les champs faisant référence à des groupes.
   >
   >* **Ma société** pour faire référence à votre société dans les champs qui font référence à des sociétés.
   > 
   >* **Mes rôles** ou **Mon rôle principal** pour faire référence à vos fonctions dans les champs faisant référence à des rôles.

1. Cliquez sur **Ajouter une condition** pour ajouter une autre condition au filtre.

   Vous pouvez joindre plusieurs filtres à l’aide d’un connecteur ET ou OU.

1. Lorsque le filtre est appliqué, vous pouvez ouvrir à nouveau les options **Filtrer** pour modifier les options de filtre ou effacer tous les filtres.

   Un indicateur s’affiche sur le bouton **Filtrer** lorsqu’un filtre est appliqué à la liste.

   ![Indicateur de filtre appliqué](assets/glist-filter-applied-indicator.png)

### Regrouper les éléments dans une liste améliorée

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

Les regroupements séparent les objets de la liste en zones selon des critères spécifiques.

Workfront fournit un nombre limité de regroupements prédéfinis que vous ne pouvez pas modifier.

1. Cliquez sur **Regroupement** au-dessus de la liste.
1. Select un regroupement pour organiser votre liste.

   ![Select un regroupement](assets/glist-grouping-choose-a-group-by.png)

1. Cliquez sur **Réduire tout** pour afficher la liste avec tous les regroupements réduits. L&#39;option par défaut consiste à afficher la liste avec tous les regroupements développés.<!--Delete this line at January release-->
1. Lorsque le regroupement est appliqué, vous pouvez ouvrir à nouveau les options Regroupement pour réduire ou développer tous les regroupements à la fois, modifier le regroupement pour les regrouper selon un autre champ ou effacer tous les regroupements.

   ![Regroupement dans des listes améliorées](assets/glist-group-by-due-date-priorities.png)<!--Swap this out at January release to not show the collapse all button-->

   Un indicateur apparaît sur le bouton **Regroupement** lorsqu&#39;un regroupement est appliqué à la liste.

   ![Indicateur de regroupement appliqué](assets/glist-grouping-applied-indicator.png)

   <span class="preview">Pour réduire ou développer tous les regroupements de la liste, cliquez sur la flèche en regard du premier en-tête de colonne.</span>

   <span class="preview">![Réduire tous les regroupements](assets/collapse-expand-all-groupings.png)</span>

### Tri dans une liste améliorée

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

Pour trier des colonnes individuelles :

1. Pointez sur la colonne, puis cliquez sur la flèche vers le bas et sélectionnez **Trier**.

   Une icône en regard d’un nom de colonne indique que la liste est triée en fonction des valeurs de cette colonne et du sens du tri.

   >[!NOTE]
   >
   >Selon la liste, certaines colonnes peuvent ne pas être triables.

   ![Trier par colonne](assets/glist-sort-by-column.png)

1. (Facultatif) Pour trier votre travail au sein d’un regroupement, cliquez sur **Regroupement**, accédez à la ligne du regroupement appliqué, cliquez sur la liste déroulante de tri et sélectionnez un ordre croissant ou décroissant.

   ![Trier dans un regroupement](assets/sort-in-groups.png)

   >[!TIP]
   >
   >L’ordre de tri diffère en fonction du type de champ que vous triez.

## Recherche dans une liste améliorée

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

1. Saisissez un mot-clé à utiliser pour la recherche dans la zone **Rechercher** dans le coin supérieur droit de la liste.

   Dans l’environnement de production, les résultats sont mis en surbrillance dans la liste au fur et à mesure que vous tapez.

   <span class="preview">Dans l&#39;environnement Aperçu, la liste est filtrée pour n&#39;afficher que les éléments qui correspondent aux critères de recherche. Le nombre total d&#39;enregistrements à gauche de la zone de recherche rapide est remplacé par le nombre d&#39;éléments trouvés.</span>

   ![Terme de recherche mis en surbrillance](assets/glist-search-highlighted.png)

   >[!NOTE]
   >
   >La recherche examine toutes les colonnes de tous les éléments de liste. Si la liste est longue, la recherche inclut des éléments que vous devrez peut-être faire défiler pour les voir. Lorsque la liste est filtrée, la recherche ne recherche que ce qui est actuellement affiché.

## Exporter une liste améliorée

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

Vous pouvez exporter certaines informations d’une liste améliorée vers un fichier .CSV ou Excel.

1. Dans une liste améliorée, cliquez sur **Exporter** dans le coin supérieur droit de la page.
1. Sélectionnez l’une des options suivantes :

   * CSV
   * XLSX
1. Recherchez un emplacement où enregistrer le fichier, puis enregistrez-le.

<div class="preview">

## Création de sections personnalisées pour les vues

>[!NOTE]
>
>Toutes les listes améliorées ne comportent pas tous les éléments décrits dans cette section.

Outre les sections par défaut qui organisent les vues de liste, vous pouvez ajouter des sections personnalisées.

1. (Facultatif) Depuis une vue que vous avez créée ou qui est partagée avec vous, passez la souris sur le nom de la vue, puis cliquez sur le menu **Plus** ![Menu Plus](assets/more-icon.png) > **Déplacer vers la section** > choisir une section pour déplacer la vue vers une autre section

   Ou

   Cliquez sur **Nouvelle section** pour créer une section.

   La boîte **Nouvelle section** s&#39;ouvre.
1. (Conditionnel) Dans la zone **Nouvelle section**, ajoutez un nom pour la section, puis cliquez sur **Créer**.


   La vue que vous avez sélectionnée est placée sous la nouvelle section. Vous pouvez déplacer des vues entre des sections à tout moment.
   Les sections créées ne sont visibles que par vous. Les autres utilisateurs peuvent créer leurs propres sections.

1. (Facultatif) Pointez sur le nom d’une section, cliquez sur le menu **Plus** ![Plus](assets/more-icon.png), puis cliquez sur **Renommer** pour renommer une section.

</div>



