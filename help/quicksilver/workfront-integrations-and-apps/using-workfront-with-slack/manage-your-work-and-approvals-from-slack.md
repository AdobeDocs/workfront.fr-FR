---
product-area: workfront-integrations;projects
navigation-topic: workfront-for-slack
title: Gérer votre travail et vos approbations à partir de Slack
description: Vous pouvez accéder à votre liste de travail de l’accueil, la consulter et accepter de travailler sur les tâches et les problèmes, et passer en revue ou prendre des décisions sur les approbations directement à partir de Slack.
author: Becky
feature: Workfront Integrations and Apps
exl-id: 802a2f16-d827-455e-9e49-f58f4c5fc482
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/VS7dMEKNRvRY7myBMTfkFVRtbvYqggxvACNSrmQBNKQ'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: a1f87682-0525-5459-aa06-3560bb4c3b2a
    internal-label: Workfront Integrations and Apps
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: e4fedd42-4a54-4109-859f-13c7f0366a72
    internal-label: Adobe Workfront for Slack
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4c642a8ef31f3b9a03288f2d74e704be6ee86c55
workflow-type: tm+mt
source-wordcount: '932'
ht-degree: 96%
---
# Gérer votre travail et vos approbations à partir de [!DNL Slack]

Après avoir installé [!DNL Adobe Workfront for Slack], vous pouvez effectuer les opérations suivantes :

* Accéder aux éléments de l’[!UICONTROL Accueil] à partir de [!DNL Slack].
* Examiner et accepter de travailler sur les tâches et les problèmes à partir de [!DNL Slack].
* Examiner et prendre des décisions concernant les approbations à partir de [!DNL Slack].

Pour plus d’informations sur la configuration de [!DNL Workfront] avec [!DNL Slack], consultez la section [Configurer [!DNL Adobe Workfront for Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/configure-workfront-for-slack.md).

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
   <td> <p>Tous</p>
  </tr> 
 </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Conditions préalables

Avant de pouvoir gérer votre travail et vos approbations à partir de [!DNL Slack], vous devez

* configurer [!DNL Workfront for Slack].\
  Pour obtenir des instructions sur la configuration de [!DNL Workfront for Slack], consultez la section [Configurer [!DNL Adobe Workfront for Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/configure-workfront-for-slack.md).

## Gérer votre travail à partir de [!DNL Slack]

1. Connectez-vous à l’instance [!DNL Slack], puis à [!DNL Workfront] à partir de [!DNL Slack].\
   Pour plus d’informations sur la connexion à [!DNL Workfront] à partir de [!DNL Slack], consultez la section « Se connecter à [!DNL Workfront] à partir de [!DNL Slack] » sur la page [Accéder à  [!DNL Adobe Workfront]  à partir de  [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-workfront-from-slack.md).

1. Choisissez un canal au choix et commencez à saisir la commande suivante dans le champ de message :

   `/workfront home`

   >[!NOTE]
   >
   >* Les commandes respectent la casse.
   >* Vous pouvez lancer votre commande avec `/wf` au lieu de `/workfront`.

   Les boutons à partir desquels vous pouvez accéder aux listes de vos tâches, problèmes et approbations s’affichent. Cliquez sur l’un des boutons pour afficher les 20 premiers éléments de chaque liste dans [!DNL Slack].

1. (Facultatif) Cliquez sur **[!UICONTROL Tâches]** pour afficher toutes vos tâches.

   Pour plus d’informations sur la gestion des tâches dans [!DNL Slack], consultez la section [Gérer vos tâches à partir de  [!DNL Slack]](#manage-your-tasks-from-slack-manage-your-tasks-from-slack).

1. (Facultatif) Cliquez sur **[!UICONTROL Problèmes]** pour afficher tous vos problèmes.

   Pour plus d’informations sur la gestion des problèmes dans [!DNL Slack], consultez la section [Gérer vos problèmes à partir de  [!DNL Slack]](#manage-your-issues-from-slack-manage-your-issues-from-slack).

1. (Facultatif) Cliquez sur **[!UICONTROL Approbations]** pour afficher toutes les approbations en attente de votre décision.\
   Pour plus d’informations sur la gestion de vos approbations dans [!DNL Slack], consultez la section [Gérer vos approbations à partir de  [!DNL Slack]](#manage-your-approvals-from-slack-manage-your-approvals-from-slack).

## Gérer vos tâches à partir de [!DNL Slack] {#manage-your-tasks-from-slack}

1. Connectez-vous à l’instance [!DNL Slack], puis à [!DNL Workfront] à partir de [!DNL Slack].\
   Pour plus d’informations sur la connexion à [!DNL Workfront] à partir de [!DNL Slack], consultez la section « Se connecter à [!DNL Workfront] à partir de [!DNL Slack] » sur la page [Accéder à  [!DNL Adobe Workfront]  à partir de  [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-workfront-from-slack.md).

1. Choisissez un canal et commencez à saisir l’une des commandes suivantes dans le champ de message :

   `/workfront home`, puis cliquez sur **[!UICONTROL Tâches]**.

   Ou

   `/workfront tasks`

   >[!NOTE]
   >
   >* Les commandes respectent la casse.
   >* Vous pouvez lancer votre commande avec `/wf` au lieu de `/workfront`.

   Les 20 premières tâches de votre liste s’affichent.

1. Cliquez sur **[!UICONTROL +`<remaining number>` autres]** pour afficher d’autres tâches.
1. Pensez à consulter les informations suivantes sur vos éléments de travail :

   * **[!UICONTROL Nom]**
   * **[!UICONTROL Nom du projet]** ou **[!DNL Parent Object Name]**

   * **[!DNL Planned Completion Date]** de l’élément de travail.
   * **[!DNL Assigned By Name]** : il s’agit du nom de la personne qui vous a assigné la tâche.
   * **[!UICONTROL Statut]**

1. (Facultatif) Cliquez sur le nom d’un élément pour l’ouvrir dans Workfront dans un nouvel onglet de navigateur.
1. (Facultatif) Dans le champ **[!UICONTROL Statut]**, sélectionnez un nouveau statut.
1. (Facultatif) Cliquez sur **[!UICONTROL Consigner les heures]**, puis sélectionnez un **[!UICONTROL Type d’heure]** et un nombre d’heures pour consigner les heures passées sur l’élément.

   >[!NOTE]
   >
   >* Vous ne pouvez consigner les heures que par incréments d’une demi-heure ou d’une heure complète, avec un maximum de 12 heures et 30 minutes.
   >* La date d’entrée des heures consignées est la date du jour. Vous ne pouvez pas consigner les heures pour une date passée ou future à partir de [!DNL Slack].

   Vous recevrez une confirmation indiquant que les heures ont bien été consignées.

1. (Facultatif) Cliquez sur **[!UICONTROL Travailler sur cette tâche]** pour effectuer l’action éponyme. Le bouton [!UICONTROL Travailler sur cette tâche] disparaît.

## Gérer vos problèmes à partir de [!DNL Slack] {#manage-your-issues-from-slack}

1. Connectez-vous à votre instance [!DNL Slack], puis à [!DNL Workfront] à partir de [!DNL Slack].\
   Pour plus d’informations sur la connexion à [!DNL Workfront] à partir de [!DNL Slack], consultez la section [Se connecter à  [!DNL Workfront]  à partir de  [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-workfront-from-slack.md#logging-in-to-workfront) section in [Access [!DNL Adobe Workfront]  à partir de  [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-workfront-from-slack.md).

1. Choisissez un canal et commencez à saisir l’une des commandes suivantes dans le champ de message :

   `/workfront home`, puis cliquez sur **[!UICONTROL Problèmes]**.

   Ou

   `/workfront issues`

   >[!NOTE]
   >
   >* Les commandes respectent la casse.
   >* Vous pouvez lancer votre commande avec `/wf` au lieu de `/workfront`.

   Les 20 premiers problèmes de votre liste s’affichent.

1. Cliquez sur **[!UICONTROL + `<number>` autres restants]** pour afficher d’autres éléments.
1. Pensez à consulter les informations suivantes sur vos éléments de travail :

   * **[!UICONTROL Nom]**
   * Nom du **[!UICONTROL projet]** ou nom de l’objet parent
   * **[!UICONTROL Date d’échéance le]** : il s’agit de la date d’achèvement prévue de l’élément de travail.
   * Nom du champ **[!DNL Requested by]** : il s’agit du contact principal (pour les problèmes) ou de la personne responsable de l’affectation (pour les tâches).

1. (Facultatif) Cliquez sur le nom du problème pour l’ouvrir dans Workfront dans un nouvel onglet de navigateur.
1. (Facultatif) Cliquez sur **[!DNL Work on it]** pour commencer à travailler sur des problèmes que vous n’avez pas encore acceptés.

   Le bouton [!UICONTROL Travailler sur cette tâche] disparaît.

## Gérer vos approbations à partir de [!DNL Slack] {#manage-your-approvals-from-slack}

Les approbations font référence aux approbations de documents hérités. Les approbations de documents unifiés ne sont actuellement pas prises en charge dans [!DNL Microsoft Teams]. Pour plus d&#39;informations sur les différents systèmes d&#39;approbation dans Workfront, consultez [Fonctionnalité disponible pour les approbations de documents](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/asset-review-and-approval.md).

1. Connectez-vous à [!DNL Slack], puis à [!DNL Workfront] à partir de [!DNL Slack].\
   Pour plus d’informations sur la connexion à [!DNL Workfront] à partir de [!DNL Slack], consultez la section « Se connecter à [!DNL Workfront] à partir de [!DNL Slack] » sur la page [Accéder à  [!DNL Adobe Workfront]  à partir de  [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-workfront-from-slack.md).

1. Choisissez un canal et commencez à saisir l’une des commandes suivantes dans le champ de message :

   `/workfront home`, puis cliquez sur **[!UICONTROL Approbations]**.

   Ou

   `/workfront approvals`

   >[!NOTE]
   >
   >* Les commandes respectent la casse.
   >* Vous pouvez lancer votre commande avec `/wf` au lieu de `/workfront`.

   Les 20 premiers éléments de votre liste d’**[!UICONTROL Approbations]** s’affichent. Des informations supplémentaires sur les éléments s’affichent également, telles que le nom de la personne qui a demandé l’approbation ou le nom du projet auquel l’élément appartient.

1. Cliquez sur **[!UICONTROL + `<number>` autres restants]** pour afficher d’autres éléments.

1. Envisagez de gérer les approbations pour les objets suivants :

   * **Projets**

     Cliquez sur **[!UICONTROL Approuver]** ou sur **[!UICONTROL Rejeter]** pour accepter ou refuser le changement de statut d’un projet.

   * **Tâches**

     Cliquez sur **[!UICONTROL Approuver]** ou sur **[!UICONTROL Rejeter]** pour accepter ou refuser le changement de statut d’une tâche.

   * **Événements**

     Cliquez sur **[!UICONTROL Approuver]** ou sur **[!DNL Reject]** pour accepter ou refuser le changement de statut d’un problème.

   * **Documents**

     Cliquez sur **[!UICONTROL Approuver]** pour approuver un document, sur **[!UICONTROL Rejeter]** pour le rejeter, ou sur **[!UICONTROL Modifications]** pour indiquer que vous l’approuvez, mais que le document nécessite des modifications supplémentaires.\
     (Facultatif) Prévisualisez le document en plaçant le pointeur de la souris sur la miniature du document, puis en cliquant sur la loupe.

   * **Épreuves** Cliquez sur le nom de l’épreuve pour l’ouvrir dans [!DNL Workfront] dans un nouvel onglet et décider de l’approbation.
   * **Demandes d’accès**

     Cliquez sur **[!UICONTROL Accorder l’accès]** pour accorder des autorisations supplémentaires à l’objet demandé, ou sur **[!UICONTROL Ignorer]** pour ignorer la demande d’accès supplémentaire.

1. (Facultatif) Cliquez sur le nom de l’objet envoyé pour approbation pour l’ouvrir dans [!DNL Workfront] dans un nouvel onglet de navigateur.
