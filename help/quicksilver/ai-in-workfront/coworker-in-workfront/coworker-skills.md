---
title: Compétences et capacités de Workfront dans CX Enterprise Coworker
content-type: reference
description: Découvrez les compétences et capacités disponibles pour Coworker dans Adobe Workfront.
author: Becky
feature: Get Started with Workfront
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
source-git-commit: 67d5ab98bdddbf4ed82724c2c0138d70ee3d2793
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 3%
---
# Compétences et capacités de Workfront dans CX Enterprise Coworker

>[!IMPORTANT]
>
>AI Assistant ne sera plus disponible après le 15 avril 2027.

Cet article répertorie les fonctionnalités et compétences actuellement disponibles pour CX Enterprise Coworker dans Workfront.

## Fonctionnalités

Vous trouverez ci-dessous les fonctionnalités générales de Coworker dans Workfront. Pour que Coworker propose un plan détaillé et mette en pause pour votre approbation avant qu&#39;il n&#39;agisse, activez le mode Plan dans la boîte de saisie de chat.

* **Rechercher et générer des rapports sur le travail.** Recherchez et répertoriez en langage simple les projets, tâches, événements, utilisateurs et portfolios.
* **Résumer le travail.** Résumer les projets, tâches et événements, y compris « la dernière semaine de ce projet ».
* **Créer et gérer le travail.** Créer, mettre à jour et supprimer des projets, des tâches et des affectations, y compris des projets créés à partir de modèles.
* **Gérer les validations.** Ajouter ou supprimer des participants et des étapes, définir des échéances, envoyer des rappels et créer ou appliquer des modèles d&#39;approbation.
<!--
Pushed to the Jan 7 release. Uncomment at release.
* **Make approval decisions.** Approve or reject approvals on your behalf.
* **Manage grouped approvals.** Create and update grouped approvals.
-->
* **Utilisation de la planification Workfront.** Interroger et gérer des enregistrements, des types d&#39;enregistrements et des vues, y compris avec Planning Designer.
* **Utiliser l&#39;espace d&#39;idéation (version bêta).** Réfléchissez à des idées, créez des mémoires de campagne et effectuez des recherches.
* **Répondre aux questions sur le produit.** Récupérez les instructions et les informations de référence de la documentation de Workfront.
* **Travailler dans Adobe.** Accédez à d’autres produits Adobe à partir du panneau de droite ou accédez à l’interface complète de Coworker.
* **Respectez les autorisations.** Limitez les actions à ce que vous êtes déjà autorisé à faire dans Workfront, avec un accès en lecture seule par défaut.

## Compétences

Les capacités couvertes par ces compétences sont disponibles dans Coworker via l’interface de conversation, et vous n’avez pas besoin d’appeler directement ces compétences. Cependant, si vous souhaitez appeler directement les compétences, vous pouvez le faire dans le panneau Collègue en saisissant une barre oblique `/` et en saisissant le nom de la compétence.

Pour obtenir des exemples d&#39;invites, consultez les invites de l&#39;article [Utiliser le serveur MCP Adobe Workfront](/help/quicksilver/ai-in-workfront/workfront-mcp-server/use-workfront-mcp-server.md).

* [Compétences en planification Workfront](#workfront-planning-skills)
* [Compétences Workfront](#workfront-skills)

### Compétences en planification Workfront

* [Architecte de solution Workfront Planning](#workfront-planning-solution-architect)
* [Gestion de la planification Workfront](#manage-workfront-planning)
* [Compétences en espace d’idéation (version bêta)](#ideation-space-beta-skills)

#### Architecte de solution Workfront Planning

Nom : `wf-planning-solution-architect`

Cette compétence peut répondre aux questions liées à la planification Workfront, notamment, mais sans s’y limiter :

* Conception de Workspace
* Syntaxe des champs de formule
* Filtrage des API
* Connexions d’enregistrement
* Options d’automatisation
* Rapports
* Accès et autorisations
* Intégrations
* Limites de produit par niveau de prix

#### Gestion de la planification Workfront

Nom : `manage-workfront-planning`

Cette compétence interroge et gère les objets Workfront Planning tels que :

* Espaces de travail
* Sections
* Types d’enregistrements
* Champs
* Vues
* Enregistrements
* Règles métier

#### Compétences en espace d’idéation (version bêta)

>[!NOTE]
>
>L’espace d’idéation est actuellement disponible en version bêta en tant que fonctionnalité supplémentaire dans Workfront Planning.
>
>Pour plus d&#39;informations sur l&#39;espace d&#39;idéation, consultez [Prise en main de l&#39;espace d&#39;idéation pour Adobe Workfront Planning](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md).

L’espace d’idéation est une fonctionnalité d’idéation stratégique optimisée par l’IA d’Adobe, directement intégrée à Workfront Planning. Il fournit aux équipes marketing un point de départ structuré et fondé sur des données pour la stratégie de campagne, en remplaçant la recherche manuelle et les conjectures par des résumés générés par l’IA, ancrés dans l’historique réel des performances d’une organisation.

Coworker dispose de diverses compétences pour travailler avec l’espace Workfront Planning Ideation. Elles couvrent des actions telles que :

<!--list duplicated in: help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-prompts-and-best-practices.md-->

* Idéation de campagne — Réfléchissez et générez des cartes d&#39;idées sur la zone de travail pour les campagnes et d&#39;autres sujets, à l&#39;aide des documents sources ci-joints et d&#39;autres sources. Il s’agit du principal point de départ de l’idéation.
* Conversation de campagne - Parcourez les idées de campagne de manière conversationnelle dans l’application Espace d’idéation.
* Résumé de campagne : créez et affinez un résumé de campagne structuré, avec des mécanismes de sécurisation pour qu’il reste complet et bien suivi.
* Questions/réponses sur le document : posez des questions sur les documents que vous avez joints à votre session d’idéation.
* Recherche — Ajoutez la recherche pour éclairer votre idéation sur la toile.
* Invites de démarrage — Recevez des invites suggérées pour lancer ou développer votre idée.
* Ouvrir la zone de travail — Lancez ou plongez dans une zone de travail Espace d&#39;idéation (utilisée lorsque vous commencez une conversation régulière en dehors de l&#39;application).

### Compétences Workfront

* [Gestion des objets Workfront](#manage-workfront-objects)
* [Données Query Workfront](#query-workfront-data)

#### Gestion des objets Workfront

Nom : `manage-workfront-objects`

Cette compétence permet de créer et de mettre à jour des projets, tâches, événements, portefeuilles et programmes Workfront. Voici quelques exemples sans s’y limiter :

* Création d’un projet
* Ajouter une tâche
* Définition des dates prévues
* Attribution d’une tâche

#### Données Query Workfront

Nom : `query-workfront-data`

Cette compétence recherche des objets Workfront, les répertorie et génère des rapports à leur sujet. Voici quelques exemples de ces objets Workfront, mais la liste n’est pas complète :

* Projets
* Tâches
* Problèmes
* Utilisateurs et utilisatrices
* Portefeuilles



