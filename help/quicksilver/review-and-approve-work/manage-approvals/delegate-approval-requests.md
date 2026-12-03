---
product-area: projects
navigation-topic: approvals
title: Déléguer une demande d’approbation
description: La délégation des demandes d’approbation vous permet de confier votre tâche d’approbation des demandes à une autre personne pendant une certaine période, par exemple si vous êtes en vacances et n’êtes pas au bureau.
author: Courtney
feature: Work Management, Digital Content and Documents
exl-id: 01b76dd5-98cb-4f0d-97ff-7e665f843a9c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/NaHz1Kof1NTCYBST3qhAy-K8BQZKvqOoI1VCEyA2yXM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b2851ec8394a87b9ea4c73950c170bcb73aeb2e1
workflow-type: tm+mt
source-wordcount: '1499'
ht-degree: 58%
---
# Déléguer une demande d’approbation

{{highlighted-preview}}

Vous pouvez déléguer temporairement le travail qui vous est confié pendant que vous n’êtes pas au bureau. Vous pouvez déléguer des affectations de tâches et d&#39;événements, ou vous pouvez déléguer des demandes d&#39;approbation. Cet article décrit comment déléguer des demandes d’approbation. Pour plus d&#39;informations sur la délégation des affectations de tâches et d&#39;événements, voir [Déléguer des tâches et des événements](../../manage-work/delegate-work/how-to-delegate-work.md).

Vous pouvez déléguer les types d’approbations suivants, quelle que soit la manière dont l’approbation vous a été affectée (directement, à une équipe dont vous êtes membre ou à votre fonction) :

* Approbations de projets
* Approbations de tâches
* Approbations de problèmes
* <span class="preview">Approbations de documents</span>

Vous ne pouvez pas déléguer l’approbation des feuilles de temps, des documents ou des épreuves. <span class="preview">Dans l&#39;environnement Aperçu, vous pouvez désormais déléguer les approbations de documents. </span>

>[!NOTE]
>
>Pour éviter toute incohérence avec les dates prévues pour la délégation des approbations, nous vous recommandons de faire correspondre le fuseau horaire de votre profil utilisateur à celui de votre planning. Pour plus d’informations, consultez les articles suivants :
>
>* [Créer un planning](../../administration-and-setup/set-up-workfront/configure-timesheets-schedules/create-schedules.md)
>* [Modifier le profil d’une personne](../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)
>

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
   <td> <p>Tous</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licence Adobe Workfront</p></td> 
   <td>
   <p>Léger ou supérieur</p>
   <p>Révision ou supérieur</p> 
   </td> 
  </tr> 
 </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Présentation de l’accès utilisateur aux approbations déléguées

Pendant la période d’approbation désignée, la personne à laquelle vous déléguez une demande d’approbation dispose des capacités suivantes :

* Peut approuver ou rejeter les demandes d’approbation existantes lorsqu’aucune décision n’a été prise.
* Peut approuver et refuser les nouvelles demandes d’approbation reçues au cours d’une période donnée.
* Bénéficie d’un accès en affichage aux objets en attente d’approbation.

  >[!NOTE]
  >
  >L’administration d’Adobe Workfront peut restreindre l’accès utilisateur à certains types d’objets. Lorsqu’une personne n’a pas accès à un type d’objet et qu’une approbation de ce type lui est déléguée, l’accès en affichage à l’objet ne lui est pas accordé. Toutefois, la personne peut toujours approuver ou refuser les demandes d’approbation à partir de la page **Accueil**, comme décrit dans la section [Approuver le travail](../../review-and-approve-work/manage-approvals/approving-work.md).\
  >Par exemple, la personne A appartient au groupe A. L’administration de Workfront a restreint les droits d’accès du groupe A de sorte que les personnes membres de ce groupe ne peuvent pas visualiser les tâches dans Workfront. Si une demande d’approbation de tâche est déléguée à la personne A, celle-ci ne peut pas voir la tâche à laquelle l’approbation est associée. Toutefois, la personne A peut approuver ou refuser la demande d’approbation à partir de la page d’accueil.

  Pour plus d’informations sur la façon dont l’administration de Workfront peut restreindre l’accès aux types d’objets dans la configuration, consultez la section [Créer ou modifier des niveaux d’accès personnalisés](../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md). 

Après l’arrêt ou l’annulation de la délégation d’approbation, la personne approbatrice :

* n’a plus accès à l’approbation du travail pour les éléments nécessitant une approbation ;
* continue d’avoir un accès en affichage aux éléments de travail.\
  Les personnes qui ont reçu un accès en affichage à des objets par le biais d’une délégation d’approbation conservent cet accès en affichage, même après l’arrêt ou l’annulation de la délégation d’approbation. Pour supprimer l’accès en affichage à tous les objets auxquels la personne avait accès pendant la période de délégation des approbations, vous devez accéder à l’objet et supprimer les droits d’accès directement au niveau de l’objet.

<div class="preview">

## Comprendre l’accès des utilisateurs et utilisatrices aux approbations de documents déléguées dans l’aperçu

Pendant la période de délégation, l’utilisateur auquel vous déléguez peut effectuer les opérations suivantes pour les approbations de vos documents :

* Prenez des décisions sur les demandes d’approbation et de révision de documents existants qui vous sont assignées, y compris les demandes sur lesquelles vous avez déjà pris une décision.
* Prenez des décisions sur les nouvelles demandes d’approbation et de révision de documents que vous recevez pendant la période de délégation.
* Affichez les documents en attente de votre approbation.
* Agissez à partir du widget Mes approbations, de la page de détails du document ou du panneau de résumé.

Il ne peut effectuer que les actions disponibles pour votre rôle :

* Si vous êtes un approbateur, il peut sélectionner Approuver, Approuver avec modifications ou Travail nécessaire.
* Si vous êtes un réviseur, il peut sélectionner Terminer la révision. Ils ne peuvent pas prendre de décisions d’approbation sur le document.

Les décisions prises par l’utilisateur comptent comme vos décisions, de sorte que les approbations de vos documents continuent de progresser pendant votre absence. À votre retour, vous pouvez revoir leurs décisions et les modifier ou les révoquer si nécessaire.

Dans le workflow d’approbation, les décisions déléguées affichent les deux noms, de sorte que vous puissiez voir qui a pris chaque décision en votre nom.

Une fois la délégation arrêtée, l’utilisateur ou l’utilisatrice auquel vous avez délégué les droits ne peut plus prendre ni modifier les décisions concernant les approbations de vos documents, y compris les révisions qu’il ou elle a déjà ouvertes. Ils conservent un accès en lecture seule aux documents auxquels ils ont eu accès par le biais de la délégation. Pour supprimer cet accès, supprimez-le de chaque document.

>[!IMPORTANT]
>
>Cela ne s’applique pas aux validations de BAT. Les approbations d&#39;épreuve ne peuvent pas être déléguées et les utilisateurs auxquels sont déléguées les approbations de document n&#39;ont pas accès aux approbations d&#39;épreuve.


</div>

## Déléguer vos approbations à une autre personne {#delegate-your-approvals-to-another-user}

Vous pouvez déléguer les types d’approbations suivants, quelle que soit la manière dont l’approbation vous a été affectée (directement, à une équipe dont vous êtes membre ou à votre fonction) :

* Approbations de projets
* Approbations de tâches
* Approbations de problèmes
* <span class="preview">Approbations de documents</span>

Vous ne pouvez pas déléguer l’approbation des feuilles de temps, des documents ou des épreuves. <span class="preview">Dans l&#39;environnement Aperçu, vous pouvez désormais déléguer les approbations de documents.</span>

Tenez compte des éléments suivants lorsque vous déléguez des approbations :

* Lorsque vous déléguez des approbations, toutes vos approbations sont déléguées. Vous ne pouvez pas déléguer des demandes d’approbation individuelles.
* Vous ne pouvez déléguer des approbations qu’à une seule personne, et non à plusieurs personnes en même temps.\
  Toutes les approbations pour tous les projets, tâches, événements et <span class="preview">documents</span> sont déléguées à l&#39;utilisateur que vous avez désigné.
* Au maximum 5 personnes peuvent déléguer des approbations à une même personne en même temps. Ainsi, une même personne ne peut pas être désignée comme approbatrice temporaire pour plus de 5 personnes en même temps.
* L&#39;activité concernant les validations s&#39;affiche dans l&#39;onglet Mises à jour > Activité du système . La personne qui délègue l’approbation et la personne à laquelle les approbations sont déléguées reçoivent toutes deux une notification par e-mail concernant l’activité d’approbation.


### Déléguer les approbations à partir de la zone d’Accueil


Pour déléguer des approbations à une autre personne, procédez comme suit :

1. Cliquez sur l’icône **[!UICONTROL Menu principal]** ![Menu principal](assets/main-menu-icon.png) dans le coin supérieur droit, puis cliquez sur **[!UICONTROL Accueil]**.
1. (Conditionnel) Cliquez sur **Personnaliser** pour ajouter le widget **Mes approbations**.
1. Accédez au widget Mes approbations, puis cliquez sur **Déléguer mes approbations**.

   >[!NOTE]
   >
   >Les administrateurs Workfront peuvent désactiver les délégations d’approbation dans la zone de configuration. Si les délégations d&#39;approbation sont désactivées, le bouton Déléguer les approbations ne s&#39;affiche pas.

   ![Déléguer les approbations dans l&#39;accueil](assets/delegate-approvals-home.png)

1. Spécifiez les informations suivantes dans la section Déléguer mes approbations :

   * **Nom** : commencez à saisir le nom de la personne à laquelle vous souhaitez déléguer des approbations, puis cliquez sur le nom lorsqu’il apparaît dans le menu déroulant.
   * **Date de début** : sélectionnez la date à laquelle les approbations doivent commencer à être transférées. Le transfert commence à 00 h 00 à la date que vous avez choisie.\
     La date de début doit être la date actuelle ou une date dans le futur.
   * **Date de fin** : effectuez l&#39;une des opérations suivantes :
     * Sélectionnez la date à laquelle les approbations cesseront d’être transférées. Le transfert se termine à 23 h 59 à la date que vous avez choisie.
     * Sélectionnez **Aucune date de fin** pour que Workfront délègue les approbations pour une durée indéfinie.

1. Cliquer sur **Enregistrer**.

### Déléguer les approbations à partir de votre profil utilisateur

1. Cliquez sur l’icône **Menu principal** > **votre nom** > **Congés** dans le panneau de gauche.
1. Cliquez sur **Déléguer les approbations**.

   >[!NOTE]
   >
   >Les administrateurs Workfront peuvent désactiver les délégations d’approbation dans la zone de configuration. Si les délégations d&#39;approbation sont désactivées, le bouton Déléguer les approbations ne s&#39;affiche pas.

1. Spécifiez les informations suivantes dans la section Déléguer mes approbations :

   * **Nom** : commencez à saisir le nom de la personne à laquelle vous souhaitez déléguer des approbations, puis cliquez sur le nom lorsqu’il apparaît dans le menu déroulant.
   * **Date de début** : sélectionnez la date à laquelle les approbations doivent commencer à être transférées. Le transfert commence à 00 h 00 à la date que vous avez choisie.\
     La date de début doit être la date actuelle ou une date dans le futur.
   * **Date de fin** : effectuez l&#39;une des opérations suivantes :
     * Sélectionnez la date à laquelle les approbations cesseront d’être transférées. Le transfert se termine à 23 h 59 à la date que vous avez choisie.
     * Sélectionnez **Aucune date de fin** pour que Workfront délègue les approbations pour une durée indéfinie.

## Mettre à jour ou arrêter une délégation d’approbation {#update-or-stop-an-approval-delegation}

1. Cliquez sur l’icône **[!UICONTROL Menu principal]** ![Menu principal](assets/main-menu-icon.png) dans le coin supérieur droit, puis cliquez sur **[!UICONTROL Accueil]**.
1. (Conditionnel) Cliquez sur **Personnaliser** pour ajouter le widget **Mes approbations**.

1. Accédez au widget Mes approbations, puis cliquez sur **Modifier la délégation**.
   ![Modifier les délégations](assets/edit-delegations.png)
<!--
   Or

   If your system or group administrator enabled task and issue delegation, click **Edit delegation**, then click **Delegate approvals**.
   -->

1. (Le cas échéant) Effectuez l’une des opérations suivantes :

   * Pour mettre à jour la délégation d’approbation existante : modifiez les informations affichées, puis cliquez sur **Enregistrer**.

   * Pour arrêter la délégation existante : cliquez sur **Arrêter la délégation**, puis sur **Arrêter la délégation** pour confirmer l’opération.

## Afficher les approbations déléguées {#view-delegated-approvals}

Vous ne pouvez afficher que les types de délégation d’approbation suivants dans le widget Mes approbations :

* Approbations de projets
* Approbations de tâches
* Approbations de problèmes
* <span class="preview">Approbations de documents</span>

Pour consulter les approbations déléguées :

1. Cliquez sur l’icône **[!UICONTROL Menu principal]** ![Menu principal](assets/main-menu-icon.png) dans le coin supérieur droit, puis cliquez sur **[!UICONTROL Accueil]**.
1. (Conditionnel) Cliquez sur **Personnaliser** pour ajouter le widget **Mes approbations**.
1. Dans le widget **Mes approbations**, cliquez sur le menu déroulant **Filtrer**, puis sur **Approbations déléguées**.\
   Toutes les approbations qui vous ont été déléguées sont répertoriées dans la liste. <span class="preview">Les approbations de document déléguées affichent le nom de l&#39;utilisateur qui vous les a déléguées.</span>
