---
user-type: administrator
product-area: system-administration;setup
title: Spécialiste de production
description: Découvrez comment le spécialiste de la production, un collaborateur ou une collaboratrice de l’IA préconfiguré(e), redimensionne les images chargées selon les spécifications dans la description de la tâche.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 8%
---
# Spécialiste de production

<div class="preview">Les informations de cette page font référence à des fonctionnalités qui ne sont pas encore généralement disponibles. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients.</div>

Le spécialiste de la production est un collaborateur IA préconfiguré qui produit des images dans toutes les tailles dont vous avez besoin, de sorte que les concepteurs n’aient pas à les redimensionner manuellement. Il redimensionne les images chargées aux spécifications de la description de la tâche.

Pour plus d’informations sur les collaborateurs d’IA préconfigurés, consultez [Configurer des collaborateurs d’IA préconfigurés](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] paquet</td> 
   <td><p>Select, Prime ou Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licence</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Configurations des niveaux d’accès</td> 
   <td><p>Pour configurer le spécialiste de la production, vous devez être administrateur [!UICONTROL System Administrator] ou administrateur de groupe.</p><p>Aucun niveau d’accès particulier n’est requis pour utiliser le spécialiste de la production.</p></td> 
  </tr> 
  </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Conditions préalables

<!--
becky check me: Added the Firefly entitlement and credits and Coworker prerequisites from the Slack thread in #ai-collaborators (Dec 11). Confirm the wording of "Firefly entitlement and credits", which is not used elsewhere in the docs.
-->

* Le spécialiste de la production doit être activé par un administrateur Workfront avant de pouvoir être utilisé.
* Votre entreprise doit utiliser la nouvelle expérience Documents. Pour plus d’informations, voir [Présentation de l’espace de stockage dans le cloud Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Votre organisation doit disposer d’un droit Adobe Firefly et de crédits Adobe Firefly.
* Adobe CX Coworker doit être activé pour votre organisation. Pour plus d’informations, consultez [Présentation de CX Enterprise Coworker dans Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Vous devez disposer de crédits CX Enterprise Coworker suffisants pour effectuer les opérations utilisées par le spécialiste de la production.

## Configuration du spécialiste de la production

Pour activer le spécialiste de la production :

{{step-1-to-setup}}

1. Dans le volet de navigation de gauche, cliquez sur **Collaborateurs AI**.
1. Cliquez sur **Nouveau collaborateur** dans le coin supérieur droit de l&#39;écran.
1. Sur la page **Ajouter un collaborateur**, dans la zone **Prêt à l’emploi**, activez le bouton (bascule) **Spécialiste de production**.

Pour plus d&#39;informations sur la page Ajouter un collaborateur, voir [Configurer un collaborateur dans l&#39;environnement de prévisualisation](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Utilisation du spécialiste de la production

Pour demander au spécialiste de la production de créer des versions redimensionnées d’une ou de plusieurs images :

1. Créez une tâche.
1. Dans le champ **Description** de la tâche, saisissez les dimensions de chaque image et tout autre détail dont le spécialiste de la production a besoin.
1. Dans la zone **Documents** de la tâche, joignez l&#39;image ou les images à redimensionner.
1. Utilisez l’une des méthodes suivantes :

   * Affectez le spécialiste de la production à la tâche. Pour plus d&#39;informations sur l&#39;affectation d&#39;un collaborateur à une tâche, voir [Utiliser des agents de travail](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).
   * Dans la zone **Mises à jour** de la tâche, saisissez **@**, sélectionnez le spécialiste de la production, puis soumettez la mise à jour.

   Le spécialiste de la production prend entre 3 et 5 minutes pour s’exécuter et publie son statut dans la zone des Mises à jour.

1. (Sous condition) Si le spécialiste de la production a besoin de plus d’informations, il les publie dans la zone Mises à jour. Répondez à la publication avec les informations demandées.

   Les spécialistes de la production répertorient les modifications prévues des images dans la zone Mises à jour .

   Le spécialiste de la production crée ensuite des versions redimensionnées de l’image jointe aux tailles répertoriées dans la tâche.
