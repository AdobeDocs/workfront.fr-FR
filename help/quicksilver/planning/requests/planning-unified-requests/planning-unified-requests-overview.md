---
title: Présentation des demandes unifiées de planification d’Adobe Workfront
description: Les requêtes unifiées constituent une expérience de formulaire de requête unique dans Workfront. Utilisez-la pour collecter les demandes de travail, les acheminer au bon endroit et contrôler qui peut voir, partager et agir sur chaque demande.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '987'
ht-degree: 3%
---

# Présentation des requêtes unifiées Adobe Workfront Planning

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">Les informations de cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de façon générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

La réception unifiée est une expérience de formulaire de demande unique dans Workfront. Utilisez-la pour collecter les demandes de travail, les acheminer au bon endroit et contrôler qui peut voir, partager et agir sur chaque demande.

## Rôle de l’entrée unifiée

- **Un formulaire peut créer différents objets de travail.** Un seul formulaire de demande peut créer un projet, une tâche ou un problème, en fonction du routage que vous configurez. Vous n’avez plus besoin d’un formulaire distinct pour chaque type d’objet.
- **Forms fonctionne sur plusieurs modules.** Lorsque vous créez un formulaire, vous choisissez le module, Workflow ou Planning. Les formulaires de workflow créent des objets de travail Workfront. Les formulaires Planning créent des enregistrements sous un type d&#39;enregistrement.
- **L&#39;accès est contrôlé par formulaire et par demande.** Vous décidez qui peut gérer un formulaire, qui peut l’envoyer et qui peut afficher chaque demande envoyée, y contribuer ou la gérer.

## Fonctionnalités principales

### Champs et paramètres des champs

Les administrateurs peuvent créer des champs directement dans le créateur de formulaires de saisie. Les nouveaux champs apparaissent également dans la bibliothèque de champs du créateur de formulaires personnalisés.

Tous les types de champs sont pris en charge, à l’exception des suivants :

- Connexion à la planification
- Agrégation des données
- Agrégation des données sur une seule ligne
- Documents

Les administrateurs peuvent utiliser les paramètres de champ disponibles dans le créateur de formulaires personnalisés pour chaque type de champ pris en charge. Certains paramètres peuvent ne pas être disponibles pour certains types de champs.

### Générateur de logique

Les administrateurs peuvent créer une logique de formulaire avancée dans un créateur basé sur l’interface utilisateur, sans syntaxe d’expression calculée nécessaire. Le créateur prend en charge les types logiques suivants :

| Type de logique | Fonctionnement |
| --- | --- |
| Validation | Vérifie les valeurs et affiche un message d’erreur personnalisé lorsque les conditions ne sont pas remplies |
| Éditabilité | Rend un champ modifiable ou en lecture seule |
| Valeur par défaut | Suggère des valeurs par défaut valides pour le champ et son type |
| Formatage | Applique un état de couleur (négatif, positif, informatif, remarque) et des styles de texte (gras, italique, souligné) |
| Afficher / ignorer | Affiche ou ignore les champs en fonction de conditions |

Le créateur de logiques prend en charge les champs de choix, de date et de saisie semi-automatique. La logique de formulaire existante est migrée vers le nouveau modèle logique.

### Création et routage d’objets

Dans **Paramètres → la création et le routage d&#39;objets**, l&#39;administrateur choisit ce qu&#39;une demande envoyée crée : un seul projet, une seule tâche ou un seul événement. Les paramètres affichés dépendent de ce choix. Voir Création d’un formulaire de demande unifié (unified-input-create-request-form.md) pour consulter l’ensemble des étapes.

### Partage et autorisations

**Demander des niveaux d&#39;accès**

| Niveau | Ce que la personne peut faire |
| --- | --- |
| Afficher | Afficher la demande et la commenter |
| Contribuer | Afficher, modifier et commenter |
| Gérer | Tout ce que Contribute autorise et supprime la demande |

- Les administrateurs peuvent définir l’autorisation par défaut que les expéditeurs reçoivent lorsqu’ils créent une demande. Les demandeurs se voient accorder un accès de niveau Gérer à leurs propres demandes par défaut, ou au niveau configuré par l’administrateur.
- Les administrateurs peuvent voir toutes les demandes et disposent d’un accès de niveau Gérer pour toutes.
- Les expéditeurs et les utilisateurs disposant d’un accès suffisant peuvent partager une demande avec des utilisateurs, des équipes, des rôles, des groupes et des sociétés spécifiques. Les personnes peuvent partager une demande uniquement à leur propre niveau d’accès ou en dessous :
  - Les utilisateurs peuvent partager des vues avec un accès en lecture seule.
  - Les utilisateurs de Contribute peuvent partager avec Afficher ou Contribuer.
  - Gérer les utilisateurs peuvent partager des ressources avec Afficher, Contribuer ou Gérer.
- Les utilisateurs disposant d’un accès de niveau Gérer à un type d’enregistrement Planning héritent d’un accès de niveau Gérer au formulaire de saisie et aux demandes envoyées via celui-ci.

**Qui peut créer et envoyer des formulaires**

- Les utilisateurs standard qui peuvent gérer un type d’enregistrement peuvent créer des formulaires pour celui-ci. Les créateurs bénéficient d’un accès de niveau Gérer aux formulaires qu’ils créent.
- Les utilisateurs légers/d’équipe et les utilisateurs gratuits (contributeurs) ne peuvent pas créer ni gérer de formulaires. Ils peuvent rechercher et envoyer des formulaires partagés avec eux.
- Les utilisateurs externes (c’est-à-dire les personnes sans compte Workfront) peuvent uniquement envoyer des messages par le biais d’un lien public. Ils ne peuvent pas rechercher de formulaires.

**Partage public de formulaires de workflow**

Un formulaire de workflow peut être partagé avec un lien public « Toute personne disposant du lien » afin que des personnes extérieures à Workfront puissent l’envoyer. Les émetteurs publics étant anonymes, chaque champ du formulaire doit être rempli par une personne externe. Workfront bloque le partage public, ou l’enregistrement, si le formulaire contient l’un des éléments suivants :

- Champs calculés
- Recherches internes
- Recherches externes
- Références de champ natives
- Champs de référence de connexion ou de planification (les références de type enregistrement sont autorisées)
- Champs privés (uniquement destinés aux administrateurs), y compris tout champ situé dans une section réservée aux administrateurs

Lorsqu’un formulaire est bloqué, Workfront répertorie les champs à supprimer. Le partage interne est toujours disponible. Les formulaires de réception de planification conservent leurs règles de partage publiques existantes.

Le partage public des formulaires de workflow est disponible uniquement s’il est activé pour votre environnement.

### Validations et commentaires

Un formulaire peut inclure des approbateurs. Chaque demande soumise par son intermédiaire est transmise à ces approbateurs pour examen. Seuls les approbateurs désignés peuvent approuver une demande. Des autorisations supérieures, y compris un accès administrateur, ne confèrent pas de droits d’approbation. Les commentaires suivent la demande d’accès. Toute personne disposant d’un accès en lecture seule ou d’un niveau supérieur peut donc commenter.

### Liste des demandes et statuts

La nouvelle liste de demandes effectue le suivi des demandes en cours. Il prend en charge les statuts de demande de problème hérités, y compris les statuts personnalisés, mappés un à un. Filtrer, regrouper, trier et formater tout le travail sur le champ de statut. Les utilisateurs peuvent ajouter des champs de tâche dans la liste des demandes envoyées. Les champs de projet, d’événement et de tâche sont combinés en un ensemble de champs de workflow dans le gestionnaire de colonnes.

## Limites connues et travaux en cours

- Les champs de document ne sont pas encore pris en charge. Une validation de principe permet d’évaluer si les documents peuvent être gérés sans objet parent.
- Les Forms qui ne sont pas liées à un objet parent (formulaires indépendants) ne sont pas encore implémentées. Aujourd&#39;hui, les formulaires sont créés à partir d&#39;un objet parent, tel qu&#39;un type d&#39;enregistrement Planning.


