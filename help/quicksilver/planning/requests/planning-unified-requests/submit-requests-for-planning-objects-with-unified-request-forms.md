---
title: Envoi de demandes pour des objets Planning Workfront à l’aide d’un formulaire de demande unifié
description: Envoyez une demande par le biais d’un formulaire de demande unifié, puis suivez-la, partagez-la et collaborez-y.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:00:48.388Z'
TQID: 'https://experienceleague.adobe.com/RZCtTXokbyKv5otyrUjQq9HyTq3tRpaxOlp8ntbRwCU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '763'
ht-degree: 4%
---

# Envoyez des demandes pour des objets Workfront Planning à l’aide d’un formulaire de demande unifié

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">Les informations de cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de façon générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Envoyez une demande par le biais d’un formulaire de demande unifié, puis suivez-la, partagez-la et collaborez-y. Pour obtenir une vue d’ensemble de l’entrée unifiée, voir Aperçu de l’entrée unifiée (unified-input-overview.md).

## Qui peut soumettre une demande

| Type d’utilisateur | Comment ils envoient |
| --- | --- |
| Administrateurs et administratrices système | N’importe quel formulaire |
| Utilisateurs standard | Forms partagé avec eux, les formulaires qu&#39;ils gèrent ou (pour les formulaires Planning) les formulaires pour les types d&#39;enregistrements auxquels ils ont accès |
| Utilisateurs légers/d’équipe et gratuits (contributeurs) | Forms partagé avec eux |
| Utilisateurs externes (pas de compte Workfront) | Uniquement via un lien public. Ils ne peuvent pas rechercher de formulaires |

Si vous ne trouvez pas de formulaire, demandez au propriétaire du formulaire de le partager avec vous.

## Avant de commencer

- Assurez-vous que le formulaire est publié et partagé avec vous ou que vous disposez de son lien public.
- Si vous êtes un utilisateur de Workfront, connectez-vous avant d’ouvrir un formulaire interne.
- Si vous disposez d’un lien public, ouvrez-le lorsque vous êtes déconnecté. Les liens publics s’ouvrent uniquement pour les personnes qui ne sont pas connectées.

## Envoyez une demande

1. Ouvrez le formulaire de l’une des manières suivantes :
   - Recherchez le formulaire par nom (non disponible pour les utilisateurs externes).
   - Ouvrez le formulaire depuis un lien partagé avec vous.
   - Ouvrez le lien public (utilisateurs externes).
2. Renseignez les champs .
   - Renseignez tous les champs obligatoires.
   - Si un champ affiche un message d’erreur, corrigez la valeur. Certains champs comportent des règles de validation avec un message personnalisé.
   - Certains champs peuvent être en lecture seule, avoir une valeur par défaut ou apparaître uniquement après avoir répondu à d’autres champs. Cela est contrôlé par la logique du formulaire.
3. Envoyez le formulaire.

Après l’envoi, Workfront crée le projet, la tâche ou l’événement configuré pour le formulaire.

## Ce qui se passe après l’envoi

- **Votre accès :** Vous obtenez automatiquement un accès de niveau Gérer à votre demande ou au niveau d&#39;accès défini par l&#39;administrateur du formulaire. Vous ne pouvez pas supprimer votre propre accès de gestion.
- **Approbations :** Si le formulaire comporte des approbateurs, la demande leur est envoyée pour révision. Seuls les approbateurs désignés peuvent l&#39;approuver.
- **Soumetteurs externes :** Vous pouvez uniquement envoyer. Vous n’obtenez pas de compte Workfront ni d’accès à la demande.

## Suivre votre demande

1. Ouvrez la liste des demandes.
2. Recherchez votre demande. Vous voyez les demandes que vous avez envoyées et les demandes auxquelles vous avez eu accès.
3. Vérifiez la colonne **Statut**. Il affiche le statut exact de la demande, y compris les statuts personnalisés pour les demandes relatives aux événements.

Vous pouvez filtrer, regrouper, trier et formater la liste par statut. Vous pouvez également ajouter des champs de tâche sous forme de colonnes.

## Partage d’une requête

Vous pouvez partager une demande avec des utilisateurs, des équipes, des rôles, des groupes ou des sociétés spécifiques. Vous pouvez partager uniquement au niveau de votre propre niveau d’accès ou en dessous.

| Votre accès | Vous pouvez partager avec |
| --- | --- |
| Afficher | Afficher |
| Contribuer | Afficher ou contribuer |
| Gérer | Afficher, contribuer ou gérer |

1. Ouvrez la requête.
2. Sélectionnez **Partager**.
3. Ajoutez les personnes, les équipes, les rôles, les groupes ou les entreprises.
4. Choisissez un niveau d&#39;accès pour chacun.
5. Enregistrez.

## Niveaux d&#39;accès à une demande

| Niveau | Vous pouvez |
| --- | --- |
| Afficher | Afficher et commenter |
| Contribuer | Afficher, modifier et commenter |
| Gérer | Tout ce que Contribute autorise et supprime la demande |

Les administrateurs peuvent afficher et gérer toutes les requêtes. La suppression peut être limitée dans certaines configurations, de sorte qu’un utilisateur disposant d’un accès de niveau Gérer peut modifier une demande mais ne pas la supprimer.

## Commentaire sur une demande

Toute personne disposant d’un accès en lecture seule ou d’un niveau supérieur peut ajouter des commentaires, y compris les utilisateurs ayant accédé par partage ou héritage. Les approbateurs et les réviseurs peuvent également ajouter des commentaires.

1. Ouvrez la requête.
2. Entrez votre commentaire.
3. Publiez-le.

## Dépannage

| Problème | Cause probable et solution |
| --- | --- |
| Je ne trouve pas le formulaire | Les utilisateurs Light/Team et Free ne trouvent que les formulaires partagés avec eux. Demander au propriétaire du formulaire de le partager |
| Le lien public ne s’ouvre pas | Les liens publics s’ouvrent uniquement pour les utilisateurs déconnectés. Déconnectez-vous et réessayez |
| Je ne peux pas modifier ma demande | La modification nécessite un accès de niveau Contributeur ou supérieur. Demandez à une personne disposant d’un accès de niveau Gérer de le partager avec vous à ce niveau |
| Je ne peux pas supprimer ma demande | La suppression nécessite un accès de niveau Gérer et peut être limitée par la configuration du formulaire |
| Je ne peux pas approuver une demande | Seuls les approbateurs désignés peuvent l&#39;approuver, quelles que soient les autres autorisations |
| Ma demande n’apparaît pas dans la liste | La liste affiche les requêtes que vous avez envoyées ou auxquelles vous avez accès. Vérifier vos filtres |

