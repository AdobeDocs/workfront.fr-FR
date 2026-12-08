---
product-area: requests
navigation-topic: create-and-manage-request-queues
title: Créer des groupes de sujets
description: Les groupes de sujets sont associés aux files d’attente des demandes. Ils vous permettent de classer vos files d’attente des demandes en plusieurs catégories, en fonction de la nature des demandes.
author: Alina
feature: Work Management, Requests
topic: Collaboration
role: User, Admin
exl-id: 7c5959f4-f33f-4f5e-b031-748dbe1a24a5
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/7odH8kf-VPRXoOVlMEiX3dWFLTsDDuy-f4TJgHAUsk8
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '514'
ht-degree: 75%
---
# Créer des groupes de sujets

<!-- Audited: 2/2024 -->

Les groupes de sujets sont associés aux files d’attente des demandes. Vous pouvez regrouper vos files d’attente de demandes en plusieurs catégories, selon la nature des demandes à l’aide de groupes de rubriques.

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Package Adobe Workfront</td> 
   <td> <p>Tous </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p role="rowheader">Licence Adobe Workfront</p> </td> 
   <td>   
      <p>Standard</p>
      <p>Plan</p>
 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurations des niveaux d’accès</td> 
   <td> <p>Accès en modification aux projets</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Autorisations d’objet</td> 
   <td> <p> Autorisations de gestion pour le projet</p> </td> 
  </tr> 
 </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Vue d’ensemble des groupes de sujets

Si, par exemple, vous disposez d’une file d’attente des demandes pour des requêtes marketing, vous pouvez avoir un groupe de sujets « Campagne Fête des mères », avec deux groupes de sujets de second niveau : l’un intitulé « Médias numériques » et l’autre « Médias imprimés ». Vous pouvez ensuite avoir plusieurs rubriques de file d’attente dans chaque groupe de sujets. Par exemple, « Bannière publicitaire » et « Blog » peuvent être des rubriques de file d’attente pour le groupe de sujets « Médias numériques ».

Pour plus d’informations sur la création de files d’attente des demandes, consultez la section [Créer une file d’attente des demandes](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

Tenez compte des points suivants lorsque vous utilisez des groupes de sujets :

* Vous pouvez créer jusqu’à 10 niveaux de groupes de sujets dans une file d’attente des demandes.
* Le nombre de rubriques de file d’attente pouvant être associées à un groupe de sujets n’est pas limité.
* Les groupes de sujets sont un objet sur lequel un rapport peut être créé.
* Vous ne pouvez pas déplacer des groupes de sujets d&#39;un projet à un autre.

## Créer des groupes de sujets

Nous vous recommandons de créer des groupes de sujets avant de créer une rubrique de file d’attente. Cependant, un groupe de sujets peut être créé dans le créateur de rubriques de file d’attente. Pour plus d’informations sur la création de rubriques de file d’attente, consultez la section [Créer des rubriques de file d’attente](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md).

Pour créer un groupe de sujets :

1. Accédez au projet que vous avez publié en tant que file d’attente des requêtes d’aide.\
   Pour plus d’informations sur la publication d’un projet en tant que file d’attente des requêtes d’aide, consultez la section [Créer une file d’attente des demandes](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

1. Cliquez sur **Groupes de sujets** dans le panneau de gauche.
1. Cliquez sur **Nouveau groupe de sujets**.

   La boîte de dialogue **Nouveau groupe de sujets** s&#39;ouvre.

   <!--   ![New topic group box](assets/new-topic-group-box-nwe-350x306.png) -->

1. Indiquez les informations suivantes :

   * **Nom** : le nom est visible pour les utilisateurs et les utilisatrices qui soumettent des demandes vers cette file d’attente des demandes.
   * **Description** : la description s’affiche lorsque les utilisateurs et les utilisatrices sélectionnent le groupe de sujets dans le processus d’envoi d’une nouvelle requête.
   * **Ajouter au groupe de sujets** : le nouveau groupe de sujets peut être soit ajouté à un groupe de sujets existant, soit ajouté directement au projet publié en tant que file d’attente des requêtes d’aide.

1. Cliquer sur **Enregistrer**.\
   Un nouveau groupe de sujets est ainsi créé dans la file d’attente des demandes. Vous pouvez désormais sélectionner des catégories supplémentaires dans le premier menu déroulant sous une file d’attente des demandes.\
   Pour plus d’informations sur l’envoi de requêtes, consultez la section [Créer et envoyer des requêtes Adobe Workfront](../../../manage-work/requests/create-requests/create-submit-requests.md).

1. Pour modifier un groupe de sujets existant, cochez la case en regard du groupe de sujets dans la liste Groupes de sujets, cliquez sur **Modifier** dans la barre d&#39;actions située en bas de l&#39;écran, puis modifiez les détails dans la fenêtre qui s&#39;ouvre. Cliquez sur **Enregistrer** pour enregistrer les modifications.

1. (Facultatif) Cliquez sur **Exporter** dans le coin supérieur droit d&#39;une liste de groupes de rubriques pour exporter la liste vers les types de fichiers suivants :

   * CSV
   * XLSX
