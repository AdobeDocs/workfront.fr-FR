---
user-type: administrator
product-area: system-administration;setup
title: Comparateur de versions
description: Découvrez comment le comparateur de versions, un collaborateur IA préconfiguré, compare la dernière version d’un document à la version précédente et ajoute des commentaires avec un résumé des modifications.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 8%
---
# Comparateur de versions

<div class="preview">Les informations de cette page font référence à des fonctionnalités qui ne sont pas encore généralement disponibles. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients.</div>

Le comparateur de versions est un collaborateur IA préconfiguré qui compare deux versions d’un document afin que les équipes de projet puissent déplacer le contenu plus rapidement au lieu de repérer les différences manuellement. Il compare la dernière version du document à la version précédente et ajoute un résumé des modifications.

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
   <td><p>Pour configurer le comparateur de versions, vous devez être administrateur système [!UICONTROL] ou administrateur de groupe.</p><p>Aucun niveau d’accès particulier n’est requis pour utiliser le comparateur de versions.</p></td> 
  </tr> 
  </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Conditions préalables

* Le comparateur de versions doit être activé par un administrateur Workfront avant de pouvoir être utilisé.
* Votre entreprise doit utiliser la nouvelle expérience Documents. Pour plus d’informations, voir [Présentation de l’espace de stockage dans le cloud Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Adobe CX Coworker doit être activé pour votre organisation. Pour plus d’informations, consultez [Présentation de CX Enterprise Coworker dans Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Vous devez disposer de crédits CX Enterprise Coworker suffisants pour effectuer les opérations utilisées par le comparateur de versions.

## Configuration du comparateur de versions

**Exigence :** Le document doit avoir plusieurs versions.

Pour activer le comparateur de versions :

{{step-1-to-setup}}

1. Dans le volet de navigation de gauche, cliquez sur **Collaborateurs AI**.
1. Cliquez sur **Nouveau collaborateur** dans le coin supérieur droit de l&#39;écran.
1. Sur la page **Ajouter un collaborateur**, dans la zone **Prêt à utiliser**, activez le bouton bascule **Comparateur de versions**.

Pour plus d&#39;informations sur la page Ajouter un collaborateur, voir [Configurer un collaborateur dans l&#39;environnement de prévisualisation](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Utiliser le comparateur de versions

Pour comparer les versions d’un document :

1. Dans une liste de documents, sélectionnez le document dont vous souhaitez comparer les versions.
1. Dans la barre bleue située en bas de l&#39;écran, cliquez sur **Comparer des versions**.

   >[!NOTE]
   >
   >Vous devrez peut-être cliquer sur l’icône **Plus** (trois points) dans la barre pour afficher l’option **Comparer les versions**.

Le comparateur de versions commente la zone **Mises à jour** avec un bref résumé des modifications.
