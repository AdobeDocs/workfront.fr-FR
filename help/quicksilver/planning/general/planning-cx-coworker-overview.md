---
title: Présentation d’Adobe Workfront Planning CX Enterprise Coworker
description: Vous pouvez utiliser CX Enterprise Coworker dans Workfront Planning pour effectuer des actions similaires aux enregistrements et autres objets de Planning que vous effectueriez normalement dans l'interface. Les commandes de l’utilisateur et l’exécution par l’IA de ces commandes fonctionnent ensemble pour s’assurer que les modifications apportées par l’IA sont reflétées avec précision dans votre environnement.
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1165'
ht-degree: 7%
---

# Présentation d’Adobe Workfront Planning CX Enterprise Coworker

<!--replaced information from the AI Assistant for Planning article with CX Enterprise Coworker-->

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

CX Enterprise Coworker est une interface conversationnelle qui vous permet de décrire un objectif en langage clair, puis de planifier, d’exécuter et de valider le travail sur l’ensemble de votre planification Workfront et d’autres systèmes Adobe connectés avant de le ramener pour approbation.

Coworker préserve tout ce qu’a fait AI Assistant tout en ajoutant des fonctionnalités de bout en bout plus puissantes dans une nouvelle expérience plein écran et le rail de droite de Workfront.

Il fonctionne dans le cadre des contrôles d’accès au niveau des produits de votre entreprise. Les utilisateurs ne peuvent donc effectuer que les actions qu’ils sont déjà autorisés à effectuer dans Workfront, avec un accès en lecture seule par défaut et un accès en écriture contrôlé par les administrateurs Workfront.

Coworker utilise les fonctionnalités du serveur Workfront MCP pour effectuer des actions en votre nom. Pour plus d’informations, voir [Compétences Workfront dans CX Enterprise Coworker](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-skills.md).

>[!IMPORTANT]
>
>Les collaborateurs ne sont actuellement pas disponibles pour les organisations des secteurs de la santé, de la finance ou de certains autres secteurs disposant de données sensibles. AI Assistant est disponible pour ces organisations si elles ont accepté l’accord AI avant le lancement du CX Enterprise Coworker.
> 
>À partir de septembre 2026, AI Assistant passera à CX Enterprise Coworker, une interface de conversation permettant d’effectuer le travail.
>
>AI Assistant ne sera plus disponible après le 15 avril 2027.
>Pour plus d&#39;informations sur Coworker, voir [Présentation de CX Enterprise Coworker dans Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
>
>Pour plus d’informations sur l’assistant AI, consultez la [présentation de l’assistant AI](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md).


## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Packages Adobe Workfront</p></td> 
   <td> 
<p>Tout Workfront ou workflow avec un package Planning</p>
Ou
<p>Tout package Planning lorsqu’il est acheté en tant que produit autonome</p>
   </td> </tr>
 <tr> 
   <td role="rowheader"><p>Licence Adobe Workfront</p></td> 
   <td><p>Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Licence Adobe Planning</p></td> 
   <td><p>Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Configuration du niveau d’accès</p></td> 
   <td>  
  <p>Votre administrateur doit effectuer les opérations suivantes pour autoriser l'accès à un collègue dans Planning :</p>
   <ul>
   <li><p>Ajoutez des types de licence Workflow et Planning à votre niveau d'accès lorsque vous disposez à la fois d'un package Workflow et Planning</p></li>
  <li><p>Désélectionnez Désactiver le panneau Collègue dans le paramètre Workfront dans votre niveau d’accès. Elle est sélectionnée par défaut.</p></li></ul>
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Autorisations d’objet</p></td> 
   <td>   <p>Gérer des autorisations relatives à un espace de travail</a> </p>  
   <p>L’administration système a accès à tous les espaces de travail, y compris ceux qu’elle n’a pas créés.</p>  </td> 
  </tr>

<tr> 
   <td role="rowheader"><p>Paramètres système</p></td> 
   <td>   <p>Votre administrateur Workfront doit sélectionner les outils MCP Lecture seule et Écriture seule dans les Préférences système de la Configuration. Les outils MCP en lecture seule sont sélectionnés par défaut.</p> 
    </td> 
  </tr> 
</tbody> 
</table>

Pour plus d’informations sur les exigences d’accès à Workfront, consultez [Exigences d’accès dans la documentation de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Considérations pour les collègues

* Un collègue doit être activé pour votre organisation avant d’être disponible pour les utilisateurs de votre entreprise.

  Pour plus d’informations, voir [Présentation de CX Enterprise Coworker dans Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

* Une fois que Workfront a activé l’agent pour votre instance Workfront, il est disponible pour l’administrateur Workfront principal qui peut l’activer pour votre organisation. Pour plus d&#39;informations, voir [Configurer les préférences système](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

* L’administrateur Workfront doit également activer Coworker pour vous, dans votre niveau d’accès. Pour plus d&#39;informations, voir [Créer et modifier des niveaux d&#39;accès](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md).

* Un collègue travaille avec des informations et des objets qui se trouvent dans Workfront ou Workfront Planning et auxquels vous avez accès. Dans le rail de droite Planification, le panneau Collègue fonctionne dans le contexte de l’espace de travail, du type d’enregistrement ou de la page d’enregistrement que vous avez ouvert.

* Les actions effectuées par Coworker dans la zone Planning s’inscrivent dans le cadre de vos autorisations Workfront Planning et de votre niveau d’accès Workfront. Pour plus d’informations, voir les articles suivants :

  * [Vue d’ensemble du partage d’autorisations dans Adobe Workfront Planning](/help/quicksilver/planning/access/sharing-permissions-overview.md)
  * [Vue d’ensemble du type de licence lors de l’utilisation de la planification Adobe Workfront](/help/quicksilver/planning/access/license-type-overview.md)

* Les modifications apportées par un collègue au nom de l’utilisateur sont suivies dans le panneau Historique de l’enregistrement.

* Les actions effectuées par Coworker sont permanentes et peuvent être irréversibles. Par exemple, la suppression d’un champ est irréversible. Passez en revue toutes les actions proposées par votre collègue avant de les accepter.

* Lors de la création, de la mise à jour ou de la suppression d&#39;un objet par l&#39;intermédiaire de Coworker, Coworker affiche les actions prévues et demande confirmation. Vous pouvez ensuite confirmer ou annuler les actions.

## Fonctionnalité actuellement disponible pour un collègue dans Workfront Planning

Actuellement, Coworker est disponible dans la zone Planification de Workfront et utilise un ensemble de compétences pour accéder aux informations et les manipuler pour les objets Planification. Pour plus d&#39;informations, voir [Compétences Workfront dans CX Enterprise Coworker](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-skills.md).

Vous pouvez utiliser un collègue pour effectuer les actions suivantes :

* Rechercher des enregistrements. Vous pouvez effectuer une recherche en fonction des informations contenues dans n’importe quel champ d’enregistrement.
* Créer des enregistrements. Un identifiant avec un lien vers le nouvel enregistrement s’affiche une fois l’enregistrement créé. Vous pouvez spécifier les champs que vous souhaitez mettre à jour pendant le processus de création, tels que les dates ou la description.
* Créez des enregistrements basés sur un document que vous téléchargez. Workfront prend en charge les formats de document suivants à joindre à Coworker :

  PPTX, PDF, DOCX, XLSX, PPT, DOC, TXT et la plupart des formats d’image
* Mettre à jour les champs des enregistrements affichés à l’écran
* Supprimer, dupliquer ou restaurer des enregistrements
* Lier des enregistrements à d&#39;autres enregistrements
* Afficher l&#39;historique des modifications d&#39;un enregistrement
* Importer 10 000 enregistrements ou plus en joignant un fichier Excel à Coworker
* Créer et gérer les règles métier


## Localiser un collègue dans Workfront Planning

Vous pouvez localiser Coworker dans les zones suivantes de Workfront Planning :

* La barre de navigation principale, dans le coin supérieur droit de l’écran.
* Dans la zone des détails d’un enregistrement lorsque vous l’ouvrez dans un nouvel onglet.

## Accéder à un collègue dans la zone Planning

1. Connectez-vous à Workfront, puis cliquez sur l’icône **Menu principal** ![Menu principal Lignes](assets/lines-main-menu.png) dans le coin supérieur gauche, puis cliquez sur **Planification**.

   La zone Planification s’ouvre.

   Recherchez l’icône **Collègue** ![Icône Collègue](assets/coworker-icon.png) dans le coin supérieur droit de la page ou passez aux étapes ci-dessous.

1. Effectuez l’une des opérations suivantes :

* Cliquez sur une carte **espace de travail**.
* Cliquez sur une carte de type **enregistrement**.
* Cliquez sur un **enregistrement** pour ouvrir la page **Détails** de l’enregistrement, puis cliquez sur l’icône **Ouvrir dans un nouvel onglet** ![Ouvrir dans un nouvel onglet](assets/open-workspace-on-new-tab-icon.png) .

1. Cliquez sur l’icône **Collègue** ![Icône Collègue](assets/coworker-icon.png) dans le coin supérieur droit de l’écran.

1. Dans l’espace prévu à cet effet, commencez à saisir des commandes pour Coworker, puis cliquez sur Entrée lorsque vous avez terminé.

   ![Panneau Collègue avec boîte de commande vide](assets/cx-coworker-right-rail.png)

   Par exemple, vous pouvez saisir l’une des valeurs suivantes :

   * Créez un espace de travail et nommez-le « Équipe marketing ».
   * Créez une campagne et un type d’enregistrement Personas dans cet espace de travail.
   * Créez un enregistrement de campagne appelé Summer Sale 2026
   * Mettez à jour le champ Budget dans l’enregistrement Campagne d’été sur 75 000 $
   * Supprimez l’enregistrement de la campagne nommé Ancienne promotion
   * Restaurer la campagne que j’ai supprimée accidentellement

   >[!TIP]
   >
   >Assurez-vous que votre administrateur Workfront a activé les outils MCP en écriture seule dans vos préférences système avant de demander à un collègue d’effectuer des actions de modification sur les objets.

   Un indicateur visuel s’affiche pendant que Coworker traite les commandes, définissant les attentes en matière de temps de réponse.

   Après avoir reçu une réponse réussie, suivez les liens fournis ou notez les modifications sur la gauche.


1. (Facultatif) Cliquez sur l’icône **Développer le plein écran** ![Icône Développer le plein écran](assets/expand-full-screen-icon.png) pour ouvrir la zone de conversation Collègues dans un onglet de navigateur complet.


