---
user-type: administrator
product-area: system-administration;setup
title: Outil de résumé de contexte
description: Découvrez comment Context Summarizer, un collaborateur IA préconfiguré, résume les modifications apportées à un enregistrement Workfront Planning et publie le résumé dans les projets connectés de cet enregistrement.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '386'
ht-degree: 11%
---
# Outil de résumé de contexte

<div class="preview">Les informations de cette page font référence à des fonctionnalités qui ne sont pas encore généralement disponibles. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients.</div>

Context Summarizer est un collaborateur IA préconfiguré qui synthétise les modifications apportées à un enregistrement Workfront Planning et publie le résumé dans les projets connectés à cet enregistrement. Chaque fois que vous récapitulez l&#39;enregistrement Planning, l&#39;objet connecté reçoit une mise à jour concernant les modifications. Les informations succinctes circulent ainsi en aval, de sorte que le contexte ne se perde pas entre Workfront Planning et Workfront.

Pour plus d’informations sur les collaborateurs d’IA préconfigurés, consultez [Configurer des collaborateurs d’IA préconfigurés](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] paquet</td> 
   <td><p>Tout package de workflow et tout package Planning</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licence</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Configurations des niveaux d’accès</td> 
   <td><p>Vous devez être administrateur [!UICONTROL System Administrator] ou administrateur de groupe pour activer le récapitulatif contextuel.</p></td> 
  </tr> 
  </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Conditions préalables

* L&#39;outil de synthèse de contexte doit être activé avant de pouvoir être utilisé.

  Pour obtenir des instructions, voir [Connexion des enregistrements](/help/quicksilver/planning/records/connect-records.md)
* Un objet Workfront doit être connecté à un enregistrement Workfront Planning pour que l&#39;outil de synthèse contextuelle puisse mettre à jour cet objet avec les modifications apportées à l&#39;enregistrement.
* Adobe CX Coworker doit être activé pour votre organisation. Pour plus d’informations, consultez [Présentation de CX Enterprise Coworker dans Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Vous devez disposer de crédits CX Enterprise Coworker suffisants pour effectuer les opérations utilisées par le récapitulatif contextuel.

## Activation du récapitulatif du contexte

Pour activer l&#39;outil de synthèse des contextes :

{{step-1-to-setup}}

1. Dans le volet de navigation de gauche, cliquez sur **Collaborateurs AI**.
1. Cliquez sur **Nouveau collaborateur** dans le coin supérieur droit de l&#39;écran.
1. Sur la page **Ajouter un collaborateur**, dans la zone **Prêt à l&#39;emploi**, activez le bouton bascule **Résumeur de contexte**.

Pour plus d&#39;informations sur la page Ajouter un collaborateur, voir [Configurer un collaborateur dans l&#39;environnement de prévisualisation](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Utiliser le récapitulatif du contexte

{{step1-to-planning}}

1. Cliquez sur l’espace de travail dont vous souhaitez connecter les enregistrements.

   L’espace de travail s’ouvre et les types d’enregistrements s’affichent sous forme de cartes.
1. Cliquez sur la vignette d’un type d’enregistrement pour ouvrir la page du type d’enregistrement.
1. Cochez la case en regard de l&#39;enregistrement que vous souhaitez synthétiser.
1. Cliquez sur **Résumer les mises à jour** dans la barre bleue en bas de l&#39;écran.

Le résumé, y compris les modifications apportées depuis le dernier résumé, s’affiche dans la zone Mises à jour de l’objet Workfront.
