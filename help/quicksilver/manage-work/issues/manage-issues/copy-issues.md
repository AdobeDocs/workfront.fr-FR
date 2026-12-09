---
product-area: projects
navigation-topic: manage-issues
title: Copier événements
description: Vous pouvez copier un problème ou une demande et les enregistrer dans le même projet ou dans un autre. Vous pouvez également copier un problème d’une tâche vers un autre projet.
author: Alina
feature: Work Management
exl-id: a28adc22-825f-401e-9ed2-efddaa297b8d
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/y-P-xACJrapngrLH55mHRu5Xv56xUs3oO0OkTwHSA9M
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '1175'
ht-degree: 77%
---
# Copier les problèmes

<!--Audited: 08/2025-->

Vous pouvez copier un problème ou une demande et les enregistrer dans le même projet ou dans un autre. Vous pouvez également copier un problème d’une tâche vers un autre projet.

Vous pouvez copier des problèmes à partir des objets suivants :

* D’un projet vers le même projet (duplication sur le même projet)
* D’une tâche vers la même tâche (duplication si sur la même tâche)
* D’un projet à un autre.
* D’une tâche vers un projet

>[!TIP]
>
>« Problèmes » et « demandes » sont interchangeables dans Workfront. Vous pouvez enregistrer des problèmes sur les projets et les tâches afin d’indiquer les travaux imprévus qui doivent être traités. Vous pouvez également soumettre des demandes qui sont enregistrées en tant que problèmes dans un projet désigné comme file d’attente des demandes.

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Package Adobe Workfront</td> 
   <td> <p>Tous</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licence Adobe Workfront</td> 
   <td> 
   <ul><li><p>Contributeur ou supérieur</p> </li>
   <li><p>Licence légère ou supérieure pour copier un événement dans la section Événements d'un projet</p></li></ul>
   Ou
   <ul><li><p>Demandeur ou supérieur</p> </li>
   <li><p>Licence de réviseur ou d'une licence supérieure permettant de copier un événement dans la section Événements d'un projet</p></li></ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configuration du niveau d’accès</td> 
   <td> <p>Modifier l’accès aux problèmes</p> <p>Affichage ou accès supérieur aux Projets et aux Tâches</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Autorisations d’objet</td> 
   <td> <p>Gérer les autorisations liées aux problèmes</p> <p>Autorisations de contribution à l’élément dans lequel vous copiez le problème avec la possibilité d’ajouter des problèmes.</p></td> 
  </tr> 
 </tbody> 
</table>

Pour plus de détails sur les informations contenues dans ce tableau, consultez [Conditions d’accès préalables dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan*</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>Request or higher</p> <p>Review or higher license to copy an issue in the Issues section of a project.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level*</td> 
   <td> <p>Edit access to Issues</p> <p>View or higher access to Projects and Tasks</p> <p>Note: If you still don't have access, ask your Workfront administrator if they set additional restrictions in your access level. For information about access to issues in your Access Level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/grant-access-issues.md" class="MCXref xref">Grant access to issues</a>. For information on how a Workfront administrator can change your access level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md" class="MCXref xref">Create or modify custom access levels</a>. </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to the issue</p> <p>Contribute permissions to the item where you are copying the issue to with the ability to Add Issues.</p> <p> For information about granting permissions to issues, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/share-an-issue.md" class="MCXref xref">Share an issue </a></p> <p>For information on requesting additional permissions, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/request-access.md" class="MCXref xref">Request access to objects </a>.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## Considérations relatives à la copie de problèmes

### Considérations générales relatives à la copie de problèmes

Vous avez la possibilité de choisir de copier certains éléments associés au problème dans le problème copié pendant le processus de copie. Toutefois, certains éléments sont transférés par défaut vers le nouveau problème, tandis que d’autres ne le sont pas, comme décrit dans les listes ci-dessous.

Les éléments suivants sont copiés par défaut dans le nouveau problème :

* Contact principal
* Formulaires personnalisés. Les informations contenues dans les champs personnalisés ne sont copiées dans le nouveau problème que si vous sélectionnez Données personnalisées dans le processus de copie.
* Approbations
* Dates de début et d’achèvement prévues

Par défaut, les objets suivants ne sont pas copiés dans le nouveau problème :

* Heures consignées

### Considérations relatives aux problèmes liés aux documents ou aux files d’attente de demandes

Tenez compte des points suivants lorsque vous copiez des problèmes contenant des documents ou associés à une file d’attente des demandes :

* **Lorsqu’un problème est associé à une file d’attente des demandes :** lorsque vous copiez un problème dans un autre objet et que le problème est associé à une file d’attente des demandes, le problème copié n’est plus associé à la file d’attente d’origine du premier problème.
* **Lorsqu’un document est attaché au problème :** lorsque vous copiez un problème dans un autre objet et que le problème est accompagné d’un document, le document et ses versions sont également transférés dans le nouveau problème. Les épreuves ou approbations associées au document ne sont pas déplacées.
* **Lorsqu’un problème est lié à un document ou à un dossier :** lorsque vous copiez un problème qui contient des documents ou des dossiers liés à un service tiers tel que Google Drive, les liens vers les documents sont transférés vers le problème copié.
* **Lorsque vous copiez des problèmes entre des projets avec différents types de stockage** : vous pouvez copier un problème d’un ancien projet de stockage Workfront vers un projet de stockage dans le cloud Adobe. Vous ne pouvez pas copier un problème d’un projet d’espace de stockage dans le cloud Adobe vers un projet de stockage Workfront hérité. Votre instance Workfront peut ne pas avoir les deux types de stockage de documents.

  Pour plus d’informations, voir [Portabilité des objets](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) dans [En quoi consiste l’espace de stockage dans le cloud d’Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md) ?

* **Lorsque vous copiez un événement d’un ancien projet de stockage Workfront vers un projet de stockage dans le cloud Adobe** :

  * Les champs personnalisés et les affectations sont copiés.
  * Les commentaires sont copiés lorsque vous sélectionnez l’option Mises à jour . Les pièces jointes du document dans les commentaires ne sont pas copiées.
  * Les documents, dossiers de fichiers, épreuves et approbations de travail ne sont pas copiés.

  Workfront renomme automatiquement le problème copié si son nom ne suit pas les règles de dénomination d’Adobe cloud storage. Pour plus d’informations, voir [Règles de nommage d’objet](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules) dans [En quoi consiste l’espace de stockage dans le cloud d’Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md) ?

## Copier des problèmes dans une liste

Vous pouvez copier un ou plusieurs problèmes à partir d’une liste de problèmes ou d’un rapport de problème.

1. Accédez au projet qui contient le ou les problèmes que vous souhaitez copier.

   Ou

   Accédez à un rapport de problèmes.

1. Si vous avez choisi d’accéder à un projet, cliquez sur **Problèmes** dans le panneau de gauche.
1. Sélectionnez le ou les problèmes que vous souhaitez copier et cliquez sur le **menu Plus** en haut de la liste des problèmes, puis cliquez sur **Copier sur**.

   ![Copier le problème dans la liste](assets/copy-issue-in-list-nwe-350x169.png)

1. Continuez à copier le problème, comme décrit dans la section [Copier un seul problème](#copy-a-single-issue) en commençant par l’étape 2.

   <!--
    
   (NOTE: ensure step number stays accurate)
    
   -->

## Copier un seul problème {#copy-a-single-issue}

Vous pouvez copier un problème lorsque vous le consultez.

1. Accédez à un événement à copier, puis cliquez sur le menu **Plus** ![Plus](assets/more-icon.png) à droite du nom de l&#39;événement, puis **Copier vers**.

   ![Copier au niveau de l&#39;événement](assets/nwe-copy-at-issue-level-highlighted-350x580.png)

   La zone **Copier le problème** s’affiche.

   ![Copier la boîte de problème](assets/copy-issue-box-nwe-350x285.png)

1. Dans la section **Sélectionner le projet de destination**, indiquez le nom du projet dans lequel vous souhaitez copier les problèmes. Le nom du projet actuel s’affiche par défaut.

   >[!TIP]
   >
   >Seuls 100 projets s’affichent dans la liste.

1. (Le cas échéant) Cliquez sur **Demander l’accès** si vous n’avez pas le droit de copier des problèmes dans le projet.
1. (Le cas échéant) Continuer à copier le problème dans le projet de destination sélectionné sans demander d’accès si vous avez le droit d’ajouter des problèmes à l’une des tâches du projet de destination.

   ![Copier le problème et demander l&#39;accès](assets/copy-issue-request-access-from-project-nwe-350x125.png)

   >[!TIP]
   >
   >Des messages similaires s’affichent si le projet sélectionné est en attente d’approbation, terminé ou immobilisé, lorsque l’administration de Workfront empêche l’ajout de problèmes à ces projets. Pour plus d’informations, voir [Configurer les préférences de projet à l’échelle du système](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

1. (Facultatif) Dans la section **Options**, désélectionnez l’un des éléments répertoriés dans le tableau ci-dessous pour le supprimer du nouveau problème. Toutes les options sont sélectionnées par défaut.

   >[!NOTE]
   >
   >Cela n’a d’incidence que sur les problèmes copiés et non sur les problèmes d’origine.

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Affectations</td> 
      <td>Supprime les personnes, les fonctions ou les équipes affectées au problème.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Progression</td> 
      <td>Supprime le pourcentage terminé, le cas échéant, du problème.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Documents</td> 
      <td><span style="line-height: 1.5;">Supprime tous les éléments de l'onglet documents, y compris les versions de documents, les documents liés et les dossiers.</span> <br>Par défaut, les épreuves et approbations de document ne peuvent pas être copiées vers un autre événement.
      <p>Lorsque vous copiez un problème d’un ancien projet de stockage Workfront vers un projet de stockage dans le cloud Adobe, cette option est désélectionnée et indisponible.</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">Autorisations</td> 
      <td>Supprime les entités avec lesquelles le problème est partagé. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Mises à jour</td> 
      <td>Supprime les commentaires de la section Mises à jour du problème.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Données personnalisées</td> 
      <td>Supprime les informations du formulaire personnalisé relatif au problème, ainsi que les informations des formulaires personnalisés associés aux documents joints à la question, si celles-ci sont également copiées avec le problème. Les formulaires personnalisés resteront joints aux problèmes et aux documents, mais les informations qu’ils contiennent ne seront pas transférées au nouveau problème. </td> 
     </tr> 
    </tbody> 
   </table>

1. (Facultatif) Dans la section **Sélectionner la tâche**, sélectionnez la tâche dans laquelle vous souhaitez déplacer le problème.
1. Cliquez sur **Copier le problème** ou **Copier les problèmes** si vous avez sélectionné plusieurs problèmes dans une liste.

   Les problèmes copiés sont ajoutés au projet spécifié.


