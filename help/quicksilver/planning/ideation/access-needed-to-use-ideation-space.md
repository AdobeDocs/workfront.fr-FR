---
title: Accès nécessaire pour utiliser l’espace d’idéation
description: Adobe Workfront Planning offre désormais une fonctionnalité supplémentaire pour identifier avant de lancer vos campagnes. Tirez parti de la puissance de l’IA pour transformer les données et orienter les entrées en plans tangibles et donner aux équipes un point de départ éclairé au lieu d’une page vierge avec l’espace Adobe Idéation.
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
source-wordcount: '1017'
ht-degree: 3%
---

# Accès nécessaire pour utiliser l’espace d’idéation

<span class="preview">Les informations de cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de façon générale. Il est disponible uniquement dans le cadre du programme **Beta Espace d’idéation**. </span>

<span class="preview">Pour plus d&#39;informations, consultez [Prise en main de l&#39;espace d&#39;idéation pour Adobe Workfront Planning](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md).</span>


>[!IMPORTANT]
>
>Les informations de cet article se rapportent à des fonctionnalités disponibles uniquement pour les clients Workfront qui disposent également d’Adobe Workfront Planning. Votre entreprise doit acheter un package Planning supplémentaire.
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

Adobe Workfront Planning offre désormais une fonctionnalité supplémentaire pour identifier avant de lancer vos campagnes.

Lors de l’utilisation de l’espace Idée dans Workfront, vous pouvez tirer parti des fonctionnalités de conversation d’Adobe Enterprise CX Coworker dans Workfront pour transformer les données et orienter les entrées vers des plans tangibles, et donner aux équipes un point de départ éclairé plutôt qu’une page vierge.

Cet article décrit l’accès et les autorisations dont vous devez disposer pour accéder à l’espace d’idéation à partir de Workfront Planning.

Pour obtenir des informations générales sur l&#39;espace d&#39;idée, consultez [Prise en main de l&#39;espace d&#39;idée pour Adobe Workfront Planning](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md).

## Exigences du produit

<!--section duplicated here: help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md-->

>[!NOTE]
>
>Vous n’avez pas besoin d’une connexion distincte pour accéder à l’espace d’idéation. Il est immédiatement disponible si vous pouvez vous connecter à Workfront en même temps que Workfront Planning.
>
>Pour plus d&#39;informations sur l&#39;accès requis pour utiliser l&#39;Espace d&#39;idéation, consultez [Accès requis pour utiliser l&#39;Espace d&#39;idéation](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md).

Vous pouvez accéder à l’espace d’idéation si votre entreprise et vous avez accès aux éléments suivants :

* Fournisseurs cloud :

  * Amazon Web Services (AWS)

    Les fournisseurs Azure et GCP ne sont pas pris en charge pour l’espace d’idéation.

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




<!--
No longer the case: 

Your organization must purchase a package for the following products to access the Ideation space: 

* An Adobe Workfront Workflow package in addition to a Planning package

    Or
    
    An Adobe Workfront Planning purchased as a standalone product. 
* An Adobe GenStudio for Performance Marketing license

    >[!TIP]
    >
    >GenStudio for Performance Marketing is needed to have access to the correct font entitlements. 

-->

<!--only required for closed beta:* An Adobe Customer Journey Analytics license that includes campaign tracking-->

## Exigences en matière de système et de niveau d’accès

L’accès à l’emplacement est configuré dans Workfront en activant une combinaison de paramètres au niveau du système et au niveau d’accès.

Les paramètres ci-dessous sont requis pour accéder à l’espace d’idéation dans Workfront :

* Activez les paramètres des préférences Coworker et MCP dans la zone Préférences système de la Configuration <!--check the UI because Becky was going to change it-->

  Pour plus d&#39;informations, voir [Configurer les préférences système](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

  >[!IMPORTANT]
  >
  >CX Enterprise Coworker n’est actuellement pas disponible pour les organisations des secteurs de la santé, de la finance ou de certains autres secteurs qui disposent de données sensibles.
  >
  >AI Assistant est disponible pour ces organisations.
  >
  >L’espace d’idéation n’est pas disponible pour les clients Workfront qui n’ont pas Coworker, mais qui peuvent avoir un assistant IA.

* Désélectionnez les paramètres suivants dans la section Définir une restriction supplémentaire du niveau d’accès d’un utilisateur :

  * Désactiver le panneau CX Coworker dans Workfront
  * Désactiver l’espace de conceptualisation

    >[!TIP]
    >
    >En tant qu’administrateur ou administratrice Workfront, vous pouvez restreindre l’accès à l’espace d’idéation à certains utilisateurs et utilisatrices en désélectionnant le paramètre Désactiver l’espace d’idéation dans leur niveau d’accès.
    >
    > Les administrateurs système ont toujours accès à l’espace d’idéation.
    >
    >Pour plus d&#39;informations, voir [Créer et modifier des niveaux d&#39;accès personnalisés](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md).

* Accepter le contrat Beta

  Il s’agit d’une exigence pendant le programme bêta. Vous ne pouvez pas utiliser l’espace d’idéation sans accepter les conditions du programme bêta. Lors de l’acceptation du contrat, vous le faites pour votre utilisateur et non pour l’organisation. Chaque utilisateur doit accepter le contrat individuellement.


## Exigences de licence

Votre niveau d’accès Workfront doit inclure les types de licence suivants pour accéder à l’espace d’idéation :

* Une licence Workflow standard, lorsque votre société a acheté un package Workflow en plus d’un package Planning.
* Une licence Standard Planning, lorsque votre société a acheté l&#39;un des éléments suivants :

  * Un package Workflow et Planning, pendant la version Beta ouverte
  * Un package Workflow et Planning ou un Planning Workfront en tant que produit autonome, après disponibilité générale.

## Exigences d’autorisations pour Workfront Planning

Lorsque vous utilisez l&#39;espace Idéation de Workfront Planning, chaque enregistrement Planning est associé à un brief dans l&#39;espace Idéation.

Les autorisations brèves de l’espace d’idéation sont héritées des autorisations d’enregistrement de Workfront Planning.

Vous devez disposer d&#39;autorisations de niveau Contribution ou supérieur pour un type d&#39;enregistrement dans Planning afin de créer ou de modifier un enregistrement dans l&#39;espace d&#39;idéation.

Les utilisateurs de Planning disposant d&#39;autorisations d&#39;affichage sur les enregistrements peuvent afficher l&#39;espace d&#39;idéation d&#39;un enregistrement.

Le tableau suivant montre le lien entre les autorisations d’enregistrement de Workfront Planning et les autorisations de courte durée de l’espace d’idéation :

| Autorisation au niveau des enregistrements Planning | Autorisations de court niveau de l’espace d’idéation |
|---|---|
| Autorisations de niveau Contribution ou supérieur à un enregistrement | Peut créer un brief dans l’Espace idéation de l’enregistrement |
| Afficher les autorisations pour un enregistrement | Peut lire le brief de l’enregistrement dans l’espace Idéation mais ne peut pas le modifier |

Vous pouvez également partager une zone de travail d’idéation avec d’autres personnes. Pour plus d’informations, consultez la section suivante de cet article.

## Autorisations de l’emplacement

<!--this is also duplicated in the intro of the Share an ideation space article-->

Les autorisations Planning sont transférées vers l’espace d’idéation d’un enregistrement.

En outre, vous pouvez accorder à d’autres utilisateurs les autorisations nécessaires pour utiliser l’espace d’idéation et y ajouter des idées.

Tenez compte des points suivants :

* Les créateurs de résumés d’idéation disposent toujours des autorisations d’éditeur sur leurs propres résumés.

* Vous devez disposer des autorisations d’éditeur sur un espace d’idéation pour créer des résumés et les exporter vers Planning ou un fichier.

Vous trouverez ci-dessous les autorisations d’espace d’idéation et les fonctionnalités qu’elles offrent :

| Autorisation de l’emplacement | Fonctionnalités |
|---|---|
| Éditeur | Peut modifier, télécharger et partager un espace d’idéation |
| Commentateur | Peut afficher et commenter un espace d’idéation |
| Observateur | Peut afficher un emplacement d’idéation |

Pour plus d&#39;informations sur le partage d&#39;un espace d&#39;idéation, consultez [Partager un espace d&#39;idéation](/help/quicksilver/planning/ideation/share-the-ideation-space.md).

<!--
there is no additional setup for Workfront layout template assignment because Contributors an below cannot access Ideation space; only Standard users
-->


<!-- 
Not sure if this is needed. Maybe all orgs have IMS for all Adobe?? - asking Becky: 

## Org/IMS-level entitlements

Beyond Planning access itself, a customer's IMS Org needs specific entitlements for the full Ideation space experience to work:

| Requirement | Type | Why it matters |
|---|---|---|
| IMS Org with Workfront Planning | Org requirement | Baseline product access |
| IMS Org with GenStudio PEM | Org requirement | Provides the font entitlements and storage needed to use the Ideation space |
| Fonts entitlement | Entitlement | Missing entitlement can block the full Ideation space experience |
| Adobe Cloud Platform / document storage entitlement | Entitlement | Existing documentation indicates users may be able to reach ideation entry points but fail during actual usage if storage-related entitlements are missing |

Historically, some customer teams relied on GenStudio (GenS) provisioning without realizing they could use the Ideation space directly — provisioning conversations should confirm both Planning and GenStudio PEM entitlements are explicitly set up for the Ideation space, not just assumed via GenS.
-->



<!--
From Claude: Internal information, not customer-facing: 

The permissions and entitlement model below reflects what was documented and confirmed as of the Closed Beta (through Aug 2026). Internal teams were still finalizing a formal access-model document and access-level definitions at this time, so treat this as the current best understanding rather than a final spec — confirm against the latest internal documentation before publishing externally.

## Practical checklist for provisioning a customer

1. Confirm the customer has Workfront Planning (via Workflow+Planning or Planning standalone).
2. Confirm the customer's IMS Org has GenStudio PEM entitlements provisioned (not just assumed).
3. Confirm font and document-storage entitlements are active — test actual usage, not just entry-point visibility.
4. Confirm the "strategic ideation" product is enabled at the org level.
5. During Closed Beta, confirm the user-level feature flag is set for named ideation users.
6. Confirm the target users have **create** (not just view) access to the records they need to ideate on.
7. If the Coworker integration inside the Ideation space is in scope, verify its availability separately.

## Packaging

| Detail | Description |
|---|---|
| Included with Workfront Planning | Yes |
| Standalone option | Can also be launched as its own surface |
| Agent platform | Runs within the Adobe Agent Orchestrator |
| Billing | Monetized through Adobe's AI-credits framework |
-->

<!--

Original Claude write-up, in addition to the info above:

## Baseline product requirement

The Ideation space isn't a standalone purchase — you need **Workfront Planning** to access it, through either:

- Adobe Workfront Workflow with a Workfront Planning package, or
- Adobe Workfront Planning as a standalone product

If your org has Workfront Planning, it has the Ideation space too. The Ideation space can't exist without Planning.

For the Closed Beta and Open Beta, the Ideation space is available only to Planning and GenStudio (GenS) customers.

## Customer-level entry requirements (Closed Beta)

To participate in the Closed Beta, customers needed to meet these criteria:

- An active Adobe Customer Journey Analytics (CJA) deployment with campaign tracking in place
- Multi-channel campaigns with a repeatable planning process
- Active use of Workfront Planning for marketing operations
- At least one identified strategist or ideation user who will be the primary Ideation space user

## Org- and user-level enablement

- Workfront surfaces the Ideation space integration to users only after a Workfront administrator enables the **strategic ideation** product at the org level.
- During the Closed Beta, a user-level feature flag also controls access, so org-level enablement alone isn't enough.
- For Open Beta, access is expected to move to an opt-in model, where customers actively configure themselves in, rather than opt-out.

## Record-level permissions

Your Ideation space permissions come from your Workfront Planning record permissions — there's no separate permission system layered on top:

- If you can create a record in Planning, you can also create a canvas in the Ideation space. Any Planning license is sufficient for this.
- If you have read-only access to a record, you have read-only access to the canvas connected to that record.
- If you only have view access to an existing record, you can't open the Ideation space from it. Workfront shows an "Insufficient permissions" message instead.
- Each canvas is related to exactly one record.

>[!NOTE]
>As of August 2026, the team was still defining discrete access levels for the Ideation space. These are expected to include, at minimum, Can read, Can view, and Can create.

## Org and IMS-level entitlements

Beyond Planning access, your organization's IMS Org needs specific entitlements for the Ideation space to work fully.

| Requirement | Type | Why it matters |
|---|---|---|
| IMS Org with Workfront Planning | Org requirement | Baseline product access |
| IMS Org with GenStudio PEM | Org requirement | Provides the font entitlements and storage needed to use the Ideation space |
| Fonts entitlement | Entitlement | A missing entitlement can block the full Ideation space experience |
| Adobe Cloud Platform or document storage entitlement | Entitlement | Users may be able to reach Ideation space entry points but fail during actual use if storage-related entitlements are missing |

>[!IMPORTANT]
>When you provision a customer, confirm that both the Planning and GenStudio PEM entitlements are set up specifically for the Ideation space. Don't assume that GenStudio (GenS) provisioning alone includes Ideation space access.

## Content-sharing and abuse controls

Because the Ideation space lets you create content and share it with other users through Adobe systems, a **Report Abuse** capability is planned as a requirement before General Availability (GA). Workfront needs this roughly one month ahead of GA to support Adobe's platform license agreement process. This capability may reuse the existing Report Abuse functionality from Adobe Horizon rather than being built from scratch.

## Coworker (conversational AI) access

Access to the **Coworker** integration inside the Ideation space, the conversational right-rail assistant, is being rolled out separately from core Ideation space and Planning access:

- As of mid-August 2026, Coworker access wasn't yet generally available for customer testing.
- By August 17, 2026, Coworker was available inside the Ideation space for internal use, but still being refined.
- If you're documenting or testing the Coworker integration inside the Ideation space specifically, verify current availability separately. Don't assume it's included automatically with standard Planning or Ideation space provisioning.

For more information, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md).

-->
