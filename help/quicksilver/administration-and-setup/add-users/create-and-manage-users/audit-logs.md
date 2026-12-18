---
title: Vue d’ensemble des journaux d’audit
user-type: administrator
product-area: system-administration;user-management
navigation-topic: create-and-manage-users
description: En tant qu’administrateur ou administratrice Adobe Workfront, vous pouvez effectuer le suivi des modifications utilisateur déclenchées dans le système au cours des 90 derniers jours à l’aide des journaux d’audit.
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 6adb4146-42fd-4eda-b46f-c61d7ff71df6
TQID: 'https://experienceleague.adobe.com/b8KE8bhRtjvjNMP7PITNODthh1ihA-RufLVZZFo427A'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4957f3f7f5c299a052244809ed80d805a24c2a99
workflow-type: tm+mt
source-wordcount: '1661'
ht-degree: 79%
---
# Vue d’ensemble des journaux d’audit

<!--Audited: 08/2025-->

En tant qu’administrateur ou administratrice Adobe Workfront, vous pouvez effectuer le suivi des modifications utilisateur déclenchées dans le système au cours des 90 derniers jours à l’aide des journaux d’audit décrits ci-dessous.

Pour plus d’informations sur l’affichage et le filtrage de ce que vous souhaitez voir dans ces journaux d’audit, voir [Afficher et exporter des journaux d’audit](../../../administration-and-setup/add-users/create-and-manage-users/view-and-export-audit-logs.md).

## Informations disponibles dans un journal d’audit

Les champs suivants sont enregistrés dans chaque entrée du journal d’audit :

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Date et heure</td> 
   <td>Moment où l’action s’est produite.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Type de journal</td> 
   <td>Type du journal d’audit, tel que Niveau d’accès ou Formulaire personnalisé.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nom d'utilisateur</td> 
   <td> <p>Nom de l’utilisateur ou l’utilisatrice qui a effectué l’action.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Action</td> 
   <td> Actions effectuées par la personne, telles que Modifier, Créer et Supprimer. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objet</td> 
   <td> Nom de l’objet affecté par l’action. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Détails</td> 
   <td>Informations supplémentaires sur l’action. Placez le pointeur de la souris sur le texte pour lire le message complet.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adresse IP</td> 
   <td> <p>Adresse IP de la personne ayant exécuté l’action au moment de l’action.</p> <p>L’adresse IP n’est pas disponible pour certaines actions système.</p> </td> 
  </tr> 
 </tbody> 
</table>

## Types de journaux d’audit et actions qui les déclenchent

* [Tous les types de journaux](#all-log-types)
* [Niveau d’accès](#access-level)
* [Profils professionnels](#business-profiles)
* [Règles métier](#business-rules)
* [Entreprise](#company)
* [Condition](#condition)
* [Champ personnalisé](#custom-field)
* [Formulaire personnalisé](#custom-forms)
* [Section personnalisée](#custom-section)
* [Taux de change](#exchange-rate)
* [Groupe](#group)
* [Fonction](#job-role)
* [Conversion Portfolio](#portfolio-conversion)
* [Dossier principal](#primary-folder)
* [Priorité](#priority)
* [Préférence du projet](#project-preference)
* [Gravité](#severity)
* [Statut](#status)
* [Actualisation du sandbox](#sandbox-refresh)
* [Préférences des tâches et des problèmes](#tasks-issues-preferences)
* [Utilisateur](#user)
  <!--* [Login Attempt](#login-attempt)-->

### Tous les types de journaux

Les journaux d’audit enregistrent les éléments suivants :

* Une connexion réussie
* Une déconnexion explicite
* Un événement d’échec de connexion traité par Workfront, y compris les événements reçus de son service d’authentification après l’intégration à Adobe Admin Console.

La couverture dépend du flux d’authentification. Ces journaux ne constituent pas un enregistrement complet des échecs des tentatives d’authentification d’Adobe IMS ou de fournisseurs d’identité externes. En outre, toutes les expirations ou terminaisons de session ne sont pas nécessairement enregistrées.

Les entrées ne font pas la distinction entre activité de navigateur et activité mobile et ne représentent pas nécessairement une nouvelle connexion interactive.

Lorsqu’un administrateur Workfront utilise Connexion en tant que , l’entrée d’audit de connexion résultante affiche Système dans le champ Nom d’utilisateur plutôt que le nom d’un utilisateur individuel. L’attribution système est également utilisée pour d’autres événements système et n’identifie pas, en elle-même, une action « Connexion en tant que ».

### Niveau d’accès {#access-level}

Le système génère une entrée de journal de niveau d’accès lorsqu’une personne effectue l’une des actions suivantes :

* Crée un niveau d’accès
* Supprime un niveau d’accès
* Modifie un niveau d’accès :

  * Modifie le type de licence
  * Modifie les autorisations en ce qui concerne les projets, tâches, problèmes, Portfolios, programmes, rapports, documents, utilisateurs, utilisatrices ou modèles

    >[!NOTE]
    >
    >Le système n’enregistre aucune modification des autorisations dans les données financières ou dans les types d’accès suivants : Afficher et Modifier.
    >
    >Par exemple, si une personne passe le type d’accès Planificateur ou planificatrice d’Afficher à Modifier, le système n’affiche pas les informations contenues dans le menu déroulant Affiner vos paramètres.

### Profils professionnels

Le système génère une entrée du journal d’audit du profil professionnel lorsqu’un utilisateur effectue l’une des opérations suivantes :

* Crée un profil d’entreprise
* Modifie un profil d’entreprise :
* Supprime un profil d’entreprise

### Règles métier

Les règles métier ne sont disponibles que pour les clients qui ont acheté un package Ultimate Workfront. Pour plus d&#39;informations, voir [Créer et modifier des règles métier](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/business-rules.md).

Le système génère une entrée du journal d’audit des règles métier lorsqu’un utilisateur effectue l’une des opérations suivantes :

* Crée une règle métier
* Modifie une règle métier :

  * Modifie le nom.
  * Ajoute ou supprime des expressions
  * Change un déclencheur

* Supprime une règle métier

### Entreprise {#company}

Le système génère une entrée de journal d’audit d’une entreprise lorsqu’un utilisateur ou une utilisatrice effectue l’une des opérations suivantes :

* Crée une entreprise.
* Modifie une entreprise :

  * Modifie le nom.
  * Ajoute ou supprime des personnes membres.
  * Ajoute, modifie ou supprime la valeur dans son champ Groupe.
  * Ajoute ou modifie un taux de facturation d’entreprise pour une fonction.
  * Supprime un taux de facturation d’entreprise pour une fonction.
  * Définit cette variable comme entreprise principale pour l’organisation.
  * Joint ou supprime un formulaire personnalisé.

* Supprime une entreprise.

Pour plus d’informations sur les statuts, voir [Vue d’ensemble des statuts](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/statuses-overview.md).

### Condition {#condition}

Le système génère une entrée de journal d’audit d’une condition lorsqu’un utilisateur ou une utilisatrice effectue l’une des opérations suivantes :

* Crée une condition.
* Modifie une condition :

  * Modifie le nom.
  * Modifie la couleur
  * Définit comme valeur par défaut
  * Modifie ou supprime la description de la condition.
  * Masque ou affiche la condition.

* Supprime une condition.

Pour plus d’informations sur la configuration des fonctions, voir [Créer ou modifier une condition personnalisée](../../../administration-and-setup/customize-workfront/create-manage-custom-conditions/create-edit-custom-conditions.md).

### Champ personnalisé {#custom-field}

Le système génère une entrée de journal d’audit d’un champ personnalisé lorsqu’un utilisateur ou une utilisatrice effectue l’une des actions suivantes :

* Crée un champ personnalisé.
* Modifie un champ personnalisé :

  * Modifie le nom, le libellé, les instructions ou le format de l’API
  * Modifie le type d’affichage.

    Cette option est disponible uniquement si le champ est de l’un des types suivants : une seule ligne, paragraphe, liste déroulante, case à cocher, case d’option.

  * Modifie la taille du champ.

    Cette option n’est disponible que si le champ possède l’un des types suivants : une seule ligne, paragraphe, texte enrichi

  * Ajoute, supprime ou masque un choix de champ.
  * Modifie une valeur ou un libellé de choix de champ.
  * Configure le choix du champ à sélectionner ou non par défaut.
  * Configure un champ déroulant pour permettre plusieurs sélections ou une sélection unique.
  * Configure un champ de date pour afficher ou non l’heure.
  * Modifie l’hyperlien ou modifie la valeur d’un champ de texte descriptif.

* Supprime un champ personnalisé.
* Partage un champ personnalisé.

### Formulaire personnalisé {#custom-form}

Le système génère une entrée de journal d’audit de formulaire personnalisé lorsqu’un utilisateur ou une utilisatrice effectue l’une des actions suivantes :

* Modifie un formulaire personnalisé.
* Modifie un formulaire personnalisé :

  * Modifie le nom ou la description.
  * Active ou désactive la fonction Est actif.
  * Ajoute ou supprime un champ ou une section.
  * Pour une section personnalisée, modifie un paramètre sous Paramètres supplémentaires.
  * Remplace un champ par obligatoire ou non obligatoire.
  * Modifie un calcul dans un champ personnalisé.
  * Masque ou affiche la formule associée à un champ calculé dans le texte de survol Instructions.
  * Active ou désactive la mise à jour des calculs précédents.
  * Ajoute ou modifie la logique du champ

    <!--   
     <li data-mc-conditions="QuicksilverOrClassic.Draft mode"><p>Adds or changes a filter for a typeahead field</p></li>   
     -->

* Modifie un formulaire personnalisé.
* Partage un formulaire personnalisé.

### Section personnalisée {#custom-section}

Le système génère une entrée de journal d’audit Section personnalisée lorsqu’un utilisateur ou une utilisatrice effectue l’une des actions suivantes dans un formulaire personnalisé :

* Crée une section personnalisée.
* Modifie le nom ou de la description d’une section personnalisée.
* Supprime une section personnalisée.

Pour plus d&#39;informations sur les sections personnalisées dans les formulaires personnalisés, voir [Créer un formulaire personnalisé](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

### Taux de change {#exchange-rate}

Le système génère une entrée de journal d’audit Taux de change lorsqu’un utilisateur ou une utilisatrice effectue l’une des actions suivantes :

* Crée un taux de change.
* Modifie un taux de change :

  * Ajoute une devise.
  * Modifie le taux de la devise.
  * Définit la devise comme devise de base (par défaut) pour tous les projets et rapports du système.

* Supprime un taux de change.

Pour plus d’informations sur la configuration des taux de change, voir [Configurer les taux de change](../../../administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md).

### Groupe {#group}

Le système génère une entrée de journal d’audit Groupe lorsqu’un utilisateur ou une utilisatrice effectue l’une des actions suivantes :

* Crée un groupe.
* Supprime un groupe.
* Modifie un groupe :

  * Ajoute ou supprime des utilisateurs et utilisatrices.
  * Ajoute ou supprime des sous-groupes.

### Fonctions {#job-role}

Le système génère une entrée de journal d’audit Fonctions lorsqu’un utilisateur ou une utilisatrice effectue l’une des actions suivantes :

* Crée une fonction.
* Modifie une fonction :

  * Modifie le nom.
  * Ajoute, modifie ou supprime la description.
  * Ajoute, modifie ou supprime le coût par heure (Coût/heure).
  * Ajoute, modifie ou supprime le taux de facturation (Fact/Hr.).

* Supprime une fonction.

Pour plus d’informations sur la configuration des fonctions, voir [Créer et gérer des fonctions](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md).

### Conversion du portfolio

Enregistre le moment où un portefeuille est converti pour utiliser le stockage d’entreprise.

Pour plus d’informations, consultez [Présentation de l’espace de stockage dans le cloud Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).

### Dossier principal

Les modifications apportées à la création, au changement de nom, au déplacement, à la suppression et au partage d’enregistrements dans le dossier de documents principal associé à une tâche ou à un projet de problème qui stocke des documents d’espace de stockage Adobe.


<!--

### Login Attempt {#login-attempt}

this filter was removed, no longer visible in the UI; however this information is still visible if you choose "All Log Types", so I moved what Garnik Nersisyan told me to update here to that section instead - see slack - https://workfront.slack.com/archives/CK10D8X53/p1795437469739109?thread_ts=1795162441.606009&cid=CK10D8X53
-->

<!--
Old note for this section:
Delete me October 2026
-->

<!--
Old text, Garnik asked me to replace it with the below text instead:

The system generates a Login Attempt audit log entry when a user does one of the following actions:

* Logs in, logs out, or fails a login attempt in Workfront (in a browser and in the mobile app)
* Logs in, logs out, or fails a login attempt in any Workfront integration (such as Workfront for Slack)
* Logs in or logs out of the Workfront API

Login Attempt Logs do not record when a Workfront administrator uses the Log In As feature.
-->

<!--

I got a slack from Miyuki Hazeyama and Garnik Nersisyan on Dec 2 that said this is still working, so I made the note available again (above) and I hid this note because they said this is inaccurate: 

>[!NOTE]
>
>Because all organizations have been onboarded to the Adobe Admin Console, this feature is no longer available.See your network or IT administrator if you need more information.
-->

<!-- 
this info is valid, per Garnik, but needs to be under All Log Types; I moved it there: 

The audit logs record the following: 

* A successful login
* An explicit logout
* A failed-login event processed by Workfront, including events received from its authentication service after Adobe Admin Console onboarding.

Coverage depends on the authentication flow. These logs are not a complete record of failed Adobe IMS or external identity-provider authentication attempts, and not every session expiration or termination is necessarily recorded. 

Entries do not distinguish browser from mobile activity and do not necessarily represent a fresh interactive login.

When a Workfront administrator uses Log In As, the resulting login audit entry displays System in the User Name field rather than an individual user's name. System attribution is also used for other system-context events and does not, by itself, identify a Log In As action.
-->


### Priorité {#priority}

Le système génère une entrée de journal d’audit Priorité lorsqu’un utilisateur ou une utilisatrice effectue l’une des actions suivantes :

* Crée une priorité.
* Modifie une priorité :

  * Modifie le nom.
  * Modifie la couleur
  * Définit comme valeur par défaut
  * Ajoute, modifie ou supprime la description de la priorité
  * Masque ou affiche la priorité

* Supprime une priorité

Pour plus d’informations sur la configuration des priorités, voir [Créer et personnaliser les priorités](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-priorities.md).

### Préférence du projet {#project-preference}

Le système génère une entrée de journal d’audit Préférences du projet lorsqu’une personne effectue l’une des actions suivantes :

* Crée un calendrier personnalisé
* Modifie une préférence de projet :

  * La verrouille ou déverrouille
  * Modifie l’un de ses paramètres
  * L’active, la désactive ou la modifie
  * Modifie un calcul de chronologie

* Supprime un trimestre personnalisé

Pour plus d’informations sur les préférences de projet, voir [Configurer les préférences de projet à l’échelle du système](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

### Gravité {#severity}

Le système génère une entrée de journal d’audit de gravité lorsqu’une personne effectue l’une des actions suivantes :

* Crée une gravité de problème
* Modifie une gravité de problème :

  * Modifie le nom.
  * Modifie la couleur
  * Définit comme valeur par défaut
  * Modifie ou supprime la description de la gravité
  * Masque ou affiche la gravité

* Supprime une gravité de problème

Pour plus d’informations sur la configuration des fonctions, voir [Créer ou personnaliser la gravité des problèmes](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-issue-severities.md).

### Actualisation du sandbox

Enregistre la planification et l’annulation d’une actualisation de sandbox. Il n’enregistre pas la fin de l’actualisation.

### Statut {#status}

Le système génère une entrée de journal d’audit Statut lorsqu’une personne effectue l’une des actions suivantes :

* Crée un statut au niveau du système ou du groupe
* Modifie un statut au niveau du système ou du groupe :

  * Modifie le nom.
  * Fait du statut le statut par défaut
  * La verrouille ou déverrouille
  * Le masque ou annule son masquage
  * Modifie la couleur ou la description

* Supprime un statut au niveau du système ou du groupe

Pour plus d’informations sur les statuts, voir [Vue d’ensemble des statuts](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/statuses-overview.md).

### Préférences des tâches et des événements {#tasks-issues-preferences}

Le système génère une entrée de journal d’audit des préférences relatives aux tâches et problèmes lorsqu’une personne modifie une préférence relative aux tâches et problèmes de l’une des manières suivantes :

* Verrouille ou déverrouille une préférence
* Modifie le paramètre d’une préférence
* Modifie un paramètre Accès pour les tâches, les problèmes ou les requêtes

Pour plus d’informations sur les préférences relatives aux tâches et problèmes, voir [Configurer les préférences en matière de tâches et de problèmes à l’échelle du système](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md).

### l’utilisateur ou de l’utilisatrice {#user}

Le système génère une entrée de journal d’audit utilisateur lorsqu’une personne effectue l’une des actions suivantes :

* Crée une personne

  <!--
  DRAFTED IN FLARE:
  Gevorg checking with Jonah on whether this note should be here:
  
  -->

  >[!NOTE]
  >
  >Comme toutes les organisations ont été intégrées à Adobe Admin Console, cette fonctionnalité n’est plus disponible.Consultez votre administrateur ou administratrice réseau ou informatique si vous avez besoin de plus d’informations.

* Supprime une personne
* Modifie le niveau d’accès, l’entreprise, l’équipe ou le groupe d’une personne.
* Active une personne.
* Désactive une personne.
