---
title: Prise en main d’Espace d’idéation pour la planification Adobe Workfront
description: Adobe Workfront Planning offre désormais une fonctionnalité supplémentaire pour identifier avant de lancer vos campagnes. Tirez parti de la puissance de l’IA pour transformer les données et les entrées directes en plans tangibles et donner aux équipes un point de départ éclairé au lieu d’une page vierge.
author: Alina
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
source-wordcount: '1588'
ht-degree: 2%
---

# Prise en main de l’espace d’idéation pour Adobe Workfront Planning

<!--
Should we add a new Feature to ExL for "Strategic Ideation"?
-->

<!--
information in this article come from this document, in addition to my notes for this project up to August 31, 2026:
https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B513DE769-B70B-4040-8C9E-6A9B8E3167BB%7D&file=getting-started-catalyze.docx&action=default&mobileredirect=true
-->

<span class="preview">Les informations de cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de façon générale. Il est disponible uniquement dans le cadre du programme **Beta Espace d’idéation**. </span>\
</span>

>[!IMPORTANT]
>
>Les informations de cet article se rapportent à Adobe Workfront Planning. Votre société doit acheter un package Planning supplémentaire pour accéder à Workfront Planning.
>
>La fonctionnalité décrite ici n’est pas disponible si votre entreprise a acheté Workfront Planning en tant que produit autonome.
>
>Pour obtenir des informations générales sur Workfront Planning, consultez [Prise en main d’Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>

<!--
Future - when they make it available in Planning: replace the above with this OR ... insert the snippet:

>[!IMPORTANT]
>
>The information in this article refers to Adobe Workfront Planning which your organization can purchase either as an Adobe Workfront package or a standalone product. 
>
>Not all capabilities included in the Planning package are available to Workfront Planning when it is purchased as a standalone product. 
>
>For general information about Workfront Planning, see [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>For information about Workfront Planning as a standalone product, see [Get started with Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/planning-sta-overview.md). 
>
-->

L’espace d’idéation Adobe est une fonctionnalité d’idéation stratégique optimisée par l’IA d’Adobe, directement intégrée à Workfront Planning. Il fournit aux équipes marketing un point de départ structuré et fondé sur des données pour la stratégie de campagne, en remplaçant la recherche manuelle et les conjectures par des résumés générés par l’IA, ancrés dans l’historique réel des performances d’une organisation.

Accessible uniquement à partir de Workfront Planning ou du menu principal de Workfront, l’espace d’idéation se trouve tout au début du cycle de vie de la campagne, avant la planification, la production et la diffusion. Il se diffuse directement dans l’espace de travail de Workfront Planning, où les équipes planifient et exécutent leur travail.

Les espaces d’idéation exploitent Adobe Enterprise CX Coworker pour générer des résumés que vous pouvez ensuite convertir en enregistrements Planning ou télécharger en tant que PDF.

## Disponibilité du produit

Le calendrier de publication prévu de l’espace d’idéation, qui peut être modifié, comprend les jalons suivants :

* **Beta fermée :** lancée en juillet 2026, pour un petit nombre de clients.

  Un espace d’idéation est disponible dans l’environnement de production pour les clients participants.
* **Ouvrir Beta :** Objectif pour le 12 novembre 2026. Il s’agit d’une offre de type opt-in, pour laquelle vous devez activer l’option au lieu de la désactiver activement.

  Un espace d’idéation est disponible dans les environnements de production, de prévisualisation et de sandbox pour tous les clients qui répondent à toutes les autres exigences.

* **Disponibilité générale :** Objectif fixé au 1er février 2027.

## Exigences d’éligibilité des produits

<!--section duplicated here: help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md-->

>[!NOTE]
>
>Vous n’avez pas besoin d’une connexion distincte pour accéder à l’espace d’idéation. Il est immédiatement disponible si vous pouvez vous connecter à Workfront et si vous disposez également de Workfront Planning.
>
>Pour plus d&#39;informations sur l&#39;accès requis pour utiliser l&#39;Espace d&#39;idéation, consultez [Accès requis pour utiliser l&#39;Espace d&#39;idéation](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md).

Vous pouvez accéder à l’espace d’idéation si votre entreprise et vous avez accès aux éléments suivants :

* Fournisseurs cloud :

  * Amazon Web Services (AWS)

    Les fournisseurs Azure et GCP ne sont pas pris en charge.

* Produits :

  * Adobe Workfront avec Workfront Planning
  * CX Enterprise Coworker dans Workfront

    >[!IMPORTANT]
    >
    >CX Enterprise Coworker n’est actuellement pas disponible pour les organisations des secteurs de la santé, de la finance ou de certains autres secteurs qui disposent de données sensibles.
    >
    >AI Assistant est disponible pour ces organisations, mais l’espace d’idéation n’est pas disponible pour les clients Workfront qui ne disposent pas de Coworker.

* Packages Adobe : <!--Et wanted the Coworker added to these-->

  * Au cours de la version d’Open Beta (à partir du 12 novembre 2026), vous devez disposer des éléments suivants :

    * Package de workflow Adobe Workfront avec package Workfront Planning avec Adobe CX Enterprise Coworker activé.

  * Après la mise à jour de la disponibilité générale (prévue pour le 1er février 2027), vous pouvez disposer de l’un des éléments suivants :

    * Un package de workflow Adobe Workfront avec un package Workfront Planning
    * Un produit Adobe Workfront Planning autonome

    Adobe CX Enterprise Coworker doit être activé pour les deux packages

* Licence Adobe Workfront :

  * Administrateurs système Workflow and Planning ou utilisateurs sous licence standard

Pour plus d&#39;informations, voir [Accès nécessaire pour utiliser l&#39;Espace d&#39;idéation](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md).

<!--not required anymore: * Adobe GenStudio for Performance Marketing-->

<!-- only required for closed beta, see below: * Adobe Customer Journey Analytics-->

<!--
No longer required or recommended, per Et:

In addition to above requirements, you must also meet the following criteria to participate in the Closed Beta program: 

* Have an active Adobe Customer Journey Analytics (CJA) account with campaign tracking in place
* Have multi-channel campaigns with a repeatable planning process
* Actively use Workfront Planning for marketing operations
* Have at least one identified strategist or ideation user who will be the primary Ideation space user
-->

## Accéder à l’espace d’idéation

Pour accéder à l’Espace idéation :

1. Vérifiez que vous répondez à la configuration requise décrite dans la section [Configuration requise](#product-requirements) de cet article.
1. Contactez votre représentant de compte Adobe pour exprimer votre intérêt à participer au Beta fermé ou rejoignez Open Beta, lorsqu’il sera disponible.

   Les administrateurs système ont accès à l’espace d’idéation par défaut et ne peuvent pas le supprimer lorsqu’il est disponible dans Open Beta. Il peut l’activer pour tous les autres utilisateurs dans l’un des environnements suivants :

   * Production
   * Aperçu
   * Sandbox personnalisés

1. En tant qu’administrateur système, procédez comme suit :

   * Activez le paramètre Outils Coworker et MCP dans vos Préférences système pour permettre l’accès à Coworker pour l’ensemble de l’entreprise.
   * Désactivez les paramètres suivants pour les utilisateurs disposant d’une licence standard dans leurs niveaux d’accès :
     * Désactiver le panneau CX Coworker dans Workfront
     * Désactiver l’espace de conceptualisation

   Pour plus d’informations sur l’utilisation de l’espace Idéation , consultez également les articles suivants :

   * [Accès nécessaire pour utiliser l’espace Idéation](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md)
   * [Créer des enregistrements Planning à partir de résumés d&#39;espace d&#39;idées](/help/quicksilver/planning/ideation/create-records-in-ideation-space-for-planning.md)
   * [Créer des briefs dans l’espace Idéation](/help/quicksilver/planning/ideation/create-briefs-in-ideation-space.md)
1. Acceptez le contrat Beta.

   Il s’agit d’une exigence pendant le programme bêta. Vous ne pouvez pas utiliser l’espace d’idéation sans accepter les conditions du programme bêta.

   Lors de l’acceptation du contrat, vous le faites pour votre utilisateur et non pour l’organisation. Chaque utilisateur doit accepter le contrat individuellement.

1. (Recommandé) Identifiez votre première campagne : une campagne récente à actualiser ou une nouvelle initiative à créer à partir de zéro.

## Localisation de l’emplacement de l’idéation

Après vous être assuré d&#39;avoir accès aux produits, aux packages, au système et au niveau d&#39;accès appropriés configurés, vous pouvez localiser l&#39;espace d&#39;idéation dans plusieurs zones de Workfront et de Workfront Planning.

>[!TIP]
>
>Vous ne pouvez pas supprimer la zone Espace d&#39;idéation du menu Principal à l&#39;aide d&#39;un modèle de mise en page.
>
>Pour plus d&#39;informations sur le blocage de l&#39;accès d&#39;un utilisateur à l&#39;Espace d&#39;idéation, voir [Accès nécessaire pour utiliser L&#39;Espace d&#39;idéation](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md).
>

Accédez à l’espace Idéation dans les zones suivantes de Workfront :

* Dans le menu principal de Workfront, ouvrez la zone Espace d’idéation .

  ![Zone de l&#39;espace d&#39;idéation dans le menu principal](assets/ideation-space-area-icon-in-main-menu.png)

* Dans Workfront Planning, lors de l’ajout manuel d’un nouvel enregistrement

  ![Espace d’idéation dans l’ajout d’un nouvel enregistrement](assets/ideation-space-in-planning-new-record.png)

* Dans Workfront Planning, lors de la modification d’un enregistrement existant

  ![Espace d&#39;idéation dans la page Détails de l&#39;enregistrement](assets/ideation-space-button-in-details-page.png)

>[!IMPORTANT]
>
>Le point à partir duquel vous lancez l&#39;Espace d&#39;idéation détermine la structure brève. Les scénarios suivants sont possibles :
>
>* Lorsque vous le lancez à partir du bouton Nouvel enregistrement dans Planning, le brief contient les mêmes champs que le type d&#39;enregistrement de départ.
>
>* Lorsque vous le lancez à partir d&#39;un enregistrement Planning existant, le brief contient les mêmes champs avec les mêmes valeurs que l&#39;enregistrement.
>
>* Lorsque vous le lancez à partir du menu principal de Workfront, le brief contient les champs et les informations des fichiers que vous téléchargez sur la zone de travail.


## Espace d’idéation et Adobe CX Enterprise Coworker

L’espace Idéation utilise l’interface d’invite d’Adobe CX Enterprise Coworker.

Les utilisateurs et utilisatrices peuvent poser des questions de suivi et affiner un bref entretien au lieu d’obtenir un seul résultat ponctuel.

Lorsqu&#39;un brief est lié à un enregistrement Workfront Planning actif, Coworker empêche son remplacement afin que le plan sous-jacent reste intact. L&#39;enregistrement n&#39;est remplacé que lorsque vous exportez le brief vers Workfront Planning.

<!--
Previous intro but oped for the more direct one above: 
The Ideation space is a collaborative strategic marketing ideation tool for brand and product marketers to build stronger campaigns faster and with better team alignment. It grounds AI suggestions in real-marketing context — past briefs, performance data, audience insights, brand guidelines, and existing campaign assets — so results are relevant, not generic.

Ideation space works exclusively with the CX Enterprise Coworker for Workfront as the prompting agent for all its capabilities. 
-->

Voici quelques-unes des fonctionnalités de Coworker lorsqu’il est utilisé dans l’espace Idéation :

* Effectuez une analyse de simulation pour comparer différents thèmes ou messages de campagne ou tester votre orientation stratégique.
* Chargement de documents ou d’informations sur les réseaux sociaux
* Accéder au contenu web pertinent pour le brief que vous êtes en train de créer
* Définir un objectif de campagne
* Obtenir un résumé des informations sur l’audience
* Générer des personnages d’audience
* Idéation des messages de campagne
* Travaillez dans une zone de travail visuelle volumineuse et utilisez les invites de l’IA pour générer du texte, des images, des fichiers, des graphiques et des cartes insight
* Organisez, révisez et développez les cartes pour les traduire éventuellement en résumés de campagne
* Collaborez avec plusieurs utilisateurs qui peuvent ajouter des idées, laisser des commentaires sur des éléments de zone de travail spécifiques ou utiliser des pense-bêtes pour des idées de forme libre avant qu’un brief ne soit finalisé
* Nous recommandons les bonnes pratiques suivantes lors de l’utilisation de Coworker dans l’espace d’idéation :

  * **Soyez spécifique**. Des descriptions de campagne plus riches produisent des cartes plus pertinentes et mieux ancrées.
  * **Vérifier avant de finaliser**. Les réponses générées par l’IA pouvant être inexactes, vérifiez toujours **Sources** sur une carte et confirmez-les par rapport aux sources liées avant de finaliser un enregistrement.
  * **Mélanger des cartes d’IA avec des enregistrements réels**. Effectuez un glisser-déposer des enregistrements réels dans l’espace Idéation .

## Audience et cas d’utilisation

L’espace Idéation est conçu pour les marketeurs qui sont chargés de définir la stratégie de campagne et de produire les résumés de campagne.

<!--
Too much: 

| Role | Primary job to be done |
|---|---|
| Brand Marketer | Identify messaging, trends, and cultural shifts that resonate with target audiences |
| Product Marketer | Launch insight-driven, culturally relevant campaigns that deliver business impact |
| Collaborators | Internal creative studios, external agencies, media planners/managers, and executives who need visibility into strategic direction |
-->

En tant que gestionnaire d&#39;espace de travail, vous pouvez utiliser l&#39;espace de création pour créer des enregistrements dans Workfront Planning en procédant comme suit :

* Créez un brief dans l’espace Idéation après l’avoir lancé depuis Planning, lorsque vous commencez à créer ou modifier des enregistrements.
* Utilisez les invites de l&#39;IA pour rassembler les détails d&#39;autres enregistrements de votre système ou du Web et terminer la création des notes d&#39;idéation.
* Créez des types d&#39;enregistrements Planning à partir des résumés.
* Affinez vos résumés d&#39;idées et mettez à jour les types d&#39;enregistrements existants dans Planning.

Voici des cas pratiques d’utilisation de l’espace d’idéation :

* **Actualiser une campagne précédente à l’aide des performances historiques**

  * Par exemple, vous pouvez mettre à jour des campagnes existantes pour un nouveau trimestre, une nouvelle saison ou un nouveau moment produit.
  * Il en résulte un « delta brief » basé sur des performances antérieures, décrivant ce qui reste, ce qui change et pourquoi.

* **Créer une nouvelle campagne à l’aide des performances historiques**

  * Par exemple, vous pouvez créer une campagne lors du lancement d’un nouveau produit, segment ou initiative sans historique de campagne direct.
  * Cela produit un nouveau brief via une idéation guidée, un mix de canaux recommandé et un concept initial ou des instructions de message.

## Objets générés par l&#39;espace Idéation

Vous pouvez utiliser l’espace Idée pour réfléchir et formuler des idées que vous pourrez ensuite convertir en éléments importants pour votre workflow.

L’espace Idéation récupère toutes vos idées et informations à partir de sources internes ou externes (web) et crée un brief. Une fois que vous avez décidé que le brief est terminé, vous pouvez l’exporter vers les fichiers ou objets suivants :

* L&#39;un des formats de fichiers suivants : PDF, Word, PowerPoint, modèle Powerpoint
* Un enregistrement Planning

  Vous pouvez exporter un brief vers un enregistrement Planning uniquement lorsque vous accédez à l&#39;espace Idéation à partir de Workfront Planning ou lorsque vous avez précédemment connecté un enregistrement Planning à un brief Idéation.

<!--
**************** CONSIDER INCLUDING THIS INFORMATION FROM JESH BARLOW ABOUT COWORKER IN CATALYZE?? - https://adobecorpdev.slack.com/archives/C091C0Y735W/p1788917610365089?thread_ts=1788917251.550099&cid=C091C0Y735W

Catalyze Coworker needs — panel inside Catalyze, not a rail from Unified ShellWhy this matters. Catalyze is AI-first. You can't use it without a prompt, so the prompting surface can't be something you open and close from Unified Shell. Coworker's rail was built to bolt onto apps that already work fine without AI. We need the opposite.

What we need

* Coworker embedded as a panel inside Catalyze (the Photoshop/Illustrator model), always present, minimized or expanded, never fully closeable.
* Not the Unified Shell rail that slides in, pushes the app, and only opens and closes from the shell.
* Quick terminology flag, since Coworker inverts it. By "panel" we mean embedded in the app. Their team uses "panel" for the shell version, so we have to be explicit every time.


Must-haves

* Minimized and expanded prompt bar states that live inside Catalyze, not tied to the shell.
* Minimize, never close. There's no state where the prompt disappears.
* Full UI control over how the prompt behaves.
* Headless Coworker so the panel can always sit on the canvas.


Where it stands (Aug 20 Shell/Catalyze sync with Stephen Gould)

* Headless is technically possible. Coworker can be hosted in Catalyze's own front-end.
* But Horia's team has no capacity to build or own an in-app rail. Deeper embedding means Catalyze eng builds the panel and owns it going forward.
* The open question is ownership, one-time integration vs owning the panel long-term. Still unresolved, and it's the thing that decides this.


Worth noting

* Experience Workspace and Brand Visibility (AM) already run Coworker without the shell, so headless isn't net-new. Let's learn how they did it before anyone calls it infeasible.
* Next step everyone agreed on is getting clarity from Horia's team and Joshua on rail ownership.

*************************************
-->

<!--
## Additional resources

* [Adobe Workfront Campaign Planning](https://business.adobe.com/fr/products/workfront/campaign-planning.html)
* [Adobe Workfront Planning documentation](/help/quicksilver/planning/planning-information.md)
* [Adobe GenStudio Overview](https://business.adobe.com/fr/products/genstudio.html)
* [Adobe Customer Journey Analytics](https://business.adobe.com/fr/products/adobe-analytics/customer-journey-analytics.html)

-->

<!--

Not sure if we should disclose this: 

## The problem the Ideation space solves

Before the Ideation space, campaign strategy relied on two slow, manual processes:

- **Gathering insights** — fragmented, time-consuming, and difficult when no prior audience data exists
- **Aligning stakeholders** — without a shared, data-backed "hook," executives, creatives, and channel partners often work from different assumptions, causing rework and delays

The Ideation space automates insight synthesis and generates a structured brief that gives everyone a shared starting point.
-->

<!--
## What's included, phase by phase

| Phase | Timeline | What's included |
|---|---|---|
| Closed Beta | July 2026 | Limited customers/users/campaigns; core agent skills (strategy framing, messaging ideation, audience definition, data ingestion, brief generation); CJA data integration |
| Open Beta | ~Sept 2026 (planned) | Quality/performance improvements; CJA integration refinements; Workfront Planning handoff; data visualization; Planning workspace structure ingestion; Unity/Conversational UI integration |
| General Availability | H2 2026 (planned) | Bring Your Own Data Source (BYODS); Workfront/Workfront Planning data integration; audience data integration; social data integration; workflow ingestion; strategy testing capabilities |

At GA, the Ideation space is also expected to be accessible through the GenStudio Home conversational UI, running as part of Adobe's Agent Orchestrator suite of agents.
-->