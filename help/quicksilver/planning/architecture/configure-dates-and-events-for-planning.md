---
title: Configuration de trimestres personnalisés pour Adobe Workfront Planning
description: Vous pouvez configurer des trimestres, semaines, événements et jours fériés personnalisés dans un calendrier au niveau du système afin de les rendre disponibles dans la vue Calendrier Planning.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:05:24.237Z'
TQID: 'https://experienceleague.adobe.com/JIJ8wKReXCs81KDTSOSZfxl-9ZR-VH1GWYq4rrG-Pf8'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '1495'
ht-degree: 10%
---
<!--add to TOC-->
<!--add to miniTOC-->

# Configurer des trimestres personnalisés pour Adobe Workfront Planning

<!--at Production release - change the title to: Configure Dates and events for Adobe Workfront Planning-->

{{planning-important-intro}}

<span class="preview">Les informations mises en surbrillance sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


En tant qu’administrateur ou administratrice Workfront, vous pouvez créer un calendrier d’événements personnalisé pour Adobe Workfront Planning à mesure que vous configurez les trimestres personnalisés pour votre organisation.

Selon les produits achetés par votre société, vous pouvez configurer le nombre de trimestres suivant dans la zone Configuration de Workfront :

* Les clients qui ont acheté Workfront uniquement peuvent configurer jusqu’à huit trimestres personnalisés pour leur système Adobe Workfront.

* Les clients qui ont acheté Workfront et Workfront Planning peuvent configurer jusqu’à 100 trimestres pour leur système Workfront, également disponibles dans Planning.

* Les clients qui ont acheté Workfront et Workfront Planning peuvent configurer des semaines personnalisées pour chaque trimestre personnalisé. Les semaines personnalisées sont visibles dans la vue chronologique de Planification .

Vous pouvez inclure les éléments suivants dans votre calendrier d’événements personnalisés :

* Trimestres et semaines personnalisés
* <span class="preview">Jours fériés régionaux correspondant à votre lieu</span>
* <span class="preview">Événements personnalisés</span>

Une fois ces événements configurés, tous les membres de l’organisation voient ces événements dans la vue Chronologie, s’ils sont activés dans la zone Paramètres de la vue.

Pour plus d’informations, consultez [Gérer la vue chronologique](/help/quicksilver/planning/views/manage-the-timeline-view.md).

Cette fonctionnalité est également disponible dans Coworker for Workfront et d’autres outils MCP.

>[!IMPORTANT]
>
>Cet article décrit comment configurer des trimestres, semaines, dates et événements personnalisés lorsque votre société a acheté un package Workfront Planning en plus d’un package Workflow. La fonctionnalité décrite ici n’est pas disponible dans Workfront lorsqu’elle est achetée séparément, sans le package Planning.
>
>Pour plus d&#39;informations sur la configuration de trimestres personnalisés pour Workfront Planning lorsque votre organisation n&#39;a pas acheté de package Planning, consultez [Activer les trimestres personnalisés](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).


## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] paquet</td> 
   <td><p>Tous</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] paquet</td> 
   <td><p>Tout package Planning en plus d’un package Workfront, ou tout package Planning si acheté en tant que produit autonome</p></td> 
  </tr>
  <tr> 
   <td>[!DNL Adobe Workfront] licence</td> 
   <td><p>[!UICONTROL Workflow Standard], si un package de workflow a été acheté</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] licence</td> 
   <td><p>[!UICONTROL Planning Standard]</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>Configurations des niveaux d’accès</td> 
   <td>[!UICONTROL System Administrator]</td> 
  </tr> 
 </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Configurer des trimestres, des dates et des événements personnalisés pour Workfront Planning

<!--title might change at production??-->

La configuration des trimestres, dates et événements personnalisés varie en fonction de l’environnement auquel vous accédez.

### Configurer des trimestres personnalisés pour la planification Workfront dans l’environnement de production

{{step-1-to-setup}}

1. Cliquez Sur **[!UICONTROL Trimestres Personnalisés]**.

1. Select **[!UICONTROL Activer Les Trimestres Personnalisés]**.

1. Saisissez un nom pour le trimestre personnalisé. Par exemple, « Exercice T1 2021 ».
1. Sélectionnez les dates de début et de fin du trimestre personnalisé.

1. (Facultatif) Select l’option **Démarre une nouvelle séquence de semaines personnalisée**.

   Lorsque cette option est sélectionnée, le début du trimestre personnalisé est le début de la première semaine personnalisée du trimestre dans la vue chronologique Planification .
1. (Facultatif) Dans la zone **Format de libellé de semaine personnalisé**, choisissez le **Format** pour les libellés de semaine personnalisés. Choisissez l’une des options suivantes :

   * **S1, S2, S3 ...** . Il s’agit du format par défaut.
   * **FW1, FW2, FW3 ...**
   * **Semaine1, Semaine 2, Semaine 3, ...**
   * **Personnalisé**

1. (Conditionnel) Si vous avez sélectionné **Personnalisé** pour le champ **Format**, saisissez un **libellé personnalisé** pour identifier les semaines personnalisées.

   Les semaines personnalisées s&#39;affichent dans les vues chronologiques Planning.

   >[!TIP]
   >
   >Lors de l’ajout d’un libellé personnalisé, vous pouvez saisir jusqu’à 100 caractères.
   >
   >Vous pouvez indiquer le nom de la première semaine et les semaines suivantes utiliseront le même libellé suivi d’un numéro séquentiel.
   >
   >Par exemple, un **libellé personnalisé** de « Semaine fiscale » ajoutera les libellés de « Semaine fiscale 1, Semaine fiscale 2, Semaine fiscale 3 ... » au reste des semaines de la séquence.

1. (Facultatif) Cliquez sur **[!UICONTROL Ajouter un trimestre personnalisé]** pour ajouter d’autres trimestres personnalisés au système.

1. (Facultatif et conditionnel) Pour afficher les trimestres et les semaines personnalisés dans Workfront Planning, accédez à une page de type d’enregistrement et ouvrez une vue chronologique. La vue affiche les nouveaux trimestres et semaines personnalisés.

   >[!TIP]
   >
   >Si vous venez de les configurer, vous devrez peut-être actualiser la page.


   Pour plus d’informations, consultez [Gérer la vue chronologique](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   >[!IMPORTANT]
   >
   > Vous ne pouvez pas enregistrer vos trimestres personnalisés s’il existe des écarts ou des chevauchements entre les trimestres.
   >![Trimestres personnalisés avec avertissement de chevauchement](assets/custom-quarters-with-overlap-warning-red-outline.png)

   <!--
    1. (Optional and conditional) If your company purchased only [!DNL Workfront], without [!DNL Workfront Planning], create a reporting element that refers to the fiscal quarters.
    **Example:** Create a filter for a [!UICONTROL project] list and include the Planned Completion Date of a project referencing the custom quarters.
    ![Project filter with custom quarters](assets/example-of-project-filter-with-custom-quarters.png)
    The references to "This Quarter", "Next Quarter", and "Last Quarter" are replaced with new references to the custom quarters.
    For information about reporting elements, see [Reporting elements: filters, views, and groupings](../../../reports-and-dashboards/reports/reporting-elements/reporting-elements-filters-views-groupings.md).
    For information about creating filters, see [Create or edit filters in [!DNL Adobe Workfront]](../../../reports-and-dashboards/reports/reporting-elements/create-filters.md).
    -->

1. (Facultatif) Accédez à une page de type enregistrement et ouvrez une vue chronologique. La vue affiche les nouveaux trimestres personnalisés.

   Pour plus d’informations, consultez [Gérer la vue chronologique](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   Pour plus d’informations sur l’affichage des trimestres personnalisés dans Workfront, consultez [Activer les trimestres personnalisés](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

<div class="preview">

### Configurer des trimestres personnalisés pour Workfront Planning dans l’environnement de prévisualisation

Outre les trimestres et les semaines personnalisés, vous pouvez ajouter des événements et des jours fériés personnalisés à votre vue Chronologie Planning.

{{step-1-to-setup}}

1. Cliquez sur **[!UICONTROL Dates et événements]**.
1. Cliquez sur l’une des options suivantes et suivez les étapes des sections suivantes :

   * [Trimestres personnalisés](#configure-custom-quarters)
   * [Congés régionaux](#configure-regional-holidays)
   * [Événements personnalisés](#configure-custom-events)

#### Configurer les trimestres personnalisés

1. Commencez à configurer les **dates et événements** comme décrit ci-dessus, puis cliquez sur **Trimestres personnalisés**.

   ![Trimestres personnalisés pour Planning](assets/custom-quarters-in-setup-dates-and-times-for-planning.png)

1. Saisissez un nom pour le trimestre personnalisé. Par exemple, « Exercice T1 2021 ».
1. Sélectionnez les dates de début et de fin du trimestre personnalisé.

1. (Facultatif) Select l’option **Démarre une nouvelle séquence de semaines personnalisée**.

   Lorsque cette option est sélectionnée, le début du trimestre personnalisé est le début de la première semaine personnalisée du trimestre dans la vue chronologique Planification .
1. (Facultatif) Dans la zone **Format de libellé de semaine personnalisé**, choisissez le **Format** pour les libellés de semaine personnalisés. Choisissez l’une des options suivantes :

   * **S1, S2, S3 ...** . Il s’agit du format par défaut.
   * **FW1, FW2, FW3 ...**
   * **Semaine1, Semaine 2, Semaine 3, ...**
   * **Personnalisé**

1. (Conditionnel) Si vous avez sélectionné **Personnalisé** pour le champ **Format**, saisissez un **libellé personnalisé** pour identifier les semaines personnalisées.

   Les semaines personnalisées s&#39;affichent dans les vues chronologiques Planning.

   >[!TIP]
   >
   >Lors de l’ajout d’un libellé personnalisé, vous pouvez saisir jusqu’à 100 caractères.
   >
   >Vous pouvez indiquer le nom de la première semaine et les semaines suivantes utiliseront le même libellé suivi d’un numéro séquentiel.
   >
   >Par exemple, un **libellé personnalisé** de « Semaine fiscale » ajoutera les libellés de « Semaine fiscale 1, Semaine fiscale 2, Semaine fiscale 3 ... » au reste des semaines de la séquence.

1. (Facultatif) Cliquez sur **[!UICONTROL Ajouter un trimestre personnalisé]** pour ajouter d’autres trimestres personnalisés au système.

   >[!IMPORTANT]
   >
   > Si votre société a acheté [!DNL Workfront Planning], vous ne pouvez pas enregistrer vos trimestres personnalisés en cas d&#39;écart ou de chevauchement entre les trimestres.
   >![Trimestres personnalisés avec avertissement de chevauchement](assets/custom-quarters-with-overlap-warning-red-outline.png)
   >Les écarts et les chevauchements entre les trimestres sont autorisés pour [!DNL Workfront] clients uniquement.

1. (Facultatif et conditionnel) Pour afficher les trimestres et les semaines personnalisés dans Workfront Planning, accédez à une page de type d’enregistrement et ouvrez une vue chronologique. La vue affiche les nouveaux trimestres et semaines personnalisés.

   Pour plus d’informations, consultez [Gérer la vue chronologique](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   Pour plus d’informations sur l’affichage des trimestres personnalisés dans Workfront, consultez [Activer les trimestres personnalisés](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).


#### Configurer les jours fériés régionaux

1. Commencez à configurer les **dates et événements** comme décrit ci-dessus, puis cliquez sur **jours fériés régionaux**.

   ![Vacances régionales dans Setup](assets/regional-holidays-in-setup.png)

1. Commencez à saisir le nom d&#39;un pays dans la zone de recherche **Calendriers non sélectionnés**, puis cliquez sur l&#39;icône + pour l&#39;ajouter à la liste **Calendriers sélectionnés** ou sélectionnez des jours fériés individuels à ajouter au calendrier.

   Dans l’aperçu du calendrier situé à droite, vous commencez à voir les jours fériés associés à ce calendrier ou aux jours fériés que vous avez sélectionnés.

   Workfront configure les calendriers disponibles qui ne peuvent pas être modifiés.
1. (Facultatif) Développez l’un des calendriers sélectionnés et désélectionnez les jours fériés que vous ne souhaitez pas inclure.

   Le calendrier s’enregistre automatiquement.

1. Accédez au **menu principal** > **Planification** > un espace de travail > un type d’enregistrement > une vue chronologique pour afficher la section **Jours fériés et événements** en haut de la vue chronologique. Vous devez choisir d&#39;afficher cette section dans les **paramètres** de votre vue.

   Pour plus d’informations, consultez [Gérer la vue chronologique](/help/quicksilver/planning/views/manage-the-timeline-view.md).

#### Configuration d’événements personnalisés

1. Commencez à configurer les **dates et événements** comme décrit ci-dessus, puis cliquez sur **événements personnalisés**.

   ![Événements personnalisés dans la configuration](assets/custom-events-in-setup.png)

1. Utilisez l’une des méthodes suivantes :

   * Commencez à saisir le nom d’un événement dans le calendrier **Événements personnalisés** par défaut et ajoutez une **Date de début** et une **Date de fin**.

     >[!TIP]
     >
     >Le calendrier d’événements personnalisés est disponible par défaut, mais un administrateur peut le renommer.
   * Dans le menu déroulant **&#x200B;**, sélectionnez un autre calendrier ou cliquez sur **Nouveau calendrier des événements** pour en créer un. Ajoutez un **Nom**, puis cliquez sur **Créer**.
   * Cliquez sur **Charger un fichier** pour ajouter un fichier CSV, Excel ou iCalendar (.ics) contenant vos événements.
   * Double-cliquez sur un jour du calendrier pour ouvrir la zone **Nouvel événement** et ajouter un événement personnalisé, choisissez un **Nom**, un **Calendrier des événements**, une **Couleur**, une **Date de début** et une **Date de fin** pour l’enregistrer.

   Dans l’aperçu du calendrier situé à droite, vous commencez à voir les événements du calendrier sélectionné.

   Le calendrier est enregistré automatiquement.
1. (Facultatif) Pour supprimer un événement du calendrier, passez la souris sur son nom dans la liste située à gauche du calendrier, puis cliquez sur **Plus** > **Supprimer**. L’événement est immédiatement supprimé du calendrier et ne peut pas être récupéré.

1. Accédez au **menu principal** > **Planification** > un espace de travail > un type d’enregistrement > une vue chronologique pour afficher la section **Jours fériés et événements** en haut de la vue chronologique. Vous devez choisir d&#39;afficher cette section dans les **paramètres** de votre vue.

   Pour plus d’informations, consultez [Gérer la vue chronologique](/help/quicksilver/planning/views/manage-the-timeline-view.md).

</div>
