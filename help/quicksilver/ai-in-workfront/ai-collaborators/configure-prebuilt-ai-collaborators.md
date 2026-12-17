---
user-type: administrator
product-area: system-administration;setup
title: Configuration des collaborateurs d’IA préconfigurés
description: En tant qu’administrateur Adobe Workfront, vous pouvez configurer des collaborateurs AI préconfigurés à partir d’Adobe, tels que le réviseur de demandes, en tant qu’agents de travail que les utilisateurs peuvent affecter à des tâches et à des événements.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '756'
ht-degree: 5%
---
# Configuration des collaborateurs d’IA préconfigurés

<div class="preview">Les informations surlignées sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients.</div>

## Vue d’ensemble

Les collaborateurs IA préconfigurés sont des agents de travail prêts à l’emploi Adobe configurés pour effectuer une tâche spécifique, comme vérifier les demandes d’informations manquantes. Ils sont disponibles en tant qu’agents de travail natifs Adobe. Vous n’avez donc pas besoin de configurer un agent dans une plateforme externe ni de fournir les informations d’identification de plateforme externe.

Lorsque vous configurez un agent de travail, vous sélectionnez un collaborateur prédéfini comme source de l&#39;agent. Vous pouvez ensuite nommer l’agent de travail, définir son niveau d’accès et choisir les actions qu’il peut entreprendre. Les utilisateurs affectent l’agent de travail configuré aux tâches ou aux événements de la même manière qu’ils affectent tout autre agent de travail. Les utilisateurs n&#39;ont pas besoin de savoir que l&#39;agent est un collaborateur préconfiguré.

Pour plus d’informations sur les agents de travail et les autres types de collaborateurs AI, consultez [Configurer des collaborateurs AI](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md).

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] paquet</td> 
   <td><p>Select, Prime ou Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licence</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Configurations des niveaux d’accès</td> 
   <td>[!UICONTROL System Administrator] ou Administrateur de groupe</td> 
  </tr> 
  </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
becky check me: Updated the steps below for the new Add Collaborator page. Confirm that the Adobe Native cards and the Ready to use toggles are how an administrator turns on a prebuilt collaborator, and confirm the Ready to use list.
-->

## Conditions préalables

Adobe CX Coworker doit être activé pour votre organisation. Pour plus d’informations, consultez [Présentation de CX Enterprise Coworker dans Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

## Configuration d’un collaborateur d’IA préconfiguré

### Dans l’environnement de production

Vous configurez un collaborateur IA préconfiguré lorsque vous configurez un agent de travail. Dans la zone **Choisir l&#39;origine de l&#39;agent**, sélectionnez **Adobe Native**, puis sélectionnez le collaborateur préconfiguré que vous souhaitez utiliser dans la liste ci-dessous.

Pour les étapes complètes, consultez [Configuration d’un agent de travail dans l’environnement de production](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-work-agent-in-workfront).

### Dans l’environnement de Prévisualisation

<div class="preview">

Vous activez un collaborateur IA préconfiguré à partir de la page **Ajouter un collaborateur**. Sous **Collaborateurs natifs Adobe**, cliquez sur le collaborateur que vous souhaitez configurer, par exemple **Réviseur de requête** ou **CX Enterprise Coworker**. Certains collaborateurs préconfigurés sont répertoriés sous **Prêt à l&#39;emploi**, où vous les activez avec un bouton bascule.

Pour connaître les étapes des zones Détails et Triggers, consultez [Configuration d&#39;un collaborateur dans l&#39;environnement de prévisualisation](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

</div>

Une fois le collaborateur configuré, les utilisateurs peuvent l&#39;affecter à des tâches ou à des événements. Pour plus d&#39;informations, voir [Utiliser des agents de travail](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

## Collaborateurs IA préconfigurés disponibles

### CX Enterprise Coworker {#cx-enterprise-coworker}

Utilise Adobe CX Enterprise Coworker pour répondre aux demandes de travail.

Pour plus d’informations, consultez [Présentation de CX Enterprise Coworker dans Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

### Réviseur de demande {#request-reviewer}

Le réviseur de requêtes recherche les informations manquantes ou incohérentes dans les détails, les formulaires personnalisés et les pièces jointes des requêtes. Il publie des commentaires ou apporte des modifications avec l’approbation de l’utilisateur.

Pour plus d&#39;informations, voir [Demander un réviseur](/help/quicksilver/ai-in-workfront/ai-collaborators/request-reviewer.md).

>[!NOTE]
>
>Vous pouvez affecter le réviseur de demande à une règle de transmission lors de la création de la règle, mais vous ne pouvez pas l&#39;affecter ultérieurement.

<!--
becky check me: Added the next section for the Ready to use collaborators, which are in Preview. Please check:
1. The four collaborators and their descriptions. The descriptions come from the Add Collaborator page cards, combined with earlier source descriptions.
2. The Requirement lines. They came from earlier sources (Context Carrier, Production Specialist, Version Comparer, Metadata Manager). Confirm they are still accurate.
3. The Context Summarizer was called Context Carrier and Campaign Summarizer in earlier sources. Confirm that they are the same collaborator.
4. The steps for turning on and using each collaborator are not documented yet (the previous "Steps to be added" placeholders were removed from the visible text). The only information is that you turn each one on with a toggle on the Add Collaborator page.
5. Whether more Ready to use collaborators display below the screenshot, such as the Resource PTO Detector (still commented out below).
-->

## Collaborateurs IA prêts à l’emploi

<div class="preview">

Les collaborateurs d’IA suivants sont prêts à l’emploi. Sur la page **Ajouter un collaborateur**, dans la zone **Prêt à l&#39;emploi**, activez la bascule pour le collaborateur que vous souhaitez utiliser.

### Outil de résumé de contexte {#context-summarizer}

L&#39;outil de synthèse de contexte récapitule les modifications apportées à un enregistrement Workfront Planning et publie la synthèse dans les projets connectés à cet enregistrement. Il permet à de brèves informations de circuler en aval afin que le contexte ne soit pas éparpillé. Il permet aux responsables d’enregistrements et aux responsables de projets de tenir l’équipe du projet à jour sans écrire de rapports.

Exigences : un projet Workfront et un projet Workfront Planning doivent être connectés à un enregistrement Planning. L’outil de synthèse contextuelle doit être déclenché pour fonctionner.

Pour plus d&#39;informations, voir [Résumé contextuel](/help/quicksilver/ai-in-workfront/ai-collaborators/context-summarizer.md).

### Spécialiste de production {#production-specialist}

Le spécialiste de la production produit des images de toutes les tailles dont vous avez besoin, afin que les concepteurs n’aient pas à les redimensionner manuellement. Il redimensionne les images chargées aux spécifications de la description de la tâche.

Exigence : les utilisateurs doivent affecter le spécialiste de la production à une tâche ou à un événement.

Pour plus d&#39;informations, voir [Spécialiste de la production](/help/quicksilver/ai-in-workfront/ai-collaborators/production-specialist.md).

### Comparateur de versions {#version-comparer}

Le comparateur de versions compare deux versions d’un document afin que les équipes de projet puissent déplacer le contenu plus rapidement au lieu de repérer les différences manuellement. Il compare la dernière version du document à la version précédente et ajoute un résumé des modifications.

Exigence : le document doit avoir plusieurs versions.

Pour plus d&#39;informations, voir [Comparateur de versions](/help/quicksilver/ai-in-workfront/ai-collaborators/version-comparer.md).

### Responsable des métadonnées {#metadata-manager}

Le gestionnaire de métadonnées aide les équipes marketing à rechercher, baliser et étiqueter des documents pendant que le travail est en cours, plutôt que plus tard dans le processus. Il suggère des métadonnées d’image pouvant faire l’objet de recherches, puis les applique après approbation de l’utilisateur.

Exigence : le gestionnaire de métadonnées est disponible lorsque vous téléchargez un document. Les utilisateurs doivent le déclencher à partir de la barre d’outils.

Pour plus d&#39;informations, voir [Gestionnaire de métadonnées](/help/quicksilver/ai-in-workfront/ai-collaborators/metadata-manager.md).

</div>

<!--
### Resource PTO Detector {#resource-pto-detector}

The Resource PTO Detector helps project teams make sure delivery isn't affected by time off, by identifying tasks assigned to people who are out of office.

Requirements: Tasks must be assigned, and PTO must be logged in Workfront.

Steps to be added.
-->
