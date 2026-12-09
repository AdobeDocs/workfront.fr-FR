---
content-type: release-notes
title: Activité de mise à jour du troisième trimestre 2026 pour Adobe Workfront Planning
description: Il s’agit de l’activité de publication du produit Planification d’Adobe Workfront pour le troisième trimestre 2026.
author: Alina
feature: Product Announcements
role: Admin
recommendations: noDisplay, noCatalog
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: a29813d3-f0cc-4b60-9396-13b558370803
    internal-label: Product announcements
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 9a6ee6e2dfdb3de09092fffd8b4575e093c80703
workflow-type: tm+mt
source-wordcount: '3286'
ht-degree: 6%
---
# Activité de mise à jour du troisième trimestre 2026 pour Adobe Workfront Planning

<!--

take the next sentence out when we start listing features

-->

<!--
There are no features released during the Third Quarter Release for 2026. When features are released for this quarter, we will document them in this article. 
-->

<!--keep the sentence below for all future quarterly release pages-->

Cet article décrit les nouvelles fonctionnalités de Workfront Planning de la version du troisième trimestre 2026.

Pour obtenir la liste de toutes les fonctionnalités publiées pour Adobe Workfront Planning, consultez [Activité de version d’Adobe Workfront Planning : index d’article](/help/quicksilver/product-announcements/product-releases/planning-release-activity/planning-release-activity-article-index.md).


## Nouveaux champs de type de licence pour les niveaux d&#39;accès

>[!NOTE]
>
>Aperçu et production pour tous les clients : 16 juillet 2026
>[!BADGE Hors planning]{type=Neutral}


Les modifications de champ suivantes ont été apportées dans la zone Niveau d&#39;accès :

* Le champ Type de licence de la zone Niveau d&#39;accès a été renommé Type de licence de workflow. Ce réétiquetage ne modifie pas les fonctionnalités.

  Pour plus d&#39;informations, voir [Créer et modifier des niveaux d&#39;accès personnalisés](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md).

* Pour les clients qui ont également acheté un package Workfront Planning, nous avons ajouté un nouveau champ Type de licence Planning afin d&#39;illustrer la licence d&#39;un utilisateur pour Workfront Planning.
Les clients qui ont acheté un nombre égal de licences Workflow et Planning disposent des types de licence suivants :

  * Norme de planification
  * Contributeur ou contributrice de planification
  * Aucun

>[!NOTE]
>
>Vous pouvez attribuer aux utilisateurs une combinaison mixte de licences entre Workflow et Planning, mais les utilisateurs doivent disposer d&#39;une licence Workflow payante pour disposer d&#39;une licence Planning Standard.
>
>Par exemple, une licence Planning Standard ne peut pas être affectée à un utilisateur Contributeur de workflow. Un utilisateur disposant d’une licence Workflow Light peut désormais obtenir une licence Standard pour Planning et ainsi gérer les espaces de travail et leur contenu. Auparavant, ils ne pouvaient accéder qu&#39;en lecture seule aux données Planning.
>
>Les nouveaux clients peuvent acheter des licences Planning et Workflow en différentes quantités et les utiliser avec n&#39;importe quelle combinaison. Dans ce scénario, le type de licence Contributeur de Planning n&#39;est pas disponible.

Pour plus d’informations, consultez [Présentation de l’accès à Adobe Workfront Planning](/help/quicksilver/planning/access/access-overview.md).

## Contrôle d’accès automatisé pour la planification Workfront dans Snowflake

>[!IMPORTANT]
>
>Aperçu et production pour tous les clients : 16 juillet 2026
>[!BADGE Hors planning]{type=Neutral}


Cette version introduit une gestion des accès automatisée et basée sur les droits pour les données Workfront Planning dans Snowflake dans le cadre de Workfront Data Connect.

Il commence par étendre la génération de vues sécurisées aux tables de planification, établissant ainsi la base requise pour le contrôle d’accès en aval et permettant des subventions basées sur les droits d’accès.

Sur cette base, la configuration des comptes de lecteur vérifie désormais les droits TMS au moment de la création et applique ou retient automatiquement les octrois à la base de données Planning, en s’assurant qu’ils sont corrects.

Avant cette amélioration, cette option n’était disponible que pour Workfront.

La mise à jour comprend les fonctionnalités suivantes :

* Une tâche quotidienne automatisée détecte les modifications de droits pour les clients existants
* Le nouveau traitement accorde, révoque ou conserve l’accès en fonction des droits
* Couverture complète du cycle de vie pour le provisionnement, la création de compte et les modifications de droits en cours.

L’article [Dictionnaire de données Workfront Data Connect](/help/quicksilver/reports-and-dashboards/data-lake/data-dictionary.md) sera mis à jour après la date de publication.


## Définition des autorisations par défaut pour les enregistrements

>[!NOTE]
>
>Aperçu : 7 juillet 2026
>Version rapide de production : 15 juillet 2026
>Production pour tous : 16 juillet 2026

Les responsables Workspace peuvent désormais définir une règle d’autorisation par défaut (Ouverte ou Restreinte) pour chaque type d’enregistrement, de sorte que les enregistrements nouvellement créés soient automatiquement protégés sans aucune étape manuelle.

Lorsque vous sélectionnez Restreint, seul le créateur de l’enregistrement et les utilisateurs, groupes, équipes, rôles ou sociétés spécifiquement sélectionnés peuvent modifier l’enregistrement, tandis que tous les autres conservent un accès en lecture seule.

Cette règle s’applique automatiquement aux nouveaux enregistrements, quelle que soit la manière dont l’enregistrement est créé (bouton Nouvel enregistrement, formulaires de demande, API, à l’aide d’une automatisation Fusion ou d’un assistant AI). Les modifications apportées à la règle n’affectent que les enregistrements créés à l’avenir, jamais les enregistrements existants.

Une fois un enregistrement créé, ses autorisations peuvent toujours être mises à jour indépendamment sans affecter la règle par défaut pour les enregistrements futurs.

Pour plus d&#39;informations, voir [Définir des autorisations par défaut pour les enregistrements](/help/quicksilver/planning/access/set-default-record-permissions.md).

## Disposition de regroupement en couloir pour la vue Chronologie

>[!NOTE]
>
>Aperçu : 7 juillet 2026
>Version rapide de production : 15 juillet 2026
>Production pour tous : 16 juillet 2026

Les vues chronologiques regroupées prennent désormais en charge une disposition en couloir, les groupes étant rendus sous la forme d’une colonne d’en-tête gauche figée au lieu de bandes horizontales défilantes. Ce type de regroupement s&#39;ajoute au regroupement empilé actuel.

Les niveaux de regroupement imbriqués s’affichent sous forme de sous-colonnes mises en avant et les enregistrements de chaque piste restent sous-empilés et triés.

Vous pouvez faire glisser et déposer des enregistrements dans la vue groupée pour mettre à jour facilement leurs informations et leurs dates.

Tous les utilisateurs qui consultent la vue peuvent voir les regroupements appliqués.

Pour plus d’informations, consultez [Gérer la vue chronologique](/help/quicksilver/planning/views/manage-the-timeline-view.md).


## Éléments récemment consultés dans la zone de recherche globale

>[!NOTE]
>
>Aperçu et production pour tous les clients : 30 juin 2026
>[!BADGE Hors planning]{type=Neutral}

La zone de recherche globale de Planning mémorise désormais vos recherches les plus récentes : les 7 derniers espaces de travail, types d&#39;enregistrements et vues visités sont affichés dans des sections dédiées clairement étiquetées afin que vous puissiez y accéder rapidement sans avoir à exécuter à nouveau une requête.

Les résultats récents respectent les autorisations actuelles et la liste des éléments les plus récents est visuellement distincte des résultats de recherche en direct. Comme auparavant, vous pouvez accéder à la recherche à partir de la page de destination Planning ou de n’importe quelle page à l’aide d’une combinaison de clavier.

Pour plus d’informations, voir [Présentation de Workspace](/help/quicksilver/planning/architecture/workspaces-overview.md).


## Prise en charge des champs de planification monétaire dans les tableaux de bord de la zone de travail

>[!NOTE]
>
>Aperçu : 25 juin 2026
>Version rapide de production : 15 juillet 2026
>Production pour tous : 16 juillet 2026

Vous pouvez désormais inclure des champs de planification monétaire dans des rapports de tableau, d’indicateur de performance clé et de graphique dans les tableaux de bord Zone de travail.

Avant cette amélioration, les champs de devise n’étaient pas pris en charge dans les tableaux de bord de la zone de travail.

Pour plus d&#39;informations, consultez [Utiliser des champs de devise dans les tableaux de bord de la zone de travail](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-canvas-dashboards/switch-currencies.md).

## Amélioration de l’interface des commandes de couleur des lignes

>[!NOTE]
>
>Aperçu : 22 juin 2026
>Version rapide de production : 15 juillet 2026
>Production pour tous : 16 juillet 2026

Nous avons mis à jour l’aspect de la commande Couleurs de ligne en mode Tableau.

Pour plus d’informations, voir [Gérer la vue de tableau](/help/quicksilver/planning/views/manage-the-table-view.md).

## Ajouter des choix par défaut pour les champs sélectionnés et de type Personnes

>[!NOTE]
>
>Aperçu : 18 juin 2026
>Version rapide de production : 15 juillet 2026
>Production pour tous : 16 juillet 2026

Lorsque vous créez un champ à sélection unique et multiple ou un champ de type Personnes , vous pouvez désormais indiquer une valeur par défaut pour ces champs. Les valeurs par défaut seront toujours appliquées lorsque le champ est visible sur un enregistrement.

Vous pouvez modifier les paramètres par défaut du champ après l’enregistrement. Vous pouvez remplacer les valeurs par défaut des champs lors de l’utilisation d’enregistrements.

Pour plus d’informations, consultez [Créer des champs](/help/quicksilver/planning/fields/create-fields.md).

## Améliorations de l’interface en mode Tableau

>[!NOTE]
>
>Aperçu : 11 juin 2026
>Version rapide de production : 15 juillet 2026
>Production pour tous : 16 juillet 2026

Nous avons mis à jour l’aspect de la vue Tableau pour les zones suivantes dans Workfront Planning :

* Toutes les pages de type d’enregistrement

* Toutes les pages de type d’enregistrement connectées, à l’exception des projets

Outre certaines modifications apportées à la navigation et à la conception, cette mise à jour comporte les améliorations suivantes :

* Ajout d’une ligne d’agrégation au bas du tableau qui synthétise les champs nombre, devise, pourcentage et certains champs de formule à l’aide des agrégateurs suivants : SOMME, AVG, MAX, MIN.

* Un format de date plus simple avec moins de types de format lors de l’ajout d’un champ de date.

* Possibilité de sélectionner un fuseau horaire visible par tous les utilisateurs, quel que soit le fuseau horaire de leur profil, lors de l’ajout d’un champ Date.

* Suppression de la numérotation des lignes pour un aspect plus épuré

* Zone de sélection de ligne persistante, au lieu d’être visible uniquement lorsque vous pointez sur la ligne

* Lignes de séparation de colonne persistantes pour une meilleure lisibilité

* Expérience de tri plus simple lors du tri à partir d’un en-tête de colonne

Pour plus d’informations, voir [Gérer la vue de tableau](/help/quicksilver/planning/views/manage-the-table-view.md).


## Les marques GenStudio for Performance Marketing peuvent désormais être ajoutées aux formulaires de demande Planning

>[!NOTE]
>
>Aperçu et production pour tous les clients : 5 juin 2026
>Disponible uniquement pour les clients Adobe Workfront Planning qui disposent également d’Adobe GenStudio for Performance Marketing.
>[!BADGE Hors planning]{type=Neutral}


Pour vous permettre d’ajouter des marques à vos campagnes en commençant par envoyer une demande, vous pouvez désormais ajouter le champ d’enregistrement connecté Marques à un formulaire de demande Planning.

Lorsqu&#39;un type d&#39;enregistrement Planning est associé au type d&#39;enregistrement Marques GenStudio, vous pouvez ajouter le champ Marques connectées à un formulaire de demande Planning associé au type d&#39;enregistrement Planning.

Pour plus d&#39;informations, consultez [Prise en main de l&#39;intégration d&#39;Adobe Workfront Planning et d&#39;Adobe GenStudio for Performance Marketing](/help/quicksilver/planning/planning-and-genstudio-integration/get-started-with-workfront-planning-and-genstudio-integration.md).


## Nouvel onglet Exemples d’espaces de travail ajouté à la page de destination Planification

>[!NOTE]
>
>Aperçu : 1er juin 2026
>Version rapide de production : 11 juin 2026
>Production pour tous : 16 juillet 2026


Nous avons ajouté l’onglet Exemples d’espaces de travail à la zone de destination Planification où vous pouvez afficher des exemples d’espaces de travail des bonnes pratiques. Les espaces de travail ne sont pas modifiables. Les responsables Workspace peuvent modifier les vues dans les exemples d’espaces de travail. L’onglet est visible pour les utilisateurs d’Administration standard et système.

Nous vous recommandons d’afficher les exemples d’espaces de travail et d’utiliser le lot de modèles multi-espaces de travail pour créer, modifier et partager les espaces de travail résultant de l’utilisation de ce modèle.  Le lot du modèle contient les mêmes espaces de travail que l’onglet Exemples d’espaces de travail .

Pour plus d’informations, voir [Présentation des espaces de travail](/help/quicksilver/planning/architecture/workspaces-overview.md).

>[!NOTE]
>
>La création d’espaces de travail à partir de lots de modèles n’est disponible que pour les organisations qui utilisent les packages Workflow Prime ou Ultimate.

## API Workfront Planning version 2

>[!NOTE]
>
>Disponible pour tous les clients : 28 mai 2026
>[!BADGE Hors planning]{type=Neutral}

La version 2 de l’API Workfront Planning est désormais disponible et étend considérablement les fonctionnalités de la version 1.

Les améliorations suivantes ont été apportées à la version 2 :

* Créez, mettez à jour et supprimez des espaces de travail, des types d’enregistrements et des champs par programmation.

* Gérer entièrement les enregistrements.
* Améliorations de la structure de l’URL, de la gestion des erreurs, de la pagination, du filtrage et des autorisations.
* Inclut des mises à jour partielles via PATCH
* Inclut les opérations d’enregistrement en bloc.

La version 1 reste disponible, bien que nous vous recommandons de passer à l’utilisation de la version 2.

>[!NOTE]
>
>Le connecteur Workfront Planning pour Fusion n’a pas été mis à jour vers la version 2 de l’API et continuera à utiliser la version 1 jusqu’à nouvel ordre.

Pour plus d’informations, voir [Principes de base de l’API Adobe Workfront Planning](/help/quicksilver/planning/general/planning-api-basics.md).

Pour connaître les spécifications de l’API Workfront Planning, consultez la documentation destinée aux développeurs de l’[API Workfront Planning](https://developer.adobe.com/wf-planning/).

## Octroi d’autorisations pour les enregistrements

>[!NOTE]
>
>Aperçu : 28 mai 2026
>Version rapide de production : 11 juin 2026
>Production pour tous : 16 juillet 2026


Vous pouvez désormais ajuster les autorisations d’enregistrements individuels pour contrôler qui peut les gérer dans un type d’enregistrement.

Par défaut, les utilisateurs héritent des autorisations d’enregistrement de l’espace de travail et du type d’enregistrement. Vous pouvez désormais remplacer les autorisations héritées sur des enregistrements spécifiques pour accorder un accès en lecture ou en gestion à un sous-ensemble d’utilisateurs. Les remplacements d’autorisations peuvent être appliqués à des enregistrements individuels ou mis à jour en bloc sur plusieurs enregistrements.

<!-- 
Laurel asked for this to be replaced with the above: 

Users inherit record permissions from the workspace and record type by default. To give only select users with record type permissions Manage permissions to only certain records, you can disable inherited permissions on select records and grant only those users Manage access to those records. You can adjust permissions for one record, or for multiple records at the same time, in bulk.

You can give users the following permissions levels: 

* View 
* Manage 
-->

>[!NOTE]
>
>* Les autorisations au niveau des enregistrements d’un utilisateur ne peuvent pas dépasser ses autorisations de type enregistrement. Par exemple, un utilisateur disposant d’un accès en lecture seule à un type d’enregistrement ne peut pas se voir accorder un accès en gestion à des enregistrements individuels de ce type.
>* Vous ne pouvez pas supprimer les autorisations d’un utilisateur d’un enregistrement pour le moment. Tout utilisateur disposant au moins d’un accès en lecture seule au type d’enregistrement peut afficher tous les enregistrements de ce type.

Pour plus d&#39;informations, voir [Partager des enregistrements](/help/quicksilver/planning/access/share-records.md).

## Ajout d’un type d’enregistrement global rationalisé

>[!NOTE]
>
>Aperçu : 28 mai 2026
>Version rapide de production : 11 juin 2026
>Production pour tous : 16 juillet 2026

Pour réduire les clics et vous aider à trouver rapidement les types d’enregistrements dont vous avez besoin, nous avons amélioré l’expérience d’ajout d’enregistrements afin qu’ils soient plus rapides et plus intuitifs lorsque vous ajoutez des types d’enregistrements globaux à un autre espace de travail.

Lorsque vous choisissez d&#39;ajouter un enregistrement à partir de types d&#39;enregistrements existants, vous verrez désormais immédiatement une liste de tous les types d&#39;enregistrements globaux disponibles.

Vous pouvez sélectionner et ajouter un ou plusieurs types d’enregistrements globaux en même temps directement à partir de cet écran.

Pour plus d&#39;informations, voir [Ajouter des types d&#39;enregistrements existants depuis un autre espace de travail](/help/quicksilver/planning/architecture/add-existing-record-types-from-another-workspace.md).

## Planning Designer est désormais disponible dans Beta pour tous les clients Workfront Planning

>[!NOTE]
>
>Aperçu : 28 mai 2026
>Version rapide de production : 11 juin 2026
>Production pour tous : 16 juillet 2026
>[!BADGE Dans Beta]{type=Neutral}

Vous pouvez désormais utiliser Adobe Planning Designer optimisé par l’IA pour configurer facilement vos espaces de travail et vos structures de données. Planning Designer prend en charge de nombreux éléments, de la création et la configuration des espaces de travail à la définition de champs et de formules, la gestion des enregistrements, la révision de l&#39;historique des modifications et la création de vues personnalisées.

Utilisé directement ou par l’intermédiaire de l’assistant d’IA, Planning Designer offre un environnement flexible et puissant pour créer et maintenir des informations structurées et connectées.

Un administrateur Workfront peut gérer la disponibilité de Planning Designer à partir de la zone Préférences système de la Configuration.

Pour plus d&#39;informations, consultez [Prise en main d&#39;Adobe Workfront Planning Designer](/help/quicksilver/planning/general/planning-ai-designer.md).


## Synchronisation des métadonnées de Planning vers AEM Assets

>[!NOTE]
>
>Aperçu et production pour tous : 28 mai 2026
>Disponible uniquement pour les clients Adobe Workfront Planning qui disposent également d’Adobe GenStudio for Performance Marketing et de Adobe Experience Manager.
>[!BADGE Hors planning]{type=Neutral}

Pour améliorer l’intégrité des données, nous avons publié une synchronisation transparente des métadonnées entre les types d’enregistrements GenStudio for Performance Marketing et AEM Assets lorsque les AEM Assets sont liés à des types d’enregistrements GenStudio dans Workfront Planning.

Les types d’enregistrements GenStudio for Performance Marketing suivants peuvent être connectés à AEM Assets : Campagne, Produit, Persona, Région et Canal.

Les informations ajoutées à un type d’enregistrement GenStudio dans Workfront Planning s’affichent dans un onglet Campaign distinct d’une ressource AEM dans AEM. Les informations sur le produit, le persona, la région et le canal de cette campagne s’affichent également dans cet onglet, en mode lecture seule.

Grâce à cette version, les métadonnées clés sont cohérentes sur les deux plateformes et reflètent les mises à jour en temps quasi réel, ce qui réduit la réconciliation manuelle.

Pour plus d&#39;informations, consultez [Gestion de l&#39;espace de travail GenStudio dans Adobe Workfront Planning](/help/quicksilver/planning/planning-and-genstudio-integration/manage-gen-studio-workspace-in-planning.md).

## Synchronisation des métadonnées entre Planning et les fragments de contenu AEM

>[!NOTE]
>
>Aperçu et production pour tous : 28 mai 2026
>Disponible uniquement pour les clients Adobe Workfront Planning qui disposent également d’Adobe GenStudio for Performance Marketing et de Adobe Experience Manager.
>[!BADGE Hors planning]{type=Neutral}

Pour améliorer l’intégrité des données, nous avons publié une synchronisation transparente des métadonnées entre les types d’enregistrements Planning dans l’espace de travail GenStudio et les fragments de contenu AEM lorsque les fragments de contenu sont liés à des campagnes GenStudio for Performance Marketing.

Les informations de campagne GenStudio s’affichent désormais dans l’onglet Métadonnées d’un fragment de contenu dans AEM.  Les informations sur le produit, le persona, la région et le canal de cette campagne s’affichent également dans cet onglet, en mode lecture seule.

Grâce à cette version, les métadonnées clés sont cohérentes sur les deux plateformes et reflètent les mises à jour en temps quasi réel, ce qui réduit la réconciliation manuelle.

Pour plus d&#39;informations, consultez [Gestion de l&#39;espace de travail GenStudio dans Adobe Workfront Planning](/help/quicksilver/planning/planning-and-genstudio-integration/manage-gen-studio-workspace-in-planning.md).

## Fonctionnalités de planification disponibles dans le serveur MCP Workfront

>[!NOTE]
>
>* Aperçu : 28 mai 2026
>* Version rapide de production : 11 juin 2026
>* Production pour tous : 16 juillet 2026

Les fonctionnalités de planification de Workfront sont désormais accessibles à partir du serveur MCP Workfront, de sorte que les équipes puissent référencer le contexte de planification et exécuter la configuration et les approbations avec les nouveaux outils de connecteur MCP.

Pour plus d’informations, voir [Outils de serveur Adobe Workfront MCP](/help/quicksilver/ai-in-workfront/workfront-mcp-server/workfront-mcp-server-tools.md).

## Mises à jour de la vue Liste

>[!NOTE]
>
>Aperçu : 27 mai 2026
>Version rapide de production : 11 juin 2026
>Production pour tous : 16 juillet 2026

Plusieurs types de champs dans la vue Liste ont été mis à jour afin d’inclure la navigation au clavier et d’autres améliorations.

Les champs à sélection multiple, à sélection unique et Personne désignée offrent désormais une navigation au clavier dans la vue Liste :

* Utilisez les flèches vers le haut et vers le bas de votre clavier pour vous déplacer dans la liste des personnes.

* Appuyez sur la barre d’espace pour sélectionner une personne ou pour supprimer une personne sélectionnée.

Sur les champs à sélection unique et multiple dans la vue Liste :

* Vous pouvez ajouter de nouvelles options directement à partir de l’éditeur si aucun résultat n’est trouvé. Notez que cette fonctionnalité peut ne pas être disponible sur toutes les listes.

* L’interaction avec les champs est désormais accessible à l’aide du clavier. Cela inclut la navigation entre les balises, les options de recherche et la liste à l’aide des flèches haut et bas. Appuyez sur la barre d’espace pour sélectionner un élément ou supprimer un élément sélectionné.

L’interface des champs de référence, tels que la saisie semi-automatique et les champs de recherche externe, a été améliorée.

En outre, lorsque disponible, l’expérience de glisser-déposer de colonnes a été améliorée visuellement.

Pour plus d&#39;informations, voir [Gérer la vue Liste dans Adobe Workfront Planning](/help/quicksilver/planning/views/manage-the-list-view.md).

## Les champs de référence Workfront sont activés comme champs de recherche pour les connexions Planning

>[!NOTE]
>
>Aperçu : 27 mai 2026
>Version rapide de production : 11 juin 2026\
>Production pour tous : 16 juillet 2026

Vous pouvez désormais ajouter des champs de référence Workfront en tant que champs de recherche lors de la connexion d&#39;un type d&#39;enregistrement Planning à un type d&#39;objet Workfront.

Par exemple, vous pouvez ajouter les informations sur le Portfolio, le Programme, le Groupe ou la Société de l&#39;objet Projet dans un champ de connexion au projet d&#39;une campagne dans Planning.

Pour plus d’informations, consultez la section [Connecter des types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).

## Nouveaux filtres pour la fonctionnalité de répartition de la vue du journal

>[!NOTE]
>
>Aperçu : 27 mai 2026
>Version rapide de production : 11 juin 2026
>Production pour tous : 16 juillet 2026

Vous pouvez désormais filtrer les informations dans la vue chronologique en fonction de critères correspondant aux objets inclus dans la répartition des enregistrements.

Avant cette amélioration, vous ne pouviez appliquer des filtres que pour les enregistrements principaux dans la vue chronologique.

Pour plus d’informations, consultez [Gérer la vue chronologique](/help/quicksilver/planning/views/manage-the-timeline-view.md).

## Nouvelle indication indiquant que les champs modifiés et supprimés affectent les formulaires de demande

>[!NOTE]
>
>Aperçu : 27 mai 2026
>Version rapide de production : 11 juin 2026
>Production pour tous : 16 juillet 2026

Nous vous rappelons que les champs d’enregistrement que vous modifiez ou supprimez peuvent avoir une incidence sur les formulaires de demande qui contiennent ces champs. Vous aurez désormais la possibilité de passer en revue les formulaires concernés et de vous assurer que les modifications que vous souhaitez apporter aux champs n’auront aucune incidence sur les informations existantes.

Pour plus d&#39;informations, voir [Modifier les paramètres de champ](/help/quicksilver/planning/fields/edit-fields.md).

## Modifier les demandes Planning envoyées

>[!NOTE]
>
>Aperçu : 27 mai 2026
>Version rapide de production : 11 juin 2026
>Production pour tous : 16 juillet 2026

Vous pouvez désormais modifier les demandes Planning après les avoir envoyées, avant qu&#39;un enregistrement ne soit créé à partir de la demande.

Les utilisateurs suivants peuvent modifier une demande envoyée :

* Créateur de la requête
* Gestionnaires Workspace de l’espace de travail dans lequel la demande a été envoyée
* Administrateurs et administratrices système

Avant cette amélioration, vous ne pouviez pas modifier les requêtes envoyées.

Pour plus d’informations, voir [Soumettre des demandes Adobe Workfront Planning pour créer des enregistrements](/help/quicksilver/planning/requests/submit-requests.md).

## Nouvelle fenêtre d’aperçu pour les fragments de contenu AEM

>[!NOTE]
>
>Aperçu et production pour tous les clients : 14 mai 2026
>[!BADGE Hors planning]{type=Neutral}

Pour une meilleure visibilité lorsque vous utilisez des fragments de contenu AEM connectés à des enregistrements Workfront Planning, nous avons ajouté une fenêtre d’aperçu qui affiche des informations sur les fragments dans Workfront Planning.

Cette fonctionnalité était auparavant disponible pour les ressources AEM et nous l’avons maintenant ajoutée aux fragments de contenu.

Pour plus d’informations, consultez [Connecter des enregistrements](/help/quicksilver/planning/records/connect-records.md).

## Champs de recherche désormais disponibles pour les fragments de contenu AEM dans Workfront Planning

>[!NOTE]
>
>Aperçu et production pour tous les clients : 14 mai 2026
>Disponible uniquement pour les clients et clientes Adobe Workfront Planning qui disposent également de Adobe Experience Manager.
>[!BADGE Hors planning]{type=Neutral}

Vous pouvez désormais ajouter les champs de recherche suivants lorsque vous connectez un type d’enregistrement Planning à un fragment de contenu AEM :

* Créé par
* Date de création
* Modifié par
* Modifié le

Avant cette amélioration, les champs de recherche n’étaient disponibles que pour les ressources et dossiers AEM.

Pour plus d’informations, consultez la section [Connecter des types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).



## Vues personnalisées pour la page Détails d&#39;un enregistrement

>[!NOTE]
>
>Aperçu : 14 mai 2026
>Version rapide de production : 11 juin 2026
>Production pour tous : 16 juillet 2026

Pour une meilleure flexibilité de visualisation de vos informations dans la page de détails d&#39;un enregistrement, nous avons introduit la possibilité de créer des vues personnalisées pour cette page.

Outre l&#39;ajout de deux vues de page de détails déjà créées, qui contiennent tous les champs d&#39;enregistrement ou uniquement les champs visibles en mode Tableau, vous pouvez désormais créer des vues personnalisées pour les pages de détails d&#39;un enregistrement. Les vues que vous créez sont visibles par tous ceux qui peuvent accéder à l&#39;enregistrement.

Cette mise à jour supprime le paramètre **Afficher tous les champs** et le remplace par des vues de détails personnalisées.

Pour plus d&#39;informations, voir [Gérer la page d&#39;enregistrement](/help/quicksilver/planning/records/manage-the-record-page.md).

## Ajouter des regroupements à une page d’enregistrement connecté Projets

>[!NOTE]
>
>Aperçu : 14 mai 2026\
>Production rapide : 11 juin 2026
>Production pour tous : 16 juillet 2026

Vous pouvez désormais regrouper vos informations dans la page Enregistrements connectés à des projets d’un enregistrement dans Workfront Planning. Cette fonctionnalité n&#39;existait pas dans ce domaine avant cette amélioration.

Pour plus d&#39;informations, consultez [Gérer la vue Liste](/help/quicksilver/planning/views/manage-the-list-view.md).

