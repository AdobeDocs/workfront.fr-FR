---
title: Améliorations apportées à l’administrateur du premier trimestre 2027
description: Améliorations apportées à l’administrateur du premier trimestre 2027
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 19024c853245ac50d6935ecb999ba611ee5db091
workflow-type: tm+mt
source-wordcount: '1179'
ht-degree: 3%
---

# Améliorations apportées à l’administrateur du premier trimestre 2027

Cette page décrit les améliorations apportées par l’administrateur à l’environnement de Prévisualisation avec la version du premier trimestre 2027. Ces améliorations seront rendues disponibles comme indiqué, dans l’environnement de production.

Pour obtenir la liste de toutes les modifications disponibles à ce stade du cycle de publication du premier trimestre 2027, consultez [Aperçu de la version du premier trimestre 2027](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Nouvelle préférence système pour appliquer une logique d’affichage avancée dans les modifications en bloc

>[!NOTE]
>
>Aperçu : 3 décembre 2026
>Version rapide de production : 17 décembre 2026
>Production pour tous : 21 janvier 2027
>[!BADGE Workflow Prime ou version ultérieure]{type=Informative}

Vous pouvez désormais configurer si la logique d’affichage avancée fonctionnera lors de la modification en masse d’objets, à l’aide d’un nouveau paramètre dans les préférences système.

Lorsque **Activer la logique d’affichage avancée dans la modification en bloc** est sélectionné, la logique d’affichage avancée est évaluée et appliquée lors de la modification en bloc des objets. La visibilité et le comportement des champs sont contrôlés dynamiquement en fonction des règles et conditions configurées.

Lorsque l’option n’est pas sélectionnée, la logique n’est pas appliquée aux champs des objets sélectionnés en bloc.

Actuellement, cette option est réservée à la logique d’affichage avancée et à aucun autre type de logique.

Pour plus d’informations, voir [Configuration des préférences système](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md) et [Ajout de règles logiques aux formulaires et champs personnalisés](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

## Convertir la logique d’affichage de base en logique d’affichage avancée

>[!NOTE]
>
>Aperçu : 3 décembre 2026
>Version rapide de production : 17 décembre 2026
>Production pour tous : 21 janvier 2027
>[!BADGE Workflow Prime ou version ultérieure]{type=Informative}

Lorsque la logique d’affichage de base est appliquée à un champ d’un formulaire personnalisé et que vous activez l’option de logique avancée, la logique de base existante est automatiquement convertie en formule de logique d’affichage avancée. Vous n’avez pas besoin de recréer la logique.

Pour plus d&#39;informations, voir [Ajouter des règles logiques aux formulaires et champs personnalisés](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

## Ajout d’applications personnalisées en tant que pages épinglées dans des modèles de disposition

>[!NOTE]
>
>Aperçu : 3 décembre 2026
>Version rapide de production : 17 décembre 2026
>Production pour tous : 21 janvier 2027

Les utilisateurs système ont actuellement la possibilité d’accéder à une application personnalisée dans Workfront et de la définir comme une page personnelle épinglée. Cette amélioration permet aux administrateurs d’ajouter une application personnalisée en tant que page épinglée dans un modèle de mise en page.

Les applications personnalisées doivent être créées séparément avant d’être disponibles en tant qu’options de page épinglées dans le modèle de mise en page.

Pour plus d’informations, voir [Personnaliser des pages épinglées à l’aide d’un modèle de mise en page](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-pinned-pages.md) et [Créer des applications personnalisées pour Workfront avec Adobe App Builder](/help/quicksilver/app-builder/app-builder.md).

<!--

## Control MCP tools access by access level

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now control what each user can do through the Workfront MCP server by setting an MCP tools access level on each access level. Choose from No access, Read, Create, or Update/Delete. Users see, and can call, only the MCP tools their access level allows.

You can set the access for a single access level or for multiple access levels at once.

The Read-only MCP tools and Write MCP tools options in System Preferences have been replaced by MCP tools access levels.

For more information, see [Grant access to MCP tools](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-mcp-tools.md).

## Share companies

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now share companies in Adobe Workfront, the same way you share other objects such as projects and tasks. Users with permission to share companies can grant other users, teams, roles, groups, companies, or business profiles View or Manage permissions on a company. You can also set whether only invited people can access a company or everyone in the system can view it, and copy a link to a company to send to someone.

Administrators can control who can share companies by enabling the Share option for companies in an access level.

For more information, see [Share a company](/help/quicksilver/workfront-basics/grant-and-request-access-to-objects/share-a-company.md) and [Grant access to companies](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-companies.md).

-->

## Modifications des trimestres personnalisés

>[!NOTE]
>
>Aperçu : 3 décembre 2026
>Version rapide de production : 17 décembre 2026
>Production pour tous : 21 janvier 2027

La zone Trimestres personnalisés de la configuration a été renommée Dates et événements.

Selon les packages achetés par votre société, voici ce que vous pouvez rencontrer en tant qu’administrateur système :

* Pour les clients disposant d’un package Workfront, la zone Trimestres personnalisés de la configuration a été renommée en Dates et événements. Les fonctionnalités de cette zone n’ont pas changé pour ces clients.
* Pour les clients disposant d’un package Workfront et Planning, outre le fait que la zone Trimestres personnalisés soit renommée Dates et événements, les trois sections suivantes ont également été ajoutées à la nouvelle zone :
  * Trimestres personnalisés
  * Congés régionaux
  * Événements personnalisés

Vous pouvez désormais configurer un calendrier personnalisé dans les zones supplémentaires qui incluent les jours fériés ou les événements personnalisés. Les jours fériés et les événements personnalisés s’affichent dans les vues Chronologie et Calendrier de Workfront Planning. Ils ne sont pas visibles à partir de Workfront.

Pour plus d&#39;informations, voir [Configurer des trimestres, des dates et des événements personnalisés](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

## Constantes de formule

>[!NOTE]
>
>Aperçu : 2 décembre 2026
>Version rapide de production : à déterminer
>Production pour tous : à déterminer

Les administrateurs peuvent désormais créer des constantes de formule : expressions réutilisables définies globalement pouvant être référencées dans des champs calculés. Définissez une expression une fois dans **Configuration** > **Custom Forms** > **Constantes de formule**, puis référencez-la avec la syntaxe {CONST:constantName} dans les champs calculés de plusieurs formulaires personnalisés sans dupliquer la logique de calcul. Les constantes de formule peuvent également faire référence à d&#39;autres constantes de formule.

<!-- NEEDS HELP LINK: the CSV release note has an empty link "For more information, see []()." Add the article before publishing. -->

## Mise à jour de l&#39;interface pour les listes Profils de feuilles de temps et Types d&#39;heures

>[!NOTE]
>
>Aperçu : 19 novembre 2026
>Version rapide de production : 19 novembre 2026
>Production pour tous : 19 novembre 2026
>[!BADGE Hors planning]{type=Neutral}

Nous avons mis à jour l&#39;aspect des listes Profils de feuilles de temps et Types d&#39;heures dans la section Configuration et les avons converties en listes améliorées.

Pour plus d&#39;informations, voir [Utiliser des listes améliorées](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

## Promotion de l’environnement disponible pour Workfront Planning

>[!NOTE]
>
>Mise à jour rapide de Production et Sandbox : 12 novembre 2026
>Production, aperçu, sandbox pour tous : 17 décembre 2026
>[!BADGE Hors planning]{type=Neutral}

>[!NOTE]
>
>La promotion de l’environnement pour Workfront Planning est disponible uniquement pour les clients qui ont acheté un package Workfront Planning en plus d’un package Workflow. Il n’est pas disponible pour les clients qui ont acheté Workfront Planning en tant que produit autonome.

Les administrateurs Workfront peuvent désormais promouvoir les espaces de travail Workfront Planning et leurs objets d’un environnement à un autre. Vous n’avez donc plus besoin de recréer les configurations manuellement. Cela permet de gagner du temps et de réduire les erreurs qui accompagnent la configuration manuelle.

Les enregistrements, les automatisations et les champs qui n’appartiennent pas aux espaces de travail exportés ne peuvent pas être promus.

Cette fonctionnalité nécessite des packages Prime ou Ultimate Workflow and Planning, une licence Standard et un accès administrateur Workfront.

Pour plus d&#39;informations, consultez [Utilisation de la promotion d&#39;environnement pour Workfront Planning](/help/quicksilver/planning/general/planning-environment-promotion.md).

## Autorisations pour supprimer un formulaire personnalisé joint

>[!NOTE]
>
>Aperçu : 29 octobre 2026
>Version rapide de production : 12 novembre 2026
>Production pour tous : 21 janvier 2027

Lors du partage d’un formulaire personnalisé, vous pouvez désormais définir des autorisations pour les utilisateurs disposant d’un accès de niveau Gérer au formulaire afin de supprimer le formulaire des objets auxquels il est joint.

Pour plus d’informations, voir [Partager un formulaire personnalisé](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/share-access-to-a-custom-form.md).

## Marquer un champ personnalisé comme champ en vedette

>[!NOTE]
>
>Aperçu : 29 octobre 2026
>Version rapide de production : 17 décembre 2026
>Production pour tous : 21 janvier 2027

Vous pouvez désormais marquer un champ personnalisé comme champ en vedette, soit dans la liste de champs, soit dans le concepteur de formulaires personnalisés. Lorsque vous travaillez dans certaines listes et certains rapports (listes de projets, de tâches et de problèmes, par exemple) et que vous créez des filtres, des vues et des regroupements, ces champs apparaissent en haut de la liste des champs disponibles dans la section **Champs en vedette**.

Les champs marqués comme En vedette apparaissent également en haut de la bibliothèque de champs dans le concepteur de formulaire.

Pour plus d&#39;informations, voir [Créer un formulaire personnalisé](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

## Valeurs vérifiées sur les champs personnalisés lors de la modification du format

>[!NOTE]
>
>Aperçu : 29 octobre 2026
>Version rapide de production : 12 novembre 2026
>Production pour tous : 21 janvier 2027

Le système recherche désormais les valeurs incompatibles lorsque vous modifiez le format d’un champ personnalisé Texte existant en Nombre ou Devise.

Si les valeurs existantes du champ sont toutes numériques, le système met simplement à jour le format du champ. Cependant, si l’une des valeurs existantes n’est pas numérique, le système affiche un message d’avertissement indiquant que les valeurs incompatibles seront effacées lorsque vous enregistrerez le champ.

Pour plus d&#39;informations, voir [Créer un formulaire personnalisé](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

## L’historique des modifications effectue désormais le suivi des objets du tableau de bord Zone de travail

>[!NOTE]
>
>Aperçu : 29 octobre 2026
>Version rapide de production : 29 octobre 2026
>Production pour tous : 29 octobre 2026
>[!BADGE Hors planning]{type=Neutral}

L’historique des modifications enregistre désormais les modifications dans les tableaux de bord de la zone de travail. Vous pouvez voir qui a créé, mis à jour ou supprimé un tableau de bord ou un rapport, quand il l’a fait et ce qui a changé.

Pour commencer à suivre les modifications du tableau de bord de la zone de travail, vous devez configurer les objets **Tableau de bord**, **Rapport** et **Configuration du rapport** dans Configuration > Suivi des modifications > Configuration.

Pour plus d&#39;informations, voir [Afficher et gérer l&#39;historique des modifications](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/view-and-manage-change-history.md).
