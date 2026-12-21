---
title: Créer Adobe Workfront Planning Unified Request Forms
description: Les requêtes unifiées constituent une expérience de formulaire de requête unique dans Workfront Planning. Utilisez-la pour collecter les demandes de travail, les acheminer au bon endroit et contrôler qui peut voir, partager et agir sur chaque demande.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T16:16:12.330Z'
TQID: 'https://experienceleague.adobe.com/NIO9f8e9U7PgCBZ-jItYK-mo4LtyJLM-voXD8tKyTDs'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4cf202e9fcb76213cce2c7d3bc1f2db38149ac92
workflow-type: tm+mt
source-wordcount: '977'
ht-degree: 7%
---

# Création de formulaires de demande unifiés Adobe Workfront Planning

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">Les informations de cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de façon générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Créez un formulaire de demande qui collecte les demandes et crée un projet, une tâche ou un événement en fonction de vos paramètres de routage. Pour plus d’informations, consultez la [présentation des demandes unifiées Adobe Workfront Planning](/help/quicksilver/planning/requests/planning-unified-requests/planning-unified-requests-overview.md).

## Conditions d’accès

Vous avez besoin de l’un des éléments suivants :

- Accès pour l’administration système
- Licence standard avec autorisation de création de formulaires (pour Planning, gérer l&#39;accès au type d&#39;enregistrement)

Les utilisateurs de Light/Team et de Free ne peuvent pas créer de formulaires.

## Avant de commencer

- Choisissez le module auquel le formulaire doit être destiné : Workflow ou Planification.
- Décidez de ce qu’une demande envoyée doit créer : un projet, une tâche ou un événement.
- Si le formulaire crée une tâche ou un événement, identifiez le projet de destination.
- Si vous prévoyez de partager le formulaire publiquement, n’utilisez pas de champs calculés, de recherches, de références de champs natifs, de champs de connexion ou de champs privés. Voir Partager le formulaire (#4-share-the-form).

## &#x200B;1. Création du formulaire

1. Démarrez un nouveau formulaire de demande.
2. Select du module : **Workflow** ou **Planification**.

   C’est ici que vous choisissez le module, et non le type d’objet. Vous choisissez le type d&#39;objet dans les paramètres de routage.
3. Nommez le formulaire.

## &#x200B;2. Ajouter et configurer des champs

1. Dans le créateur de formulaires de saisie, ajoutez des champs au formulaire. Pour créer un champ, utilisez l’option de création de champ dans le créateur. De nouveaux champs sont également ajoutés à la bibliothèque de champs dans le créateur de formulaires personnalisés.
2. Ouvrez les paramètres de chaque champ pour le configurer, tels que les libellés et le statut obligatoire.
3. Évitez ces types de champs, qui ne sont pas pris en charge : connexion Planning, cumul, cumul sur une seule ligne et documents.

### Ajouter une logique (facultatif)

Utilisez le générateur de logique pour ajouter des conditions sans écrire d’expressions.

| Type de logique | Configuration |
| --- | --- |
| Validation | Définissez les conditions et saisissez le message d’erreur qui s’affiche lorsqu’elles ne sont pas remplies |
| Éditabilité | Choisissez **Modifiable** ou **Lecture seule** lorsque les conditions sont remplies |
| Valeur par défaut | Select parmi les options de valeur par défaut proposées pour le type de champ |
| Formatage | Choisissez un état de couleur (Négatif, Positif, Informatif, Remarque) et des styles de texte (Gras, Italique, Souligné) |
| Afficher / ignorer | Définir les conditions qui affichent ou ignorent le champ |

La logique est prise en charge sur les champs de choix, de date et de saisie semi-automatique.

## &#x200B;3. Définir la création et le routage des objets

1. Accédez à **Paramètres → Création et routage d&#39;objets**.
2. Dans la liste déroulante **Action**, sélectionnez l&#39;une des options suivantes. Les paramètres ci-dessous dépendent de votre choix.

### Créer un seul projet

| Paramètre | Notes |
| --- | --- |
| Modèle de projet | Modèle utilisé pour la création du projet |
| Formulaires personnalisés | Formulaires personnalisés à joindre |
| Propriétaire du projet | Propriétaire du nouveau projet |
| Sélecteur de module | Workflow ou planification Select |

- Si vous sélectionnez **Workflow** dans le sélecteur de module, vous pouvez éventuellement définir un **Portfolio** et un **Programme**.
- Si vous sélectionnez **Planification**, vous devez définir le champ de connexion **Workspace**, **Type d’enregistrement**, **Enregistrement** et **Projet**.

### Créer une seule tâche

| Paramètre | Notes |
| --- | --- |
| Projet de destination | Requis |
| Cessionnaire | |
| Formulaires personnalisés | |
| Priorité | |
| Tâche parent | |

### Créer un seul problème

| Paramètre | Notes |
| --- | --- |
| Projet de destination | Requis |
| Type d&#39;événement | |
| Cessionnaire | |
| Formulaires personnalisés | |
| Priorité | |

> **Remarque :** Le fait de basculer entre « Créer une seule tâche » et « Créer un seul problème » préserve intentionnellement les champs partagés compatibles (projet parent, cessionnaire, priorité) et efface uniquement les champs non valides pour le type d’objet cible. <!--from Clint G in slack: https://workfront.slack.com/archives/C0CSDVBLXV3/p1797287893591089-->

<!--
Old, not accurate: 
Changing the **Action** clears any fields you already configured and shows only the fields for the new selection. Choose the action before you fill in the other settings.
-->

## &#x200B;4. Partage du formulaire

Choisissez qui peut envoyer le formulaire.

- **Partage interne :** partage avec des utilisateurs, des équipes, des rôles, des groupes ou des sociétés spécifiques. Cette option est toujours disponible.
- **Lien public (formulaires de workflow) :** activez l’option public (« Toute personne avec le lien ») dans la boîte de dialogue Partager, puis enregistrez. Si l’option publique n’apparaît pas, elle n’est pas activée pour votre environnement.

### Correction d’un message « ne peut pas partager » ou « ne peut pas enregistrer »

Workfront bloque un partage ou un enregistrement public si le formulaire comporte des champs que les utilisateurs externes ne peuvent pas utiliser. Le message répertorie les noms des champs.

- **Partage :** « Vous ne pouvez pas partager le formulaire publiquement, car il contient les champs suivants qui ne sont pas disponibles pour les utilisateurs externes : {fields}. Supprimez ces champs et réessayez. »
- **Enregistrement d&#39;un formulaire déjà public :** « Vous ne pouvez pas enregistrer ou publier le formulaire, car il est partagé publiquement et contient les champs suivants qui ne sont pas disponibles pour les utilisateurs externes : {fields}. Supprimez ces champs et réessayez. »

Pour corriger ce problème, supprimez les champs répertoriés, puis partagez ou enregistrez à nouveau. Les champs d’une section réservée aux administrateurs sont considérés comme restreints, même si les champs eux-mêmes ne sont pas marqués comme privés.

## &#x200B;5. Définition des autorisations de requête

1. Choisissez l&#39;autorisation par défaut que les émetteurs reçoivent sur leurs requêtes :
   - **Affichage :** peut afficher et commenter
   - **Contribution :** peut afficher, modifier et commenter
   - **Gérer :** tout ce que Contribute autorise, plus la suppression
2. Vous pouvez éventuellement ajouter des approbateurs. Chaque demande soumise via le formulaire leur est transmise pour approbation.

## &#x200B;6. Publication du formulaire

1. Examinez les champs, la logique, le routage et les paramètres de partage.
2. Publiez le formulaire.

Une publication est requise avant de pouvoir partager le formulaire à envoyer.

## &#x200B;7. Vérifier le formulaire

1. Ouvrez le formulaire en tant qu’expéditeur et envoyez une requête de test.
2. Vérifiez que le projet, la tâche ou l’événement approprié(e) est créé(e).
3. Dans la liste des demandes envoyées, confirmez que la demande apparaît avec le statut attendu.

## Dépannage

| Problème | Cause probable et solution |
| --- | --- |
| L’option de partage public est manquante | Le partage public n’est pas activé pour votre environnement. |
| Impossible d’enregistrer un formulaire | Le formulaire est partagé publiquement et contient un champ que les utilisateurs externes ne peuvent pas utiliser. Supprimer les champs répertoriés |
| Champs de routage disparus | Vous avez modifié l’**action**. Reconfigurer les champs pour la nouvelle sélection |
| Aucun type de champ n’est disponible | La planification de la connexion, le cumul, le cumul sur une seule ligne et les documents ne sont pas pris en charge |
| Les expéditeurs ne trouvent pas le formulaire | Les utilisateurs Light/Team et Free ne peuvent trouver que les formulaires partagés avec eux. Les utilisateurs externes ne peuvent envoyer des messages que par le biais d’un lien public |


