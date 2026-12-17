---
product-area: documents
navigation-topic: approvals
title: Gestion des modèles d’approbation
description: Vous pouvez modifier, partager et supprimer des modèles d’approbation après leur création.
author: Courtney
feature: Work Management, Digital Content and Documents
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
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4ba3c56fa21597952e3b9a13afa373e51b659772
workflow-type: tm+mt
source-wordcount: '506'
ht-degree: 24%
---
# Gestion des modèles d’approbation

Après avoir créé un modèle d’approbation, vous pouvez le modifier, le partager ou le supprimer. Les administrateurs et administratrices système peuvent également modifier, supprimer et supprimer en bloc tout modèle dans le compte, quelle que soit la personne qui l’a créé ou partagé.

>[!IMPORTANT]
>
>Le contenu de cet article fait référence à la fonctionnalité d’approbation de document mise à jour, disponible uniquement pour des comptes spécifiques. Pour plus d’informations sur les processus d’approbation standard, reportez-vous aux articles répertoriés dans la section [Approbations de travail](/help/quicksilver/review-and-approve-work/manage-approvals/manage-approvals.md).

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Package Adobe Workfront</td> 
   <td><p>Tout package Workfront pour gérer les approbations à l’aide du stockage Workfront hérité</p>
<p>Tout package de workflow pour gérer les validations à l’aide de l’espace de stockage dans le cloud Adobe</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licence Adobe Workfront</td> 
   <td> <p>Standard</p> 
   <p>Plan</p>
   </td> 
  </tr> 
 </tbody> 
</table>

Pour plus de détails sur les informations contenues dans ce tableau, consultez [Conditions d’accès préalables dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Modifier un modèle

Pour modifier un modèle :

1. Dans le panneau de gauche, cliquez sur **Révision et approbation** > **Modèles d’approbation**.
1. Select la case à cocher en regard du modèle à modifier. Une barre s’affiche au bas de la page.
1. Dans la barre, cliquez sur **Modifier**.
1. Mettez à jour le modèle si nécessaire.
1. Cliquer sur **Enregistrer**.

Vous pouvez modifier les modèles que vous avez créés. Les administrateurs et administratrices système peuvent modifier n’importe quel modèle dans le compte, quelle que soit la personne qui l’a créé.

## Partager un modèle

Par défaut, un modèle n’est visible que par vous, son créateur ou sa créatrice. Vous pouvez le partager avec des utilisateurs spécifiques ou avec tous les membres de votre organisation afin qu’ils puissent l’afficher, le modifier et l’utiliser lorsqu’ils demandent une approbation.

Pour partager un modèle :

1. Dans le panneau de gauche, cliquez sur **Révision et approbation** > **Modèles d’approbation**.
1. Select la case à cocher en regard du modèle que vous souhaitez partager. Une barre s’affiche au bas de la page.
1. Dans la barre, cliquez sur **Partager**. La boîte de dialogue **Partager le modèle d’approbation** s’ouvre.
1. Cliquez sur le menu déroulant Partage , puis sélectionnez l’une des options suivantes :

   <table>
   <tr>
   <td><strong>Partagé avec tout le monde</strong></td>
   <td>Tous les utilisateurs et utilisatrices de votre organisation peuvent afficher et utiliser le modèle.</td>
   </tr>
   <tr>
   <td><strong>Accessible par les personnes invitées uniquement</strong></td>
   <td>Seuls vous et les utilisateurs que vous ajoutez pouvez afficher, modifier et utiliser le modèle. Il s’agit de la valeur par défaut pour les nouveaux modèles.</td>
   </tr>
   </table>

1. Si vous avez sélectionné **Seules les personnes invitées peuvent accéder**, sous **Accorder l&#39;accès au modèle d&#39;approbation à**, utilisez le champ **Rechercher des personnes** pour ajouter les utilisateurs auxquels vous souhaitez accorder l&#39;accès.
1. Cliquez sur **Partager**.

La colonne **Partagé avec** de la liste Modèles d&#39;approbation indique qui a accès à chaque modèle. Vous êtes toujours répertorié comme le créateur du modèle et ne pouvez pas être supprimé.

## Supprimer un modèle

Vous pouvez supprimer un modèle que vous avez créé. Les administrateurs système peuvent supprimer ou supprimer en bloc n’importe quel modèle du compte, y compris les modèles créés par d’autres administrateurs système, quels que soient les paramètres de partage.

Pour supprimer un ou plusieurs modèles :

1. Dans le panneau de gauche, cliquez sur **Révision et approbation** > **Modèles d’approbation**.
1. Select la case à cocher en regard d’un ou de plusieurs modèles.
1. Dans la barre située au bas de la page, cliquez sur **Supprimer**, puis confirmez la suppression.

>[!WARNING]
>
>La suppression d’un modèle est permanente. Si vous êtes administrateur système, votre sélection peut inclure des modèles que vous ne possédez pas. Examinez attentivement la liste avant de confirmer, en particulier lorsque vous supprimez plusieurs modèles à la fois.
