---
user-type: administrator
product-area: system-administration
navigation-topic: configure-system-defaults
title: Créer une carte de score
description: Une carte de performance permet de mesurer l’adéquation d’un projet avec les critères précédemment établis d’un portfolio. Une carte de performance reflète souvent la mission, les valeurs et les objectifs stratégiques d’une organisation.Les responsables Portfolio définissent généralement les questions et les réponses de la carte de performance afin de s’assurer qu’elles sont significatives et utiles lors de la hiérarchisation et de la sélection des projets. Un administrateur [!DNL Adobe Workfront] crée les cartes de performance en fonction des recommandations des gestionnaires de portefeuille.
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 89c9b450-72a6-4b72-98d1-22956696543a
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Moddac2gKcXbmssSrzrMMcxuj-7al8Md76Vkjw-CSoY'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '868'
ht-degree: 58%
---
# Créer une carte de performance

<!--Audited: 11/2025-->

<!--DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->


<span class="preview">Les informations mises en surbrillance sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>



Une carte de performance permet de mesurer l’adéquation d’un projet avec les critères précédemment établis d’un portfolio. Une carte de performance reflète souvent la mission, les valeurs et les objectifs stratégiques d’une organisation.

En tant que gestionnaire de portefeuille, vous pouvez définir les questions et les réponses de la carte de performance afin de vous assurer qu’elles sont significatives et utiles lors de la hiérarchisation et de la sélection des projets.

En tant qu&#39;administrateur [!DNL Adobe Workfront], vous pouvez créer des cartes de performance basées sur les recommandations des gestionnaires de portefeuille.

Les questions et les réponses choisies pour une carte de performance doivent être quantifiables afin de fournir une valeur d’alignement pour comparer différents projets.

Vous pouvez créer une carte de performance de la manière suivante :

* À partir de zéro
* En copiant un existant

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Package Workfront</td> 
   <td><p>Workfront ou Workflow Prime ou version ultérieure</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licence Adobe Workfront</td> 
   <td><p>Standard</p> <p>Plan</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurations des niveaux d’accès</td> 
   <td>Vous devez être un administrateur ou une administratrice Workfront. </td> 
  </tr> 
 </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Créer entièrement une carte de performance

{{step-1-to-setup}}

1. Cliquez sur **[!UICONTROL Cartes de performance]**, puis sur **[!UICONTROL Nouvelle carte de performance]**.

   La boîte **Nouvelle carte de performance** s’ouvre.

   ![Nouvelle zone de carte de performance](assets/new-scorecard-350x173.png)

1. Indiquez un **[!UICONTROL nom de carte de performance]** et une **[!UICONTROL description]**.

   Le nom s’affiche lorsque vous associez la carte de performance au projet. La description s’affiche à côté du nom de la carte de performance dans la liste des cartes de performance.

1. Cliquez sur le menu déroulant **[!UICONTROL Ajouter une question]** pour ouvrir la section [!UICONTROL Question de carte de performance], puis indiquez les informations suivantes pour votre question :

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL Question]</td> 
      <td>Saisissez la question que vous souhaitez inclure dans la carte de performance.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Points]</td> 
      <td>Inscrivez le maximum de points possibles pour cette question.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Negative Points]</td> 
      <td>Sélectionnez cette option pour indiquer que [!DNL Workfront] doit être soustrait du total des points possibles. Les scores négatifs ne peuvent pas être ajoutés au nombre maximum de points possibles d’une carte de performance.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Display Type]</td> 
      <td>Sélectionnez <strong>[!UICONTROL Value(0-100)]</strong> si vous souhaitez afficher un champ numérique dans la carte de performance où les utilisateurs et utilisatrices peuvent spécifier une valeur comprise entre 0 et 100.<p>Vous pouvez également sélectionner <strong>[!UICONTROL Drop Down]</strong> ou <strong>[!UICONTROL Radio Buttons]</strong> pour créer une réponse que les utilisateurs et utilisatrices peuvent spécifier à l’aide de ce contrôle. Cliquez sur <strong>[!UICONTROL Add Answer]</strong>, puis saisissez la <strong>[!UICONTROL Value]</strong> en points de pourcentage pour cette réponse, au cas où elle serait satisfaite. Si vous choisissez 100 %, le nombre de points attribués à cette question est entièrement atteint. Si vous souhaitez indiquer que cette réponse ne représente qu’une partie du total des points attribués à cette question, sélectionnez un pourcentage inférieur. Par exemple, si votre question est évaluée à 10 points et que vous souhaitez que cette réponse rapporte 5 de ces points, choisissez 50 % pour votre valeur.</p>
      <p>Sélectionnez <strong>[!UICONTROL Default]</strong> si vous souhaitez indiquer que cette réponse est celle par défaut.</strong></p>
     </tr> 
    </tbody> 
   </table>

1. Cliquez sur **[!UICONTROL Ajouter une question]** pour ajouter d’autres questions et réponses à votre carte de performance, en suivant les mêmes étapes.

   >[!NOTE]
   >
   >Vous pouvez réorganiser les questions dans votre carte de performance en faisant glisser les questions dans le bon ordre.

1. Cliquer sur **[!UICONTROL Enregistrer]**.

   La carte de performance est ainsi créée et les chefs de projet peuvent désormais la joindre à leur analyse de rentabilité de projet.


1. <span class="preview">(Facultatif) Pour modifier une carte de performance, sélectionnez-la dans la liste des cartes de performance, puis cliquez sur **Modifier** ![Modifier la carte de performance](assets/edit-scorecard-icon.png) au bas de la liste. </span>

1. <span class="preview">(Facultatif) Pour supprimer une carte de performance, sélectionnez-la dans la liste des cartes de performance, puis cliquez sur **Supprimer** ![Supprimer une carte de performance](assets/delete-scorecard-icon.png) au bas de la liste. </span>

## Copier une carte de performance existante

Vous pouvez créer une carte de performance en copiant et en modifiant une carte existante.

{{step-1-to-setup}}

1. Cliquez sur **[!UICONTROL Cartes de performance]** dans le panneau de gauche.
1. Select une carte de performance dans la liste, puis cliquez sur **Copier** en haut de la liste des cartes de performance <span class="preview"> ou **Copier** ![Copier l’icône de la carte de performance](assets/copy-scorecard-icon.png) en bas de la liste</span>.

   La zone de carte de performance **Copier** s’ouvre.

   ![Copier la zone de la carte de performance](assets/copy-scorecard-box.png)

   >[!TIP]
   >
   >Le nom de la carte de performance s’affiche dans le titre de la zone.

1. Indiquez les informations suivantes :

   * **Carte de performance** : mettez à jour le nom de la carte de performance.  Par défaut, le nom est automatiquement mis à jour selon le format suivant :

     `Original scorecard name (Copy)`
   * **Description** : saisissez des informations supplémentaires sur la carte de performance.
1. Cliquer sur **Enregistrer**.

   Vous créez ainsi une nouvelle carte de performance avec les mêmes informations que la carte d’origine. Les chefs de projet peuvent désormais le joindre à leur dossier commercial de projet.
1. (Facultatif) Cliquez sur **Exporter**, puis choisissez **CSV** ou **XLSX** pour exporter une liste de cartes de performance vers un fichier Excel ou des cartes séparées par des virgules.

## Appliquer une carte de performance à un projet

Une personne ayant les permissions de [!UICONTROL gestion] sur un projet peut appliquer une carte de performance à un projet, après que la carte de performance a été créée par l’administrateur ou administratrice [!DNL Workfront].

Une carte de performance est ajoutée à un projet dans le cadre de la création d’un business case pour le projet. Pour plus d’informations sur l’ajout d’une carte de performance à un projet, voir [Appliquer une carte de performance à un projet et générer un score d’alignement](../../../manage-work/projects/define-a-business-case/apply-scorecard-to-project-to-generate-alignment-score.md).

Pour plus d’informations sur les autorisations relatives aux projets, voir [Partager un projet dans  [!DNL Adobe Workfront]](../../../workfront-basics/grant-and-request-access-to-objects/share-a-project.md).


