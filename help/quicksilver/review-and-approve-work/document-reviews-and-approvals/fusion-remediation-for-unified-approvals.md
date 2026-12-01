---
product-area: documents
navigation-topic: approvals
title: Mettre à jour les scénarios Workfront Fusion pour une révision et une approbation unifiées
description: inventoriez, classez et corrigez les scénarios Workfront Fusion basés sur la relecture Workfront héritée lorsque votre entreprise adopte l’espace de stockage dans le cloud Adobe et la révision et l’approbation unifiées.
author: Courtney
feature: Work Management, Digital Content and Documents
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 090bfa3ad1685d5f760abd7ddb0763290a4e9304
workflow-type: tm+mt
source-wordcount: '855'
ht-degree: 1%
---
# Mettre à jour les scénarios Workfront Fusion pour une révision et une approbation unifiées

Lorsque votre entreprise passe à l’espace de stockage dans le cloud Adobe, certains scénarios Workfront Fusion nécessitent des mises à jour pour fonctionner avec les projets qui utilisent l’espace de stockage dans le cloud Adobe. Les scénarios qui utilisent Workfront Proof, créent des projets ou utilisent des documents sont les plus susceptibles d’être affectés. Les scénarios qui ne fonctionnent qu’avec des projets sur un stockage Workfront hérité continuent de fonctionner comme aujourd’hui.

La compétence Évaluation de la migration de Fusion lit vos scénarios via le serveur MCP Adobe Workfront Fusion et vous indique ceux qui doivent être modifiés et ce qu’il faut faire ensuite. Vous l’utilisez dans une plateforme agentique d’IA prise en charge, telle que Claude, ChatGPT ou Copilote.

Exécutez l’évaluation avant que votre administrateur Workfront n’active l’espace de stockage Adobe pour les groupes dont les projets sont utilisés par vos scénarios. Cela vous donne le temps de mettre à jour les scénarios affectés en premier.

Pour un résumé des changements qui surviennent lorsque votre organisation passe à l’espace de stockage dans le cloud Adobe, consultez [Déplacer vers Workfront sur l’espace de stockage dans le cloud Adobe](/help/quicksilver/review-and-approve-work/workfront-storage.md).

## Conditions préalables

Avant de pouvoir utiliser la compétence, vous devez :

* Connectez Fusion à votre plateforme IA agentic à l’aide du serveur MCP Adobe Workfront Fusion. Pour plus d’informations, consultez [Configuration du serveur MCP Adobe Workfront Fusion](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server) dans la documentation de Workfront Fusion.
* posséder une licence Adobe Workfront Fusion active et avoir accès à l’organisation Fusion que vous souhaitez examiner.
* disposer d’un rôle d’utilisateur Fusion et de rôles d’équipe qui accordent l’accès aux scénarios que vous souhaitez examiner ;
* Avoir accès à une plateforme d’IA agentique compatible avec MCP qui prend en charge les compétences, telles que Claude, ChatGPT ou Copilote.

>[!IMPORTANT]
>
>La compétence ne lit que vos scénarios. Il ne les crée, ni ne les exécute, ni ne les met à jour, ni ne les supprime.


## Installer la compétence

Installez la compétence une fois sur votre plateforme agentique d’IA, puis démarrez une nouvelle conversation pour l’utiliser.

* **Claude** : chargez le fichier de compétences dans Personnaliser > Compétences. Pour plus d&#39;informations, voir [Utiliser les compétences dans Claude](https://support.claude.com/en/articles/12512180-use-skills) dans la documentation Claude.
* **ChatGPT** : chargez les compétences dans Plug-ins > Compétences. Pour plus d&#39;informations, consultez [Compétences dans ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) dans la documentation ChatGPT.
* **Copilote** : ajoutez les compétences à votre agent Copilote ou espace de travail. Pour plus d’informations, consultez les articles suivants :
  * [Ajoutez des compétences existantes à votre agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing) dans la documentation de Microsoft Copilot Studio
  * [Ajout de compétences d’agent pour le copilote GitHub](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) dans la documentation du copilote GitHub

Pour confirmer que la compétence est installée, demandez à l’agent de répertorier ses compétences disponibles.

## Ce que vous pouvez faire avec la compétence

Après avoir installé la compétence, demandez à l’agent de passer en revue vos scénarios en langage naturel. Vous pouvez utiliser la compétence pour :

* **Examiner un seul scénario.** Découvrez si un scénario est affecté, pourquoi et comment le corriger. Nous vous recommandons de commencer par un scénario.
* **Examinez tous vos scénarios.** Obtenez un résumé qui regroupe vos scénarios en fonction de l’attention dont ils ont besoin, afin que vous puissiez planifier le travail.
* **Rechercher des scénarios qui utilisent Workfront Proof.** Ces scénarios sont les plus susceptibles de nécessiter une reconstruction.
* **Clarifiez les étapes suivantes.** Pour chaque scénario affecté, la compétence explique s’il faut le mettre à jour, le recréer ou le remplacer par une fonctionnalité native telle que des modèles d’approbation.
* **Vérifiez les nouveaux scénarios au fur et à mesure que vous les créez.** Examinez les scénarios que vous créez à l’avenir pour vous assurer qu’ils fonctionneront avec l’espace de stockage dans le cloud d’Adobe et qu’ils seront examinés et approuvés de manière unifiée.

### Exemples de prompts

* *Utilisez les compétences d’évaluation de la migration de Fusion pour passer en revue mes scénarios principaux et m’indiquer lesquels nécessitent des modifications avant de passer au stockage dans le cloud Adobe.*
* *Lequel de mes scénarios utilise Workfront Proof ?*
* *De quoi ce scénario a-t-il besoin avant de pouvoir fonctionner avec les projets de stockage dans le cloud Adobe ?*

Si vous avez accès à plusieurs organisations Fusion, vous pouvez changer d’organisation au cours de la conversation. Demandez à l’agent de répertorier vos organisations, puis demandez-lui de passer à celle que vous souhaitez examiner. Par exemple : _Passer à l&#39;organisation Opérations marketing_.

Lorsque vous recréez un scénario, il est recommandé d’utiliser le connecteur Adobe Workfront Unified Review and Approvals. Pour plus d’informations, voir [Modules de révision et d’approbation unifiés d’Adobe Workfront](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/references/apps-and-their-modules/adobe-connectors/workfront-review-and-approvals-modules) dans la documentation de Workfront Fusion.

>[!NOTE]
>
>Parfois, la compétence ne peut pas déterminer les étapes suivantes d’un scénario. Si cela se produit, contactez le service clientèle de Workfront. Dites-lui que vous avez utilisé la compétence Évaluation de la migration de Fusion et incluez les résultats de cette compétence pour ce scénario.

## Télécharger la compétence

[Télécharger la compétence Évaluation de la migration vers Fusion](assets/fusion-acs-ura-migration.zip)

## Articles connexes

* [Configuration du serveur MCP Adobe Workfront Fusion](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)
* [Passer à Workfront sur l’espace de stockage dans le cloud Adobe](/help/quicksilver/review-and-approve-work/workfront-storage.md)
* [Aperçu de la révision et de l’approbation unifiées](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/document-approvals-overview.md)
* [Prise en main de la révision et de l’approbation unifiées](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md)
