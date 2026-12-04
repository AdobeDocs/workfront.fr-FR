---
product-area: Canvas Dashboards
navigation-topic: report-types
title: Créer un rapport de graphique dans un tableau de bord de zones de travail
description: Vous pouvez ajouter à un tableau de bord de la zone de travail un rapport sous forme de graphique qui affiche vos données sous la forme d’un graphique à barres, à colonnes, en courbes ou en secteurs.
author: Courtney
feature: Reports and Dashboards
exl-id: 4262cae8-602f-416d-94b9-409eb9d6241c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/9ZMHrzOvdpkdnbBapJ65HFLutu0lfYmSOCamto-AU0c
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 67b9e51f20f9f585ff259c68977b45d4bb1e1305
workflow-type: tm+mt
source-wordcount: '1957'
ht-degree: 7%
---
# Créer un rapport de graphique dans un tableau de bord de zones de travail

{{highlighted-preview}}

>[!IMPORTANT]
>
>La fonctionnalité Tableaux de bord de la zone de travail est actuellement disponible uniquement pour les utilisateurs participant à l’étape bêta. Il se peut que certaines parties de la fonction ne soient pas terminées ou ne fonctionnent pas comme prévu à cette étape. Veuillez soumettre tout commentaire concernant votre expérience en suivant les instructions de la section [Fournir des commentaires](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback) de l’article de présentation de la version Beta des tableaux de bord de la zone de travail.<br>
>Si vous avez des commentaires concernant un bug ou un problème technique éventuel, envoyez un ticket à l’assistance Workfront. Pour plus d&#39;informations, voir [Contacter le service clientèle](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md).<br>


Vous pouvez créer et ajouter un rapport sous forme de graphique à un tableau de bord Zone de travail pour visualiser vos données sous la forme d’un graphique à barres, à colonnes, en courbes ou en secteurs.

![Rapport de graphique](assets/chart-report-main.png)

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Package Adobe Workfront</p></td> 
   <td> 
<p>Tous </p> 
   </td> 
<tr> 
 <tr> 
   <td role="rowheader"><p>Licence Adobe Workfront</p></td> 
   <td> 
<p>Standard</p> 
<p>Plan</p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Configurations des niveaux d’accès</p></td> 
   <td><p>Accès en modification aux rapports, aux tableaux de bord et aux calendriers</p>
  </td> 
  </tr>  
</tbody> 
</table>

Pour plus d’informations sur le contenu de ce tableau, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).
+++

## Conditions préalables

Vous devez créer un tableau de bord avant de pouvoir créer un rapport de graphique. Pour plus d&#39;informations, voir [Créer un tableau de bord de zone de travail](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md).

## Créer un rapport de graphique dans un tableau de bord de zones de travail

De nombreuses options de configuration sont disponibles pour créer un rapport de graphique. Dans cette section, nous vous guiderons à travers le processus général de création d’un rapport.

{{step1-to-dashboards}}

1. Dans le panneau de gauche, cliquez sur **Tableaux de bord de la zone de travail**, puis cliquez sur le nom du tableau de bord auquel vous souhaitez ajouter le rapport.

1. Cliquez sur **Ajouter un rapport** dans le coin supérieur droit de la page.

1. Dans la zone **Ajouter un rapport**, sélectionnez **Créer un rapport**.

1. Sur le côté gauche, sélectionnez **Graphique**.

1. Dans le coin supérieur droit, cliquez sur **Créer un rapport**.

1. (Facultatif) Suivez les étapes ci-dessous pour configurer la section **Détails** :

   1. Saisissez un rapport **Nom**.

   1. Saisissez une **Description** de rapport.

   1. Si vous le souhaitez, décochez la case **Afficher la série supplémentaire comme « Autre »**.

      >[!NOTE]
      >
      >Vous pouvez afficher un nombre maximal de 60 séries dans un graphique. Lorsque cette case est cochée, toute série au-dessus de la limite est consolidée dans un regroupement **Autre** dans le graphique.

   1. (Facultatif) Dans le champ **Exécuter ce rapport avec les droits d&#39;accès de**, commencez à saisir le nom de l&#39;utilisateur dont vous souhaitez que le rapport utilise les autorisations, puis sélectionnez l&#39;utilisateur lorsqu&#39;il apparaît dans la liste. Lorsque vous configurez un rapport pour qu’il s’exécute en tant qu’autre utilisateur, toutes les visionneuses du tableau de bord voient les mêmes données, quel que soit leur propre niveau d’accès. Si vous ne sélectionnez pas d’utilisateur, chaque visionneuse voit les données en fonction de ses propres autorisations.

      >[!IMPORTANT]
      >
      >Si l’utilisateur sélectionné est désactivé ou perd l’accès aux espaces de travail ou aux types d’enregistrements appropriés, le rapport peut afficher des données incomplètes ou dont le rendu échoue.


1. Choisissez le type de graphique à créer :
   * [Graphique à barres, en colonnes ou en courbes](#bar-column-or-line-chart)
   * [Graphique en secteurs](#pie-chart)

### Graphique à barres, en colonnes ou en courbes

>[!NOTE]
>
>Il peut y avoir d’autres champs en fonction du type de champ que vous sélectionnez. Les options décrites ci-dessous sont standard pour tous les types de champ.


1. Dans le panneau de gauche, cliquez sur l’icône **Créer un graphique** ![Créer un graphique](assets/build-chart-icon.png).

1. Dans la liste déroulante **Type de graphique**, sélectionnez **Barre**, **Colonne** ou **Ligne**.
1. Dans le deuxième menu déroulant, sélectionnez le type de barre, de colonne ou de ligne :
   * **Simple**
   * **Série multiple**
   * **Empilé**

1. Dans la section **Axe inférieur (X)**, sélectionnez le champ **Mettre à jour**, puis recherchez et sélectionnez le champ contenant les données qui seront résumées dans le graphique.
1. Dans la liste déroulante **Type d’agrégation**, sélectionnez la manière dont les données sont cumulées pour produire la sortie du graphique.
1. (Facultatif) Ajoutez un libellé d’axe dans l’espace fourni.
1. (Facultatif) Activez/désactivez le bouton (bascule) **Masquer l’axe**.
1. (Facultatif) Saisissez une **valeur de ligne de référence** pour définir une cible ou un seuil sur le graphique.
1. Choisissez un **type de ligne** dans le menu déroulant.
1. Select le bouton **Mettre à jour le champ** sous la deuxième section, puis recherchez et sélectionnez le deuxième champ à afficher dans le graphique.


### Graphique en secteurs

>[!NOTE]
>
>Il peut y avoir d’autres champs en fonction du type de champ que vous sélectionnez. Les options décrites ci-dessous sont standard pour tous les types de champ.


1. Dans le panneau de gauche, cliquez sur l’icône **Créer un graphique** ![Créer un graphique](assets/build-chart-icon.png).

1. Dans la liste déroulante **Type de graphique**, sélectionnez **Barre**.
1. Dans la section **Mesure**, sélectionnez le champ **Mettre à jour**, puis recherchez et sélectionnez le champ qui contient les données qui seront résumées dans le graphique.
1. Dans la liste déroulante **Type d’agrégation**, sélectionnez la manière dont les données sont cumulées pour produire la sortie du graphique.
1. Dans la section **Segment**, sélectionnez le champ **Mettre à jour**, puis recherchez et sélectionnez le champ contenant les segments à afficher dans le graphique en secteurs.
1. (Facultatif) Dans la section **Secteur**, activez l’option **Afficher les libellés de segment** pour afficher les libellés de segment.
1. (Facultatif) Activez **Afficher le total** pour afficher le total au milieu du graphique. Lorsque cette option est activée, il existe d’autres options pour afficher un libellé central et choisir le format de la valeur.

>[!NOTE]
>
>Les types d&#39;agrégation se présentent comme suit :
>
>* Compter les types d’agrégation : la valeur centrale affichée est le nombre de tous les segments du graphique.
>* Types d’agrégation des sommes : la valeur centrale affichée est le total agrégé de la valeur numérique ou monétaire.
>* Types d’agrégation Moyenne, Max et Min : la valeur centrale affiche la valeur moyenne, maximale ou minimale en conséquence.

1. (Facultatif) Dans la section Légende, activez l’option **Afficher la légende** pour afficher la légende du graphique.

1. (Facultatif) Choisissez une **position de légende** dans le menu déroulant.

## Configurer des paramètres de rapport de graphique supplémentaires

### Filtres

Dans le panneau de gauche, cliquez sur l’icône **Filtrer** ![Icône Filtrer](assets/filter-icon.png), puis configurez les conditions qui déterminent les données à afficher.

Pour plus d&#39;informations, voir [Filtrer un rapport dans un tableau de bord Zone de travail](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md).

### Paramètres d’exploration

Suivez les étapes ci-dessous pour configurer la section **Paramètres de colonne d&#39;exploration** :

1. Dans le panneau de gauche, cliquez sur l’icône **Colonnes d’analyse** ![Colonnes d’analyse](assets/drilldown-column.png). Les champs de votre graphique s’affichent automatiquement sous forme de colonnes dans la section de prévisualisation à droite.

1. (Facultatif) Pour mettre à jour l’une des configurations de colonne existantes, sélectionnez la colonne à mettre à jour dans la section **Colonnes actives** , puis mettez à jour les informations souhaitées (par exemple le libellé, le statut lié et les conditions).

1. Cliquez sur **Ajouter une colonne**, puis sélectionnez le champ à afficher en tant que colonne dans le tableau. Répétez ce processus pour chaque colonne à ajouter.

1. <span class="preview">Configurer les options de tri par défaut :</span>

   1. <span class="preview">Pour activer le tri pour une colonne, dans l&#39;onglet **Colonnes**, cliquez sur l&#39;icône **Trier** ![Icône Trier](assets/add-sort-icon.png).</span>
   1. <span class="preview">Pour définir l&#39;ordre croissant ou décroissant comme valeur par défaut, cliquez sur l&#39;onglet **Tri** en haut de la page, puis sur l&#39;icône de tri **Ascendant** ![Ascendant](assets/ascending-icon.png) ou **Descendant** ![Icône de tri](assets/descending-icon.png) en regard de la colonne souhaitée. La prévisualisation du tableau est mise à jour pour refléter le nouvel ordre de tri.</span>
   1. <span class="preview">Pour ne plus pouvoir trier selon une colonne, cliquez sur l&#39;onglet **Trier** en haut de la page, puis cliquez sur l&#39;icône **Supprimer** ![Ascendant](assets/delete.png) en regard de la colonne souhaitée. La prévisualisation du tableau est mise à jour pour refléter le nouvel ordre de tri.</span>

### Paramètres du groupe d&#39;analyse

1. Dans le panneau de gauche, cliquez sur l’icône **Paramètres du groupe d’analyse** ![Paramètres du groupe](assets/drilldown-group-icon.png), puis ajoutez des regroupements pour le tableau d’analyse.

1. <span class="preview">(Facultatif) Pour regrouper un champ de date selon une période spécifique, cliquez sur **Regrouper par** et sélectionnez l’option souhaitée.</span>

   Pour plus d&#39;informations, consultez la section [Configurer des regroupements d&#39;exploration vers le bas dans les rapports de graphique et d&#39;indicateurs clés de performance](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md#configure-drilldown-groupings-in-chart-and-kpi-reports) dans [Regrouper les données de rapport dans un tableau de bord Zone de travail](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md).

1. Cliquez sur **Enregistrer** pour créer le rapport et l’ajouter au tableau de bord.

## Création d’un exemple de rapport de graphique

Dans cette section, nous allons passer en revue les étapes pour créer un graphique à colonnes qui affiche les tâches en retard par propriétaire de projet.

{{step1-to-dashboards}}

1. Dans le panneau de gauche, cliquez sur **Tableaux de bord de la zone de travail**, puis cliquez sur le nom du tableau de bord auquel vous souhaitez ajouter le rapport.

1. Cliquez sur **Ajouter un rapport** dans le coin supérieur droit de la page.

1. Dans la zone **Ajouter un rapport**, sélectionnez **Créer un rapport**.

1. Sur le côté gauche, sélectionnez **Graphique**.

1. Dans le coin supérieur droit, cliquez sur **Créer un rapport**.

1. Suivez les étapes ci-dessous pour configurer la section **Détails** :

   1. Saisissez un rapport **Nom** (par exemple *Tâches en retard par le propriétaire du projet*).

   1. Saisissez une **Description** de rapport.

1. Suivez les étapes ci-dessous pour configurer la section **Créer un graphique** :

   1. Dans le panneau de gauche, cliquez sur l’icône **Créer un graphique**.

   1. Dans la liste déroulante **Type de graphique**, sélectionnez **Colonne**.

   1. Dans la liste déroulante **Type de colonne**, sélectionnez **Simple**.

   1. Select le bouton **Mettre à jour le champ** sous la section **Axe inférieur (X)**, puis recherchez et sélectionnez le champ **Tâche** > **Projet** > **Propriétaire** > **Nom**.

      ![Mettre à jour le champ](assets/bottom-x-axis.png)

   1. Cliquez sur le bouton **Champ Select** sous la section **Axe de gauche (Y)**, puis recherchez et sélectionnez le champ **Tâche** > **Nom**.

   1. Dans le menu déroulant **Type d’agrégation**, sélectionnez **Comptage**.

      ![Champ de type agrégation](assets/left-y-axis.png)

1. Suivez les étapes ci-dessous pour configurer la section **Filtre** :

   1. Dans le panneau de gauche, cliquez sur l’icône **Filtrer**.

   1. Select **Modifier le filtre**.

   1. Cliquez sur **Ajouter une condition**.

   1. Cliquez dans la zone de condition vide, puis sélectionnez **Choisir un champ**.

   1. Select du champ **Pourcentage d&#39;achèvement**.

   1. Dans la liste déroulante **Opérateurs**, sélectionnez **Moins de**, puis saisissez *100* dans le champ évaluateur.

   1. Cliquez sur **Ajouter une condition**, puis sur **Choisir un champ**.

   1. Select le champ **Date d&#39;achèvement prévue**.

   1. Dans la liste déroulante **Opérateurs**, sélectionnez **Moins que**.

   1. Activer/désactiver **Définir la date relative** sur **ON**.

   1. Saisissez *$$TODAY* dans le champ évaluateur.

      Pour plus d’informations, voir [Variables de filtre de caractères génériques basées sur la date](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#date-based-wildcard-filter-variables) dans [Référence de filtre de rapport pour les tableaux de bord de la zone de travail](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md).

      ![Champ Évaluateur](assets/add-condition.png)

1. Suivez les étapes ci-dessous pour configurer la section **Paramètres de colonne d&#39;exploration** :

   1. Dans le panneau de gauche, cliquez sur l’icône **Colonnes d’analyse** ![Colonnes d’analyse](assets/drilldown-column.png). Les champs de votre graphique s’affichent automatiquement sous forme de colonnes dans la section de prévisualisation à droite.

   1. Cliquez sur **Ajouter une colonne**, puis sélectionnez le champ **Affecté à** > **Nom**.

   1. Cliquez sur **Ajouter une colonne**, puis sélectionnez le champ **Date de début prévue**.

   1. Cliquez sur **Ajouter une colonne**, puis sélectionnez le champ **Date d&#39;achèvement prévue**.

   1. Cliquez sur **Ajouter une colonne**, puis sélectionnez le champ **Date de la dernière mise à jour**.

   1. (Facultatif) Pour afficher l’heure de mise à jour, sélectionnez l’option **Date de la dernière mise à jour** dans le champ **Colonnes actuelles**, puis sélectionnez une option de valeur d’heure dans le menu déroulant **Format de date**.

1. Suivez les étapes ci-dessous pour configurer la section **Paramètres du groupe d&#39;analyse** :

   1. Dans le panneau de gauche, cliquez sur l’icône **Paramètres du groupe** ![Paramètres du groupe](assets/drilldown-group-icon.png).

   1. Cliquez sur le bouton **Ajouter un regroupement**, puis sélectionnez le champ **Projet** > **Nom**.

1. Cliquez sur **Enregistrer** pour créer le rapport et l’ajouter au tableau de bord.

## Remarques concernant la création d’un rapport de graphique

### Rapports avec des données financières

Les utilisateurs disposant d’un accès en affichage ou en modification aux données financières dans leur niveau d’accès verront toujours les données financières dans les visualisations du tableau de bord de la zone de travail, même si l’autorisation Afficher les données financières est supprimée au niveau de la tâche ou du projet.

* Les personnes ne disposant pas de droits d’accès aux données financières ne verront pas les données financières dans les rapports.
* Les personnes qui ne voient pas les données financières sont limitées aux documents qu’elles sont déjà autorisées à consulter (projets, tâches, problèmes, etc.). Elles ne verront pas les valeurs financières des documents auxquels elles ne peuvent pas accéder.
* Les personnes à l’origine des rapports doivent faire preuve de prudence lors de l’inclusion de données financières dans les tableaux de bord et bien vérifier avec qui elles partagent les tableaux de bord afin d’éviter tout accès involontaire.

Il s’agit d’une limite connue et nous prévoyons d’y remédier à l’avenir.

### Utilisation du sélecteur de champ

La liste déroulante **Sections** de la section **Créer un graphique** est conçue pour limiter les choix dans un sélecteur de champ afin de faciliter la recherche d&#39;un objet lors de la création d&#39;un rapport de tableau. Pour commencer, sélectionnez un objet d’entité de base.

* **Toutes les sections** : tous les types d&#39;objets dans Workfront et Workfront Planning.
* **Objets Workfront** : objets Workfront natifs.
* **Types d’enregistrements Planning** : types d’enregistrements personnalisés définis dans Workfront Planning.

![Liste déroulante Sections](assets/sections-dropdown.png)

Une fois l’objet d’entité de base sélectionné, la liste déroulante **Sections** est mise à jour avec les options de type de champ applicables parmi lesquelles choisir.

* **Toutes les sections** : champs natifs, champs personnalisés et objets associés.
* **Tous les champs** : champs natifs et personnalisés (excluant les relations).
* **Champs personnalisés** : champs définis par le client sur un formulaire personnalisé ou un enregistrement Planning.
* **Champs Workfront** : champs natifs uniquement.
* **Relations** : enregistrements connectés.

![Sélection d&#39;objets à signaler](assets/reportable-objects-selection.png)

### Référencer des objets enfants

Certaines relations parent-enfant sont disponibles pour les colonnes, les filtres et les regroupements. Pour plus d’informations, consultez la section [Référencer des objets enfants](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#referencing-children-objects) dans la référence [Filtre de rapport pour les tableaux de bord de la zone de travail](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md).
