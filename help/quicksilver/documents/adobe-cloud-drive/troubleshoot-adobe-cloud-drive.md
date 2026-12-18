---
content-type: reference
product-area: documents;workfront-integrations
navigation-topic: adobe-cloud-drive
title: Résolution des problèmes liés à Adobe Cloud Drive
description: Passez en revue les limites, les considérations de performance et les solutions aux problèmes courants d’Adobe Cloud Drive sous Mac et Windows.
author: Courtney
feature: Digital Content and Documents, Workfront Integrations and Apps
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: a1f87682-0525-5459-aa06-3560bb4c3b2a
    internal-label: Workfront Integrations and Apps
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 96f041052606397bfb36b715ee358a66671d74b8
workflow-type: tm+mt
source-wordcount: '1169'
ht-degree: 0%
---
# Résolution des problèmes liés à Adobe Cloud Drive

Cet article décrit les limites d’Adobe Cloud Drive, les considérations de performances à garder à l’esprit et les solutions aux problèmes courants que vous pouvez rencontrer.

Pour plus d&#39;informations sur l&#39;utilisation d&#39;Adobe Cloud Drive, voir [Utiliser Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md).

## Limites

### Opérations sur les fichiers et les dossiers

* Les dossiers de projet sont en lecture seule au niveau supérieur. Vous ne pouvez pas les renommer, les supprimer ou les déplacer depuis Adobe Cloud Drive. Pour créer, renommer ou supprimer un projet, utilisez l’interface web de Workfront.
* Les opérations de fichiers et de dossiers dans un dossier de projet sont entièrement prises en charge.

### Limites de fichier et de chemin d’accès

* Les noms de fichiers ne peuvent pas dépasser 255 caractères sur une plateforme.
* Le chemin d’accès complet au fichier (tous les noms de dossier plus le nom de fichier) ne peut pas dépasser 1 024 caractères. Les fichiers dont le chemin d’accès dépasse cette limite n’apparaissent pas dans Adobe Cloud Drive, même s’ils sont visibles dans l’interface web de Workfront.
* Si vous constatez une erreur **Chemin d’accès complet trop long** sur un fichier, raccourcissez les noms de dossier ou réduisez la profondeur d’imbrication des dossiers pour que le chemin d’accès respecte la limite.

### Stockage

* Les fichiers enregistrés dans Adobe Cloud Drive localement utilisent l’espace disque sur votre appareil.
* Les fichiers cloud uniquement n’utilisent pas le stockage local.
* Supprimez l’accès hors connexion aux fichiers dont vous n’avez plus besoin. Pour plus d’informations, consultez [Supprimer l’accès hors ligne pour libérer de l’espace](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md#remove-offline-access-to-free-up-space) dans [Utiliser Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md).

## Considérations relatives aux performances

* **Taille du fichier :** Le temps de synchronisation dépend de la taille du fichier. Les fichiers volumineux prennent généralement plus de temps.
* **Vitesse du réseau :** Des connexions plus rapides offrent de meilleures performances de synchronisation. La synchronisation reprend automatiquement après une interruption.
* **Premier accès :** les fichiers sont téléchargés à la demande la première fois que vous y accédez. L’accès ultérieur est plus rapide car le fichier est mis en cache localement.

## Problèmes courants

### Adobe Cloud Drive n’apparaît pas

**Causes possibles :**

* Adobe Cloud Drive n’est pas installé.
* L&#39;installation ne s&#39;est pas terminée correctement.
* Votre organisation ne dispose pas d’une version de Workfront prenant en charge l’espace de stockage dans le cloud Adobe.

**Solutions :**

* Vérifiez qu’Adobe Cloud Drive est installé. Vérifiez **Applications** (Mac) ou **Programmes** (Windows).
* Lancez Adobe Cloud Drive manuellement.
* Contactez votre administrateur Workfront pour confirmer que votre organisation utilise une version de Workfront prenant en charge l’espace de stockage dans le cloud Adobe.
* Réinstallez Adobe Cloud Drive si nécessaire. Pour plus d&#39;informations, voir [Installer Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/install-adobe-cloud-drive.md).

### L’icône Adobe Cloud Drive n’est pas visible dans la barre de menus ou dans la barre des tâches

**Causes possibles :**

* La barre de menus (Mac) ou la barre d’état système (Windows) ne dispose pas de suffisamment d’espace pour afficher l’icône.

**Solutions :**

* **Mac:** Maintenez le Cmd enfoncé et faites glisser les icônes de barre de menus existantes pour les réorganiser ou les supprimer, créant ainsi de l’espace pour l’icône Adobe Cloud Drive.
* **Windows :** Cliquez sur la flèche vers le haut (**Afficher les icônes masquées**) de la barre des tâches pour rechercher l’icône Adobe Cloud Drive, puis faites-la glisser vers la zone visible.

### Adobe Cloud Drive n’est pas visible sous Emplacements dans le Finder (Mac uniquement).

**Causes possibles :**

* **Supprimer de la barre latérale** a été sélectionné pour Adobe Cloud Drive.
* **L’espace de stockage** n’est pas coché dans les paramètres de la barre latérale du Finder.

**Solutions :**

1. Ouvrez une fenêtre de **Finder**, puis sélectionnez **Finder > Paramètres...** (ou **Préférences...** sur les anciennes versions de macOS) dans la barre de menus.
1. Select de l’onglet **Barre latérale**.
1. Sous **Emplacements**, cochez la case en regard de **Espace de stockage**.
1. Si l&#39;option **Espace de stockage** est déjà cochée, décochez-la, patientez quelques secondes, puis cochez-la à nouveau pour actualiser la barre latérale.
1. Ouvrez une nouvelle fenêtre du Finder et vérifiez si **Adobe Cloud Drive** apparaît sous **Emplacements**.


### Les projets ne s’affichent pas ou certains projets sont manquants

**Causes possibles :**

* Vous n’avez accès à aucun projet.
* La synchronisation n&#39;est pas terminée.
* Vous avez un problème de connectivité réseau.

**Solutions :**

* Vérifiez l’accès à votre projet dans l’interface web de Workfront.
* Vérifiez votre connexion réseau.
* Déconnectez-vous d’Adobe Cloud Drive, puis reconnectez-vous.

### Les fichiers ne sont pas synchronisés

**Causes possibles :**

* Vous avez un problème de connectivité réseau.
* Erreur de synchronisation sur le fichier ou le dossier.
* Espace disque insuffisant.

**Solutions :**

* Vérifiez votre connexion Internet.
* Vérifiez que vous disposez de suffisamment d’espace disque.
* Vérifiez les indicateurs de statut du fichier pour détecter les erreurs de synchronisation. Pour plus d’informations, voir [Indicateurs de statut du fichier](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md#file-status-indicators) dans [Utiliser Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md).
* Redémarrez Adobe Cloud Drive.
* Vérifiez l&#39;état d&#39;Adobe Cloud Drive dans la barre d&#39;état système (Windows) ou dans la barre de menus (Mac).

### Vous ne pouvez pas ouvrir un fichier

**Causes possibles :**

* Le fichier est en mode cloud uniquement et le téléchargement a échoué.
* L&#39;application requise pour ouvrir le fichier n&#39;est pas installée.
* Le fichier est corrompu.

**Solutions :**

* Vérifiez l’indicateur de statut du fichier.
* Vérifiez que l’application requise est installée.
* Cliquez avec le bouton droit sur le fichier, sélectionnez **Toujours conserver sur cet appareil**, puis essayez de l&#39;ouvrir à nouveau.
* Vérifiez que le fichier n’est pas corrompu dans l’interface web de Workfront.

### La synchronisation est lente

**Causes possibles :**

* Le fichier est grand.
* Votre connexion réseau est lente.
* De nombreux fichiers se synchronisent en même temps.

**Solutions :**

* Soyez patient avec les fichiers volumineux. La synchronisation peut être reprise, de sorte qu’elle reprend là où elle s’était arrêtée après une interruption.
* Vérifiez la vitesse de votre réseau.
* Limitez le nombre d’opérations de fichiers simultanées.
* Conservez les fichiers volumineux uniquement dans le cloud, sauf si vous avez besoin d’un accès hors ligne.

### Les fichiers hors ligne prennent trop d’espace

**Solutions :**

* Cliquez avec le bouton droit sur les fichiers hors ligne et sélectionnez **Libérer de l&#39;espace**.
* Vérifiez régulièrement votre espace disque.
* Conservez les fichiers volumineux auxquels vous accédez rarement en mode cloud uniquement.

### Vous ne pouvez pas créer, modifier ou supprimer des fichiers ou des dossiers

**Causes possibles :**

* Vous tentez de créer, renommer ou supprimer un dossier de projet. Les dossiers de projet sont en lecture seule au niveau supérieur.
* Le projet est en lecture seule pour vous. Vous ne pouvez donc pas créer, modifier ni supprimer des fichiers ou des dossiers à l’intérieur de celui-ci.

**Solutions :**

* Pour créer, renommer ou supprimer un projet, utilisez l’interface web de Workfront.
* Demandez au propriétaire du projet de partager le projet avec vous avec un accès en modification.

<!-- Courtney check me: Three new troubleshooting entries below added for Adobe Cloud Drive v1.2.0, per helpxNewFeature.pdf. The PDF's solution wording was minimal, so verify steps and macOS menu paths. -->

### L’option Charger dans le cloud n’est pas disponible

**Causes possibles :**

* Sur Mac, l’assistant de recherche de Cloud Drive d’Adobe n’est pas activé.

**Solutions :**

* Sur Mac, accédez à **Paramètres système** > **Général** > **Éléments de connexion et extensions** et assurez-vous que l’assistant Adobe Cloud Drive Finder est activé.

### Les chargements à partir de l’appli de bureau, des documents ou des téléchargements échouent avec une erreur d’autorisation (Mac)

**Causes possibles :**

* Adobe Cloud Drive n’est pas autorisé à accéder aux dossiers Bureau, Documents ou Téléchargements.
* Les autorisations d’accès aux dossiers requises sont désactivées dans les paramètres de macOS.

**Solutions :**

1. Accédez à **Paramètres système** > **Confidentialité et sécurité** > **Fichiers et dossiers**.
1. Accordez l’accès à Adobe Cloud Drive aux dossiers pertinents.
1. Relancez le chargement.

### Plusieurs processus de synchronisation du Finder apparaissent (Mac)

**Causes possibles :**

* macOS peut afficher deux ou trois processus de synchronisation de l’outil de recherche de lecteurs cloud Adobe dans Activity Monitor dans le cadre d’un fonctionnement normal.

**Solutions :**

* Aucune action n’est requise. Le comportement attendu est de disposer de deux à trois processus de synchronisation de l’outil de recherche Adobe Cloud Drive en cours d’exécution.

## Obtenir de l’aide

Pour toute question sur les licences, les problèmes d’accès aux projets ou la configuration spécifique à une organisation, contactez votre administrateur Workfront.

Pour partager des journaux avec la prise en charge d’Adobe, suivez les étapes de la section [Exécution de l’outil de collecte de journaux d’Adobe](https://helpx.adobe.com/fr/creative-cloud/apps/troubleshoot/diagnostics-repair-tools/run-log-collector-tool.html).

## Bonnes pratiques

* **Planifier le travail hors ligne.** Téléchargez des fichiers avant de voyager ou de travailler dans des zones où la connectivité est faible.
* **État de la synchronisation du moniteur.** Vérifiez les indicateurs de fichier avant de fermer les applications.
* **Suivez la structure de dossiers du projet.** Organisez les fichiers dans des dossiers de projet comme le souhaite le propriétaire du projet.
* **Utilisez des noms de fichier descriptifs.** Aidez les membres de votre équipe à trouver ce dont ils ont besoin.
* **Évitez de créer des doublons.** Ne faites pas de copies inutiles de fichiers.

