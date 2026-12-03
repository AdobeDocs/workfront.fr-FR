---
title: Améliorations de la gestion financière pour le premier trimestre de 2027
description: Améliorations de la gestion financière pour le premier trimestre de 2027
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 9a7d78f5d4d248a7335e9ae53e72c42b5eb2a9f0
workflow-type: tm+mt
source-wordcount: '366'
ht-degree: 5%
---

# Améliorations de la gestion financière pour le premier trimestre de 2027

Cette page décrit les améliorations apportées à Financial Management avec la version du premier trimestre 2027 dans l’environnement de prévisualisation. Ces améliorations seront rendues disponibles comme indiqué, dans l’environnement de production.

Pour obtenir la liste de toutes les modifications disponibles à ce stade du cycle de publication du premier trimestre 2027, consultez [Aperçu de la version du premier trimestre 2027](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Date effective des fonctions pour les utilisateurs

>[!NOTE]
>
>Aperçu : 3 décembre 2026
>Version rapide de production : 17 décembre 2026
>Production pour tous : 21 janvier 2027

Vous pouvez désormais attribuer à un utilisateur différentes fonctions pour différentes périodes. Lorsque vous modifiez le profil d&#39;un utilisateur, cliquez sur **Définir des rôles par date**, sélectionnez le rôle de Principal et d&#39;autres rôles, saisissez le pourcentage d&#39;allocation pour chaque rôle et sélectionnez la date à laquelle les rôles deviennent actifs. Vous pouvez définir la date de début dans le futur, afficher les rôles précédents de l’utilisateur et supprimer la définition de date.

Workfront utilise les fonctions qui sont actives à la date du travail lorsqu’il calcule les informations financières. Par exemple, les heures qu’un utilisateur a enregistrées alors qu’il était Junior Designer sont comptabilisées et facturées au taux Junior Designer, même après sa promotion au rang de Senior Designer. Les fonctions de type Date effective sont utilisées dans les coûts et revenus réels, les coûts et revenus prévus, les plans de dotation en personnel et le coût horaire dans le Planificateur de ressources.

Un taux de coût ou de facturation défini directement sur le profil de l’utilisateur a toujours la priorité sur un taux de fonction.

Pour plus d&#39;informations, voir [Modifier le profil d&#39;un utilisateur](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md) et [Aperçu de la hiérarchie des revenus et des coûts](/help/quicksilver/manage-work/projects/project-finances/overview-revenue-cost-hierarchy.md).

<!--

## Apply markup to billable expenses

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now apply markup to billable expenses. When an expense is marked as Billable, the billable amount, based on the calculation strategy you select, is added to the Planned Revenue and Actual Revenue of the project, and the markup is applied when you bill clients.

You can select one of the following calculation strategies:

* Pass-through: The cost is billed to the client with no markup.
* Flat amount: A set amount is billed to the client, regardless of the cost.
* Markup percent: The cost is increased by the specified percent, and the increased amount is billed to the client.
* Markup fixed: The cost is increased by the specified amount, and the increased amount is billed to the client.

Administrators can add expense types, with markup, to a rate card. When the rate card is attached to a project, the expense types and their markup are applied to the project. You can also set the calculation strategy and billing rate on individual project and task expenses, which overrides the markup from the rate card.

For more information, see [Overview of billable expenses, revenue, and markup](/help/quicksilver/manage-work/projects/project-finances/expense-markup-overview.md), [Manage project expenses](/help/quicksilver/manage-work/projects/project-finances/manage-project-expenses.md), and [Manage rate cards](/help/quicksilver/administration-and-setup/manage-enterprise-operations/manage-rate-cards.md).

-->

## Désactiver les taux de change

>[!NOTE]
>
>Aperçu : 3 décembre 2026
>Version rapide de production : 17 décembre 2026
>Production pour tous : 21 janvier 2027

Les administrateurs système peuvent désormais désactiver les devises dans la liste des taux de change.

La désactivation d’une devise au lieu de la supprimer vous permet de l’activer à nouveau plus tard.

Les devises désactivées ne s’affichent pas sous forme d’options de liste. Par exemple, une devise désactivée ne peut pas être définie comme devise par défaut sur un projet. Si un projet est défini avec cette devise et ce taux de change avant la désactivation, la devise reste sur le projet.

Pour plus d’informations, voir [Configurer les taux de change](/help/quicksilver/administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md).
