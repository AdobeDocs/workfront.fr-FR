---
product-area: Canvas Dashboards
navigation-topic: report-types
title: Créer un rapport de KPI dans un tableau de bord de zones de travail
description: Un rapport sur les indicateurs de performance clés qui affiche de manière bien visible un indicateur de performance clé agrégé unique peut être ajouté à un tableau de bord de zone de travail.
author: Courtney
feature: Reports and Dashboards
exl-id: e1c68ac3-112e-4f9e-b644-f44bb0778b92
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/5tFfjJfCZzD-xA4YgFpz9V3jIVG2etiYJ-KAwPLI-Sk
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 94d3b68729b0fec6c53a30a478a9177f5f813a3e
workflow-type: tm+mt
source-wordcount: '1425'
ht-degree: 10%
---
# Créer un rapport de KPI dans un tableau de bord de zones de travail

{{highlighted-preview}}

>[!IMPORTANT]
>
>La fonctionnalité Tableaux de bord de la zone de travail est actuellement disponible uniquement pour les utilisateurs participant à l’étape bêta. Il se peut que certaines parties de la fonction ne soient pas terminées ou ne fonctionnent pas comme prévu à cette étape. Veuillez soumettre tout commentaire concernant votre expérience en suivant les instructions de la section [Fournir des commentaires](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback) de l’article de présentation de la version Beta des tableaux de bord de la zone de travail.<br>
>Si vous avez des commentaires concernant un bug ou un problème technique éventuel, envoyez un ticket à l’assistance Workfront. Pour plus d&#39;informations, voir [Contacter le service clientèle](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md).<br>


Vous pouvez créer et ajouter un rapport sur les indicateurs de performance clés à un tableau de bord de la zone de travail, qui représente visuellement les données de vos indicateurs clés de performance sous la forme d’un nombre, que vous pouvez ensuite utiliser pour voir comment se portent vos projets et vos équipes.

![Exemple de rapport sur les indicateurs de performance clés](assets/kpi-example-main.png)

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

Vous devez créer un tableau de bord avant de pouvoir créer un rapport sur les indicateurs de performance clés. Pour plus d&#39;informations, voir [Créer un tableau de bord de zone de travail](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md).

## Créer un rapport de KPI dans un tableau de bord de zones de travail

De nombreuses options de configuration sont disponibles pour créer un rapport sur les indicateurs de performance clés. Dans cette section, nous vous guiderons à travers le processus général de création d’un rapport.

{{step1-to-dashboards}}

1. Dans le panneau de gauche, cliquez sur **Tableaux de bord de la zone de travail**, puis cliquez sur le nom du tableau de bord auquel vous souhaitez ajouter le rapport.

1. Cliquez sur **Ajouter un rapport** dans le coin supérieur droit de la page.

1. Dans la zone **Ajouter un rapport**, sélectionnez **Créer un rapport**.

1. Sur le côté gauche, sélectionnez **KPI**.

1. Dans le coin supérieur droit, cliquez sur **Créer un rapport**.

1. Suivez les étapes ci-dessous pour configurer la section **Détails** :

   1. Saisissez un rapport **Nom**.
   1. Saisissez une **Description** de rapport.

      >[!NOTE]
      >
      >La description sera utilisée comme légende sous la valeur de l’indicateur de performance clé. Si vous ne saisissez pas de description, une légende est générée pour vous en fonction de l’agrégateur et du type d’agrégation que vous sélectionnez dans les étapes suivantes.

   1. (Facultatif) Dans le champ **Exécuter ce rapport avec les droits d&#39;accès de**, commencez à saisir le nom de l&#39;utilisateur dont vous souhaitez que le rapport utilise les autorisations, puis sélectionnez l&#39;utilisateur lorsqu&#39;il apparaît dans la liste. Lorsque vous configurez un rapport pour qu’il s’exécute en tant qu’autre utilisateur, toutes les visionneuses du tableau de bord voient les mêmes données, quel que soit leur propre niveau d’accès. Si vous ne sélectionnez pas d’utilisateur, chaque visionneuse voit les données en fonction de ses propres autorisations.

      >[!IMPORTANT]
      >
      >Si l’utilisateur sélectionné est désactivé ou perd l’accès aux espaces de travail ou aux types d’enregistrements appropriés, le rapport peut afficher des données incomplètes ou dont le rendu échoue.

1. Suivez les étapes ci-dessous pour configurer la section **Créer l&#39;indicateur de performance clé** :

   1. Dans le panneau de gauche, cliquez sur l’icône **Créer un indicateur de performance clé** ![Créer un indicateur de performance clé](assets/build-kpi-icon.png).

   1. Cliquez sur **Champ Select**, puis spécifiez le champ que vous souhaitez ajouter au rapport.

   1. Dans le menu déroulant **Type d’agrégation**, sélectionnez la manière dont les données sont cumulées pour produire la sortie de KPI. Les options de ce champ varient en fonction du type de champ sélectionné à l’étape précédente.

1. Dans le panneau de gauche, cliquez sur l’icône **Filtrer** ![Icône Filtrer](assets/filter-icon.png), puis configurez les conditions qui déterminent les données à afficher.

   Pour plus d&#39;informations, voir [Filtrer un rapport dans un tableau de bord Zone de travail](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md).

1. Suivez les étapes ci-dessous pour configurer la section **Paramètres de colonne d&#39;exploration** :

   1. Dans le panneau de gauche, cliquez sur l’icône **Colonnes d’analyse** ![Colonnes d’analyse](assets/drilldown-column.png). Les champs de votre graphique s’affichent automatiquement sous forme de colonnes dans la section de prévisualisation à droite.

   1. (Facultatif) Pour mettre à jour l’une des configurations de colonne existantes, sélectionnez la colonne à mettre à jour dans la section **Colonnes actives** , puis mettez à jour les informations souhaitées (par exemple, le libellé, le statut lié et les règles de mise en forme).

   1. Cliquez sur **Ajouter une colonne**, puis sélectionnez le champ à afficher en tant que colonne dans le tableau. Répétez ce processus pour chaque colonne à ajouter.

   1. <span class="preview">Configurer les options de tri par défaut :</span>

      1. <span class="preview">Pour activer le tri pour une colonne, dans l&#39;onglet **Colonnes**, cliquez sur l&#39;icône **Trier** ![Icône Trier](assets/add-sort-icon.png).</span>
      1. <span class="preview">Pour définir l&#39;ordre croissant ou décroissant comme valeur par défaut, cliquez sur l&#39;onglet **Tri** en haut de la page, puis sur l&#39;icône de tri **Ascendant** ![Ascendant](assets/ascending-icon.png) ou **Descendant** ![Icône de tri](assets/descending-icon.png) en regard de la colonne souhaitée. La prévisualisation du tableau est mise à jour pour refléter le nouvel ordre de tri.</span>
      1. <span class="preview">Pour ne plus pouvoir trier selon une colonne, cliquez sur l&#39;onglet **Trier** en haut de la page, puis cliquez sur l&#39;icône **Supprimer** ![Ascendant](assets/delete.png) en regard de la colonne souhaitée. La prévisualisation du tableau est mise à jour pour refléter le nouvel ordre de tri.</span>

1. Dans le panneau de gauche, cliquez sur l’icône **Paramètres du groupe d’analyse** ![Icône de groupe d’analyse](assets/drilldown-group-icon.png), puis ajoutez des regroupements pour le tableau d’analyse.

   Pour plus d&#39;informations, consultez la section [Configurer des regroupements d&#39;exploration vers le bas dans les rapports de graphique et d&#39;indicateurs clés de performance](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md#configure-drilldown-groupings-in-chart-and-kpi-reports) dans [Regrouper les données de rapport dans un tableau de bord Zone de travail](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md).

1. Cliquez sur **Enregistrer** pour créer le rapport et l’ajouter au tableau de bord.

## Création d’un exemple de rapport sur les indicateurs de performance clés

Dans cette section, nous allons passer en revue les étapes pour créer un rapport sur les indicateurs de performance clés qui affiche les approbations de documents en attente.

Pour plus d&#39;informations sur les exemples de rapports sur les indicateurs de performance clés, voir [Créer un tableau de bord de rapports pour révision et approbation](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-review-and-approval-dashboard.md).

{{step1-to-dashboards}}

1. Dans le panneau de gauche, cliquez sur **Tableaux de bord de la zone de travail**, puis cliquez sur le nom du tableau de bord auquel vous souhaitez ajouter le rapport.

1. Cliquez sur **Ajouter un rapport** dans le coin supérieur droit de la page.

1. Dans la zone **Ajouter un rapport**, sélectionnez **Créer un rapport**.

1. Sur le côté gauche, sélectionnez **KPI**.

1. Dans le coin supérieur droit, cliquez sur **Créer un rapport**.

1. Suivez les étapes ci-dessous pour configurer la section **Détails** :

   1. Saisissez *En attente* dans le champ **Nom**.
   1. Saisissez *Approbations en attente* dans le champ **Description**. S’affiche sous la valeur de l’indicateur de performance clé sous forme de légende.

1. Suivez les étapes ci-dessous pour configurer la section **Créer l&#39;indicateur de performance clé** :

   1. Dans le panneau de gauche, cliquez sur l’**icône Créer un indicateur de performance clé** ![Créer un indicateur de performance clé](assets/build-kpi-icon.png).

   1. Cliquez sur le champ **Select**.

   1. Recherchez et sélectionnez le dossier **Approbation du document**.

   1. Select **Statut**.

   1. Dans le menu déroulant **Type d’agrégation**, sélectionnez **Comptage**.

1. Suivez les étapes ci-dessous pour configurer la section **Filtre** :

   1. Dans le panneau de gauche, cliquez sur l’icône **Filtre** ![Icône Filtre](assets/filter-icon.png).

   1. Select **Modifier le filtre**.

   1. Cliquez sur **Ajouter une condition**.

   1. Cliquez dans le filtre de condition vide, cliquez sur **Choisir un champ**, puis choisissez **Statut**.
   1. Laissez l’opérateur sur **Égal**, puis saisissez _en attente de révision_ dans la zone de texte.
      ![Exemple de filtre de KPI en attente](assets/pending-kpi-filter.png)
1. Cliquez sur **Enregistrer** dans le coin supérieur droit de l’écran.

## Remarques concernant la création d’un rapport sur les indicateurs de performance clés

### Rapports avec des données financières

Les utilisateurs disposant d’un accès en affichage ou en modification aux données financières dans leur niveau d’accès verront toujours les données financières dans les visualisations du tableau de bord de la zone de travail, même si l’autorisation Afficher les données financières est supprimée au niveau de la tâche ou du projet.

* Les personnes ne disposant pas de droits d’accès aux données financières ne verront pas les données financières dans les rapports.
* Les personnes qui ne voient pas les données financières sont limitées aux documents qu’elles sont déjà autorisées à consulter (projets, tâches, problèmes, etc.). Elles ne verront pas les valeurs financières des documents auxquels elles ne peuvent pas accéder.
* Les personnes à l’origine des rapports doivent faire preuve de prudence lors de l’inclusion de données financières dans les tableaux de bord et bien vérifier avec qui elles partagent les tableaux de bord afin d’éviter tout accès involontaire.

Il s’agit d’une limite connue et nous prévoyons d’y remédier à l’avenir.

### Utilisation du sélecteur de champ

La liste déroulante **Sections** de la section **Créer un indicateur de performance clé** est conçue pour réduire les choix dans un sélecteur de champ afin de faciliter la recherche d&#39;un objet lors de la création d&#39;un rapport de tableau. Pour commencer, sélectionnez un objet d’entité de base.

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

Les relations disponibles pour les colonnes supplémentaires, les options de filtre et les attributs de regroupement sont généralement limitées aux objets situés plus haut dans la hiérarchie d&#39;objets Workfront ou comportent une seule sélection sur l&#39;objet d&#39;entité de base du rapport. Il existe certaines exceptions à cette règle, notamment :

* Projet > Tâches
* Approbation de document > Étapes d&#39;approbation de document
* Étapes d&#39;approbation du document > Participants à l&#39;étape d&#39;approbation du document

Lors de l’utilisation de l’une des relations parent-enfant répertoriées ci-dessus, une ligne s’affiche dans le tableau pour chaque enregistrement enfant connecté à l’objet parent.


