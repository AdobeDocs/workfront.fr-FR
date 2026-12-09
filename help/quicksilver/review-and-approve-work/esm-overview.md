---
product-area: documents
navigation-topic: approvals
title: Présentation de l’espace de stockage dans le cloud Adobe
description: Présentation de l’espace de stockage dans le cloud Adobe
author: Courtney
feature: Work Management, Digital Content and Documents
recommendations: noDisplay, noCatalog
exl-id: 16c564a9-abd7-4b07-be3e-9c823f40177d
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/YOO4BspMzbMr8iPoXRBKK65IbU5yfpiJndNuYvYF5SM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 0b888ca2331d2564924477e02226e08d3ec6ceb0
workflow-type: tm+mt
source-wordcount: '1236'
ht-degree: 3%
---
# Présentation de l’espace de stockage dans le cloud Adobe

Le stockage dans le cloud d’Adobe est une solution de stockage dans le cloud qui sert de référentiel central pour les ressources de l’ensemble des produits d’entreprise Adobe. L’intégration de Workfront et Frame.io repose sur le stockage cloud Adobe, ce qui permet une collaboration et une gestion des ressources transparentes entre ces plateformes.

Cette option de stockage permet également des intégrations de gestion des ressources à d’autres produits Adobe, y compris les applications Adobe Creative Cloud. Pour plus d’informations, consultez [Présentation des projets Adobe Creative Cloud](/help/quicksilver/documents/adobe-creative-cloud-projects/adobe-creative-cloud-projects-overview.md).

## Principales fonctionnalités

* **Couche de stockage unifié** : le stockage cloud Adobe agit comme un serveur principal de stockage partagé pour Workfront, Frame.io, Document Cloud et Creative Cloud. Cela permet une collaboration et une gestion des ressources transparentes sur ces plateformes.

* **Activation de Content supply chain** : l’espace de stockage dans le cloud d’Adobe est un composant fondamental pour la vision d’Adobe Content Supply chain, qui permet aux équipes de gérer les ressources en cours de travail sans avoir à effectuer de téléchargements manuels ou de rechargements dans diverses applications Adobe.

* **Autorisations et accès centralisés** : le stockage dans le cloud Adobe prend en charge les contrôles d’accès au niveau de l’entreprise, en s’intégrant à Adobe IMS (système Identity Management) pour des autorisations utilisateur sécurisées et évolutives.

* **Visibilité de bout en bout des ressources** : Assets stocké dans l’espace de stockage cloud Adobe peut être affiché et géré directement dans les applications Workfront, Frame.io et Creative Cloud, fournissant ainsi des métadonnées, un contrôle de version et des journaux d’audit cohérents.

* **Intégration aux workflows de révision et d’approbation** : le stockage dans le cloud Adobe permet des workflows de révision et d’approbation créatifs en servant de source de vérité pour toutes les ressources, en s’assurant que le suivi des commentaires et des approbations est centralisé.

* **Gestion évolutive du stockage et des quotas** : le stockage dans le cloud Adobe offre des options de stockage évolutives et un suivi unifié des quotas pour tous les produits Adobe.

## Intégration aux workflows de révision et d’approbation

L’intégration de Workfront et Frame.io utilise l’espace de stockage cloud d’Adobe pour fournir une expérience de révision et d’approbation unifiée. Cette intégration permet aux coordinateurs de projet de gérer les projets et de planifier le travail dans Workfront, tandis que les créatifs, les spécialistes marketing et les parties prenantes peuvent examiner et approuver les ressources dans Frame.io. Cela permet de s’assurer que toutes les parties prenantes ont accès aux dernières versions des ressources et que les commentaires sont centralisés au même endroit.

Pour plus d&#39;informations sur l&#39;intégration de Workfront et Frame.io, consultez [Aperçu de la révision et de l&#39;approbation unifiées](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/document-approvals-overview.md).

## Différences entre le stockage dans le cloud Adobe et le stockage Workfront hérité

Les environnements Workfront existants combinent l’espace de stockage cloud Adobe et l’ancien espace de stockage Workfront. Tous les objets créés avant la publication de l’espace de stockage dans le cloud d’Adobe utilisent l’ancien stockage Workfront.

Une fois que vous avez activé le stockage dans le cloud Adobe dans votre environnement, vous pouvez créer des projets de stockage dans le cloud Adobe et des projets de stockage Workfront hérités.

>[!NOTE]
>
>Les nouveaux environnements nets disposent par défaut d’un stockage dans le cloud Adobe activé et n’ont pas la possibilité d’utiliser le stockage Workfront hérité.


### Documents

#### Zone Nouveaux documents

La nouvelle zone Documents est une zone de documents unifiés repensée pour le stockage dans le cloud Adobe.

Cette interface mise à jour simplifie la navigation, améliore la clarté et permet aux équipes de gérer plus facilement les révisions et les approbations dans un environnement unifié. Pour plus d&#39;informations, consultez la présentation de la zone [Documents](/help/quicksilver/documents/managing-documents/documents-area.md).

#### Nouveau modèle d’autorisation de document

>[!IMPORTANT]
>
>Dans l’espace de stockage cloud Adobe, les autorisations de document fonctionnent différemment de l’espace de stockage Workfront hérité. Les documents héritent des autorisations du projet, de la tâche ou du problème auxquels ils sont liés.

Les documents ne peuvent pas être partagés individuellement. Au lieu de cela, le système génère automatiquement un dossier pour chaque tâche ou événement et hérite des autorisations de la tâche ou de l’événement. Tous les documents chargés vers la tâche ou l’événement sont stockés dans ce dossier généré.

Pour plus d’informations sur le nouveau modèle d’autorisation de document, consultez [Présentation des autorisations d’objet et des niveaux d’accès pour le modèle de stockage dans le cloud Adobe](/help/quicksilver/review-and-approve-work/esm-access-permissions.md).

##### Objets liés dans des dossiers

Au niveau du projet, les dossiers générés par le système affichent un objet lié. Le dossier est automatiquement nommé de la même manière que la tâche ou l’événement auquel il appartient. Les dossiers liés permettent au système de déterminer la tâche ou le problème sur lequel le dossier doit s’afficher.

Pour plus d&#39;informations, voir [Fonctionnement des autorisations de document](/help/quicksilver/review-and-approve-work/esm-access-permissions.md#how-document-permissions-work).

#### Adobe Cloud Drive

Adobe Cloud Drive est une application de bureau qui monte vos projets de stockage dans le cloud Adobe en tant que lecteur sur votre ordinateur Mac ou Windows. Vous pouvez ouvrir, modifier et enregistrer des fichiers dans n’importe quelle application pendant qu’Adobe Cloud Drive synchronise votre travail avec l’espace de stockage dans le cloud d’Adobe. Pour plus d’informations, consultez [Présentation d’Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/adobe-cloud-drive-overview.md).

## Objets Workfront

Le tableau ci-dessous compare les fonctionnalités de l’espace de stockage dans le cloud Adobe et de l’ancien espace de stockage Workfront pour les objets Workfront.

Les objets Workfront incluent les portfolios, les programmes, les projets, les modèles, les tâches et les événements.

| Espace de stockage Adobe | Stockage Workfront hérité |
|---|---|
| <ul><li>Utilise le stockage dans le cloud d’Adobe</li><li>Intégré à Frame.io</li><li>Utilise la nouvelle expérience Documents</li><li>Applique des conventions de nommage strictes</li><li>Le partage direct de documents n’est pas disponible.</li><li>Les documents sont disponibles dans d’autres produits Adobe tels que Frame.io et Creative Cloud</li></ul> | <ul><li>Utilise le stockage Workfront</li><li>Utilise le lecteur de vérification</li><li>Prend en charge le partage de documents individuels</li></ul> |

### Déplacer, copier et convertir des objets

Vous pouvez déplacer, copier et convertir des objets entre l’espace de stockage cloud d’Adobe et l’espace de stockage Workfront hérité, avec certaines limitations.

### Déplacer et copier des objets

Le tableau ci-dessous indique où déplacer ou copier des objets Workfront en fonction de leur modèle de stockage :

| De | À | Tâches, sous-tâches, événements et tâches de modèle | Projets et programmes |
|---|---|---|---|
| Stockage Workfront hérité | Stockage Workfront hérité | Oui | Oui |
| Espace de stockage Adobe | Espace de stockage Adobe | Oui | Oui |
| Stockage Workfront hérité | Espace de stockage Adobe | Oui | Non |
| Espace de stockage Adobe | Stockage Workfront hérité | Non | Non |

>[!NOTE]
>
>Lorsque vous déplacez ou copiez un objet de stockage Workfront hérité vers l’espace de stockage Adobe, ses documents, dossiers de fichiers, épreuves et workflows d’approbation restent dans le projet ou modèle d’origine. Pour plus d’informations, voir [Portabilité des objets](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) dans [En quoi consiste l’espace de stockage dans le cloud d’Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md) ?

### Convertir les objets

Dans trois cas spécifiques, vous pouvez convertir un objet de stockage Workfront hérité en espace de stockage Adobe :

* Convertissez une tâche de stockage Workfront héritée en projet de stockage dans le cloud Adobe.
* Convertissez un ancien portfolio de stockage Workfront en portfolio de stockage dans le cloud Adobe.
* Créez un projet de stockage dans le cloud Adobe à partir d’un modèle de stockage Workfront hérité.

Les documents et les dossiers de documents ne passent pas de l’ancien stockage Workfront à l’espace de stockage Adobe dans le cloud pendant aucune de ces conversions.

Pour plus d’informations, voir [Conversion d’objets hérités en espace de stockage dans le cloud Adobe](/help/quicksilver/review-and-approve-work/convert-objects-to-adobe-cloud-storage.md).


## Activer le stockage dans le cloud d’Adobe

Vous devez utiliser une version de Workfront prenant en charge l’espace de stockage dans le cloud Adobe. Si votre organisation ne dispose pas déjà d’une version prise en charge, contactez votre représentant de compte Adobe.

Pour plus d’informations sur l’activation du stockage dans le cloud Adobe dans votre environnement, consultez [Activer le stockage dans le cloud Adobe pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-esm.md).

>[!NOTE]
>
>Le stockage dans le cloud Adobe est activé par défaut pour les nouveaux clients qui n’ont pas la possibilité d’utiliser le stockage Workfront hérité.



## stockage dans le cloud Adobe dans les environnements sandbox

L’espace de stockage Adobe dans le cloud est disponible dans [!DNL Workfront] environnements sandbox afin que vous puissiez le tester avant de l’activer en production. Cependant, la visionneuse Frame.io n’étant pas disponible dans le sandbox, l’expérience complète de révision et d’approbation unifiée doit être validée en production.

>[!IMPORTANT]
>
>Lorsqu’un sandbox est actualisé à partir de la production, aucune donnée d’espace de stockage dans le cloud Adobe n’est copiée dans le sandbox. Les projets de stockage dans le cloud Adobe, leurs documents et les données associées ne sont pas inclus dans l’actualisation. Ce comportement est attendu, et résulte de la manière dont l’espace de stockage dans le cloud Adobe est architecturé. Les projets et documents de stockage Workfront hérités continuent à être copiés dans le sandbox comme d’habitude.
>
>Pour tester l’espace de stockage Adobe dans un sandbox, créez des projets d’espace de stockage Adobe et chargez des documents directement dans cet environnement.

Si vous disposez d’un sandbox d’actualisation personnalisé, vous devez l’actualiser après la mise à niveau vers une version de Workfront qui prend en charge l’espace de stockage dans le cloud Adobe pour accéder à la fonctionnalité d’espace de stockage dans le sandbox d’Adobe. Pour plus d&#39;informations, consultez [L&#39;environnement [!DNL Adobe Workfront] Custom Refresh Sandbox](/help/quicksilver/administration-and-setup/set-up-workfront/workfront-testing-environments/wf-custom-refresh-sandbox-environment.md).

## Considérations

* Il est possible que Workfront ne soit pas synchronisé avec Frame.io ou Creative Cloud. Par exemple, une ressource supprimée dans Workfront mais toujours affichée dans Frame.io, contactez l’assistance Workfront pour resynchroniser votre environnement.


