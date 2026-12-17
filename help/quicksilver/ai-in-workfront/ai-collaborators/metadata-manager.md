---
user-type: administrator
product-area: system-administration;setup
title: Responsable des métadonnées
description: Découvrez comment le gestionnaire de métadonnées, un collaborateur IA préconfiguré, suggère des métadonnées d’image pouvant faire l’objet de recherches, puis les applique après approbation de l’utilisateur.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '448'
ht-degree: 7%
---
# Responsable des métadonnées

<div class="preview">Les informations de cette page font référence à des fonctionnalités qui ne sont pas encore généralement disponibles. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients.</div>

Le gestionnaire de métadonnées est un collaborateur IA préconfiguré qui aide les équipes marketing à rechercher, baliser et étiqueter des documents pendant que le travail est en cours, et non plus à un stade ultérieur du processus. Il suggère des métadonnées d’image pouvant faire l’objet de recherches, puis les applique après approbation de l’utilisateur.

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
   <td><p>Pour configurer le gestionnaire de métadonnées, vous devez être administrateur [!UICONTROL System Administrator] ou administrateur de groupe.</p><p>Aucun niveau d’accès particulier n’est requis pour utiliser le gestionnaire de métadonnées.</p></td> 
  </tr> 
  </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Conditions préalables

* Un administrateur Workfront doit activer le gestionnaire de métadonnées pour pouvoir l’utiliser.
* Votre entreprise doit utiliser la nouvelle expérience Documents. Pour plus d’informations, voir [Présentation de l’espace de stockage dans le cloud Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Adobe CX Coworker doit être activé pour votre organisation. Pour plus d’informations, consultez [Présentation de CX Enterprise Coworker dans Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Vous devez disposer de crédits CX Enterprise Coworker suffisants pour effectuer les opérations utilisées par le gestionnaire de métadonnées.

## Configuration du gestionnaire de métadonnées

Pour activer le gestionnaire de métadonnées :

{{step-1-to-setup}}

1. Dans le volet de navigation de gauche, cliquez sur **Collaborateurs AI**.
1. Cliquez sur **Nouveau collaborateur** dans le coin supérieur droit de l&#39;écran.
1. Sur la page **Ajouter un collaborateur**, dans la zone **Prêt à l’emploi**, activez le bouton bascule **Gestionnaire de métadonnées**.

Pour plus d&#39;informations sur la page Ajouter un collaborateur, voir [Configurer un collaborateur dans l&#39;environnement de prévisualisation](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Utilisation du gestionnaire de métadonnées

Le Gestionnaire de métadonnées est disponible lorsque vous téléchargez un document. Les utilisateurs doivent le déclencher à partir de la barre d’outils.

Pour générer des métadonnées :

1. Accédez à la liste des documents qui contiennent les documents pour lesquels vous souhaitez générer des métadonnées.
1. Cliquez sur pour sélectionner chaque document pour lequel vous souhaitez générer des métadonnées.
1. Dans la barre bleue située en bas de l’écran, cliquez sur **Générer des métadonnées**.

   Des métadonnées sont générées pour les documents. Le gestionnaire de métadonnées joint un formulaire personnalisé au document et ajoute une mise à jour au document décrivant les métadonnées qui ont été ajoutées.

   En outre, un commentaire est publié dans la zone Mises à jour de l’objet parent auquel les documents appartiennent. Cette mise à jour répertorie les liens vers les documents concernés et les balises de l’utilisateur qui a exécuté la génération des métadonnées.

1. Affichez les métadonnées publiées dans la mise à jour du document.

1. Pour ajuster ou affiner les métadonnées, répondez à la mise à jour publiée sur le document. Le gestionnaire de métadonnées réagira en fonction de votre réponse.

