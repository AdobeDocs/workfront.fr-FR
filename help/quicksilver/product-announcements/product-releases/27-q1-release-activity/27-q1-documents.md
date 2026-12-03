---
title: Améliorations des documents du premier trimestre 2027
description: Améliorations des documents du premier trimestre 2027
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: ff4e9e992a9f0cb216bc788a5811e7a34fb51f1b
workflow-type: tm+mt
source-wordcount: '624'
ht-degree: 4%
---

# Améliorations des documents du premier trimestre 2027

Cette page décrit les améliorations apportées aux documents avec la version du premier trimestre 2027 dans l’environnement Aperçu. Ces améliorations seront rendues disponibles comme indiqué, dans l’environnement de production.

Pour obtenir la liste de toutes les modifications disponibles à ce stade du cycle de publication du premier trimestre 2027, consultez [Aperçu de la version du premier trimestre 2027](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Déléguer les approbations de documents unifiés

>[!NOTE]
>
>Aperçu : 3 décembre 2026
>Version rapide de production : 17 décembre 2026
>Production pour tous : 21 janvier 2027

Vous pouvez désormais déléguer les approbations de vos documents unifiés à un autre utilisateur, qui peut approuver, rejeter ou marquer les révisions effectuées en votre nom pendant la période de délégation. Les décisions déléguées affichent les deux noms dans le workflow d’approbation, de sorte qu’il est clair qui a pris chaque décision.

Les approbations de documents et d’épreuves héritées ne sont toujours pas prises en charge.

Pour plus d’informations, voir [Déléguer des demandes d’approbation](/help/quicksilver/review-and-approve-work/manage-approvals/delegate-approval-requests.md).

## Évaluation des scénarios Workfront Fusion pour le stockage dans le cloud Adobe et révision et approbation unifiées

>[!NOTE]
>
>Il s’agit d’un outil d’évaluation de la migration en libre-service. Il n’est pas publié avec la fonctionnalité Workfront et ne modifie pas Workfront ni vos scénarios.


Vous pouvez désormais utiliser la compétence Évaluation de la migration de Fusion pour déterminer quels scénarios Workfront Fusion nécessitent des mises à jour avant de passer à une version de Workfront qui prend en charge l’espace de stockage dans le cloud Adobe et la révision et l’approbation unifiées.

La compétence s’exécute dans une plateforme agentique d’IA prise en charge, telle que Claude, ChatGPT ou Copilote, et lit vos scénarios via le serveur MCP Adobe Workfront Fusion. Pour chaque scénario affecté, il explique ce qui doit changer et ce qu’il faut faire ensuite.

Important : la compétence est un outil de migration qui ne modifie ni Workfront ni vos scénarios.

Pour plus d’informations, consultez [Mise à jour des scénarios Workfront Fusion pour la révision et l’approbation unifiées](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/fusion-remediation-for-unified-approvals.md).

## Nouvelles fonctionnalités d’Adobe Cloud Drive v1.2.0

>[!NOTE]
>
>Aperçu : 25 novembre 2026
>Version rapide de production : 25 novembre 2026
>Production pour tous : 25 novembre 2026
>[!BADGE Version simultanée]{type=Neutral}
>[!BADGE Workflow Ultimate]{type=Informative}

Adobe Cloud Drive v1.2.0 introduit de nouvelles façons de télécharger des fichiers, de gérer la synchronisation et d’utiliser votre contenu cloud :

* **Charger vers le cloud (chargement direct) :** cliquez avec le bouton droit de la souris sur un fichier dans le Finder ou l’Explorateur de fichiers pour le charger directement dans un projet de l’espace de stockage Adobe dans le cloud, sans le copier au préalable dans le dossier Adobe Cloud Drive. Surveillez la progression dans la section Chargement direct de l’activité de synchronisation.
* **Suspendre et reprendre la synchronisation :** Suspendre Adobe Cloud Drive en cas de connexion lente ou limitée, puis reprendre lorsque vous êtes prêt.
* **Historique des versions :** Parcourez les versions cloud enregistrées d’un fichier, modifiez les noms et descriptions des versions, puis revenez à une version antérieure.
* **Gérer le stockage local :** surveiller l&#39;utilisation du disque local, définir une limite de stockage et afficher les fichiers marqués comme Toujours sur cet appareil.
* **Activité de synchronisation :** passez en revue les chargements, téléchargements et modifications récents, et identifiez les éléments qui n’ont pas pu être synchronisés.
* **Ouvrir dans Workfront :** ouvrir l’emplacement Workfront d’un élément directement à partir du Finder, de l’Explorateur de fichiers ou de l’activité de synchronisation.

Pour plus d&#39;informations, voir [Utilisation d&#39;Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md) et [Dépannage d&#39;Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/troubleshoot-adobe-cloud-drive.md).

<!--

## Consistent review and approval buttons across documents

>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

Review and approval buttons now look and work the same everywhere you review documents: My approvals widget in Home, Document summary panel, the Document Details page, and the document preview page.

In addition to a new look and feel, some buttons have new names:

| Previous name | New name |
| --- | --- |
| Open proof | Open viewer |
| Review and approve | Make decision |
| Complete my review | Complete review |
| Open in Frame.io | Open viewer |

For more information, see [Review and approve documents](/help/quicksilver/documents/review-and-approve-documents.md).

-->

<!--

## Turn the Approved with changes decision on or off

>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

If your organization uses Adobe cloud storage, System Administrators can now turn the "Approved with changes" decision on or off for document approvals. When it's on, reviewers see three decisions (Approved, Approved with changes, and Needs Work) in both the Workfront approval interface and the Frame.io viewer. When it's off, reviewers see only Approved and Needs Work.

The setting lives on the Approval Settings page in Setup, and a live preview on that page shows exactly which decisions reviewers currently see.

For more information, see [Configure the Approved with changes decision](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/configure-approved-with-changes.md).

-->

## Configuration des notifications électroniques de révision et d’approbation unifiées


>[!NOTE]
>
>Aperçu : 5 novembre 2026
>Version rapide de production : 12 novembre 2026
>Production pour tous : 21 janvier 2027

Vous pouvez désormais configurer des notifications électroniques de révision et d’approbation unifiées. Workfront a toujours envoyé ces e-mails, mais vous ne pouviez pas les configurer jusqu’à présent. Il existe désormais 18 notifications regroupées en tant qu’Approbations unifiées et actives par défaut. Les administrateurs Workfront peuvent les activer ou les désactiver pour tous les utilisateurs dans la configuration et les utilisateurs peuvent les gérer dans leurs profils.

Dans le cadre de cette mise à jour, l’objet des e-mails pour ces notifications est légèrement modifié. Les objets s’affichent désormais avec le résultat, par exemple « Votre approbation est nécessaire le {Document} ». Les notifications sur le résultat global d’une approbation commencent par « Décision finale : » afin que vous puissiez les distinguer de la décision d’un approbateur individuel.

Pour plus d’informations, voir [Configurer les notifications d’événements pour tous les utilisateurs et utilisatrices du système](/help/quicksilver/administration-and-setup/manage-workfront/emails/configure-event-notifications-for-everyone-in-the-system.md).
