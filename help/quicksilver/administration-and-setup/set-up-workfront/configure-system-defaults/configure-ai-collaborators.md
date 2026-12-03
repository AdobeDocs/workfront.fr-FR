---
user-type: administrator
product-area: system-administration;setup
navigation-upperic: configure-locations
title: Configuration des collaborateurs d’IA
description: En tant qu’administrateur Adobe Workfront, vous pouvez configurer des collaborateurs IA et les affecter à des projets et à des tâches.
author: Becky
feature: System Setup and Administration
role: Admin
exl-id: c38801ee-9750-4ffb-a912-cdcccfc7c60a
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 36439072c82a799e02dc30103292c16a65a52a46
workflow-type: tm+mt
source-wordcount: '2681'
ht-degree: 2%
---
# Configuration des collaborateurs d’IA

<!--
becky check me: Added the Preview notice below because this article now has highlighted content for the new Add Collaborator page. Confirm the Preview and release dates and remove the notice and the preview highlighting when the feature is GA.
-->

<div class="preview">Les informations surlignées sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients.</div>

Les collaborateurs en IA permettent d’intégrer des agents en IA à vos projets, tâches et problèmes. Vous pouvez configurer un collaborateur d’IA, puis l’affecter comme vous le feriez à un utilisateur.

Par exemple, vous pouvez configurer un collaborateur en IA de type réviseur avec des directives de marque, puis affecter ce collaborateur à la révision d’un document.

Les types de collaborateurs IA disponibles sont les suivants :

* Réviseur AI : créez un collaborateur à l’aide de marques ou de Adobe Brand Intelligence, puis affectez-le en tant que réviseur de ressources.

  Pour plus d’informations, consultez [Prise en main du réviseur de l’IA dédiée à Workfront](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/wf-ai-reviewer.md).

* Agent de travail : créez un collaborateur optimisé par Adobe CX Coworker, utilisez un collaborateur préconfiguré ou connectez un agent à partir d’une plateforme externe prise en charge, puis affectez le collaborateur à une tâche ou à un événement pour réaliser des tâches.

  Pour plus d&#39;informations, voir [Utiliser des agents de travail](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

  Pour plus d’informations sur Adobe CX Enterprise Coworker, consultez [Présentation de CX Enterprise Coworker dans Workfront](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md).

Les licences utilisées par les collaborateurs d’IA ne sont pas facturées. Si votre entreprise dispose de 200 licences Workfront et crée un collaborateur IA, 201 licences sont alors utilisées, mais seules 200 sont facturées.

* Coordinateur de projet : collaborateur prêt à l’emploi qui surveille le statut du projet et envoie des mises à jour du projet, sans avoir à configurer d’agent externe.

  Pour plus d&#39;informations, voir [Utiliser le coordinateur de projet](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md).

<!--
becky check me: Added the next section to describe the new Add Collaborator page, based on screenshots. Please check:
1. The page title (Add Collaborator) and the three group names: Custom Collaborators, Adobe Native Collaborators, Ready to use.
2. The card names: Review agent, Project coordinator, Intake coordinator, CX Coworker. The Production environment sections still use the names AI Reviewer, Work Agent, and Project Coordinator. Confirm the terms to use for each environment. Work Agent is not a term in Preview, so the Preview sections do not use it.
5. Added Production environment and Preview environment sections to each procedure, because the new UI is in Preview only. Confirm the heading names and that the Production steps still match the product.
3. The Ready to use collaborators: Metadata Manager, Production Specialist, Version Comparer, Context Summarizer. Confirm whether these are live and whether more display below the screenshot (for example, Resource PTO Detector).
4. What the Ready to use toggle does (creates the collaborator? requires a name, access level, and groups?). The screenshot shows only On/Off toggles.
-->

<div class="preview">

Dans l’environnement de Prévisualisation, la page **Ajouter un collaborateur** remplace la sélection d’un type de collaborateur (réviseur, agents de travail ou coordinateur de projet) suivi de **Continuer** utilisé dans l’environnement de production. La page organise les options dans les zones suivantes :

* **Collaborateurs personnalisés** : connectez un agent à partir d’une autre plateforme (**connectez un agent tiers**) ou connectez un agent que vous avez créé dans le créateur d’agents Adobe (**connectez un agent personnalisé**).
* **Collaborateurs natifs Adobe** : Select l’un des collaborateurs fournis par Adobe : **Agent de révision**, **coordinateur de projet**, **coordinateur d’admission** ou **CX Coworker**. Chaque carte montre le type de travail effectué par le collaborateur, tel que des révisions, des projets ou des tâches/événements.
* **Prêt à l&#39;emploi** : activez un collaborateur préconfiguré, tel que le gestionnaire de métadonnées, le spécialiste de la production, le comparateur de versions ou le récapitulateur de contexte, à l&#39;aide d&#39;un bouton bascule.

Pour obtenir une description des collaborateurs préconfigurés, voir [Configurer des collaborateurs AI préconfigurés](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

</div>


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
   <td><p>[!UICONTROL Standard]</p>
  </tr> 
  <tr> 
   <td>Configurations des niveaux d’accès</td> 
   <td>[!UICONTROL System Administrator] ou Administrateur de groupe</span></td> 
  </tr> 
  </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Conditions préalables

* [Pour les réviseurs d’IA](#for-ai-reviewers)
* [Pour les agents de travail](#for-work-agents)

### Pour les réviseurs d’IA :

* Votre entreprise doit avoir un contrat Adobe Gen AI signé dans son dossier.

  Pour plus d’informations, consultez [Signature du contrat Adobe Gen AI](/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md#sign-the-adobe-gen-ai-agreement) dans l’article Assistant AI dans Workfront.
* Vous devez avoir configuré une marque dans Workfront avant de pouvoir l’utiliser pour un réviseur de l’IA.

  Pour obtenir des instructions, consultez [Créer et gérer des marques pour le réviseur de l’IA](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-a-brand.md).
* Pour utiliser Adobe Brand Intelligence pour un réviseur d’IA, votre entreprise doit utiliser l’expérience de révision et d’approbation unifiée dans Workfront.

  Pour plus d&#39;informations, consultez [Prise en main de la révision et de l&#39;approbation unifiées](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md).

### Pour les agents de travail

Les conditions préalables dépendent de l’origine de l’agent :

* Native d’Adobe : pour utiliser le collaborateur CX Enterprise Coworker, Adobe CX Enterprise Coworker doit être activé pour votre organisation. Vous n’avez pas besoin de configurer un agent dans une plateforme externe ou de fournir les informations d’identification de plateforme externe.
* Plateforme externe ou agent personnalisé : configurez l’agent dans la plateforme à laquelle vous prévoyez de vous connecter avant de créer l’agent de travail dans Workfront.

>[!NOTE]
>
>Notre objectif est de nous connecter à n&#39;importe quel fournisseur d&#39;agents. Si le fournisseur que vous utilisez n&#39;est pas actuellement compatible avec les agents de travail, veuillez contacter votre équipe de compte pour obtenir de l&#39;aide.

## Créer un réviseur d’IA

Les réviseurs d’IA peuvent être configurés pour utiliser les marques Workfront ou Adobe Brand Intelligence.

* **Marques** : les marques sont créées dans Workfront. Vous pouvez créer des marques dans Workfront en chargeant des fichiers PDF qui contiennent vos directives de marque ou en saisissant manuellement des éléments de marque.
* **Adobe Brand Intelligence** : lorsqu’un collaborateur d’IA examine une ressource à l’aide de Adobe Brand Intelligence, vous pouvez afficher les commentaires du réviseur d’IA dans Frame.io.


{{step-1-to-setup}}

1. Dans le volet de navigation de gauche, cliquez sur **Collaborateurs AI**.
1. Cliquez sur **Nouveau collaborateur** dans le coin supérieur droit de l&#39;écran.
1. Dans l’environnement de production, cliquez sur **Réviseur**, puis sur **Continuer**.

   Ou

   <span class="preview">Dans l’environnement de prévisualisation, sur la page **Ajouter un collaborateur**, sous **Collaborateurs natifs Adobe**, cliquez sur **Vérifier l’agent**.</span>

1. Dans le champ Nom du collaborateur, entrez le nom du collaborateur. Il s’agit du nom qui apparaît dans la liste des délégataires disponibles pour une tâche.
1. Select si le collaborateur utilisera une marque ou un Adobe Brand Intelligence pour ses révisions.
1. (Conditionnel) Si le collaborateur de l’IA va utiliser une marque, sélectionnez la marque et les instructions qu’il suivra.
1. Cliquer sur **Enregistrer**.

## Configuration d’un agent de travail

Les agents de travail sont des agents que vous pouvez affecter à des tâches ou à des événements dans Workfront. Vous configurez l’agent de travail avec un nom, un niveau d’accès et d’autres détails, puis vous l’affectez à une tâche comme vous le feriez pour un utilisateur.

Les agents de travail étant des agents, leurs actions et capacités sont configurées à l’emplacement où vous configurez vos agents. Les agents de travail peuvent être des agents de travail préconfigurés, des agents qui utilisent Coworker, ou peuvent provenir d’une plateforme externe prise en charge telle que Copilot Studio, Claude, OpenAI et IBM.

>Les agents de travail peuvent être affectés à des tâches ou à des événements.

Les licences utilisées par les agents de travail ne sont pas facturées. Si votre entreprise dispose de 200 licences Workfront et crée un agent de travail, 201 licences sont alors utilisées, mais seules 200 sont facturées.

Pour obtenir une liste des bonnes pratiques à suivre lors de la création d&#39;un agent pour travailler en tant qu&#39;agent de travail, consultez [Bonnes pratiques pour créer un agent pour un agent de travail](#best-practices-for-creating-an-agent-for-a-work-agent).

* [Configuration d’un agent de travail dans l’environnement de production](#configure-a-work-agent-in-workfront)
* [Configuration d’un collaborateur ou d’une collaboratrice dans l’environnement de prévisualisation](#configure-a-collaborator-in-the-preview-environment)
* [Bonnes pratiques relatives à la création d’un agent pour un agent de travail](#best-practices-for-creating-an-agent-for-a-work-agent)

### Configuration d’un agent de travail dans l’environnement de production {#configure-a-work-agent-in-workfront}

{{step-1-to-setup}}

1. Dans le volet de navigation de gauche, cliquez sur **Collaborateurs AI**.
1. Cliquez sur **Nouveau collaborateur** dans le coin supérieur droit de l&#39;écran.
1. Select **Agents de travail**, puis cliquez sur **Continuer**.
1. Dans le champ Nom du collaborateur de l’IA, saisissez un nom pour le collaborateur. Il s’agit du nom qui apparaît dans la liste des délégataires disponibles pour une tâche.
1. Dans le champ Description du collaborateur de l’IA, saisissez une description de l’objectif du collaborateur ou des actions qu’il effectue.
1. Dans le champ Niveau d&#39;accès , sélectionnez un niveau d&#39;accès pour ce collaborateur. Ce niveau d’accès contrôle ce que le collaborateur peut faire, de la même manière qu’un niveau d’accès contrôle ce qu’un utilisateur peut faire.
1. (Facultatif) Dans le champ Groupes , sélectionnez les groupes auxquels l’agent de travail sera associé.

   >[!NOTE]
   >
   >Si vous êtes un administrateur de groupes, ce champ affiche uniquement les groupes pour lesquels vous êtes un administrateur. Les administrateurs et administratrices de groupe doivent sélectionner au moins un groupe.

1. Dans la zone **Choisir l&#39;origine de l&#39;agent**, choisissez si vous souhaitez utiliser Adobe Native, connecter un agent créé sur une plateforme commune telle que Copilot ou utiliser un agent personnalisé.
1. (Conditionnel) Si vous sélectionnez Adobe Native, sélectionnez le collaborateur que vous souhaitez utiliser : le collaborateur CX Enterprise Coworker ou un collaborateur IA préconfiguré, tel que le coordinateur d’entrée. Pour plus d’informations sur les collaborateurs préconfigurés, y compris des descriptions, consultez [Configurer des collaborateurs d’IA préconfigurés](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

   >[!NOTE]
   >
   >Après l’activation d’un collaborateur d’IA préconfiguré, l’approvisionnement prend environ 30 secondes. Une double flèche s&#39;affiche jusqu&#39;à ce que le collaborateur soit prêt.

1. (Conditionnel) Si vous utilisez un agent provenant d’une plateforme commune, saisissez les détails d’authentification de la plateforme de l’agent :

   | Platform | Authentification requise |
   |---|---|
   | Claude Managed Agents | Clé API anthropique<br>ID d’agent<br>ID d’environnement |
   | Copilot Studio | Secret de canal web |
   | IBM watsonx Orchestrate | URL du service<br>ID de l&#39;agent de la clé API<br> |
   | Agents OpenAI | Clé API <br>ID d&#39;agent |
   | Playbooks du rédacteur | Clé API </br> ID de playbook |

1. Cliquez sur **Tester la connexion**. Vous pouvez ainsi savoir si la connexion a été correctement configurée.
1. Dans la zone **Une fois le travail du collaborateur terminé, il peut** activer les actions que vous souhaitez que le collaborateur effectue.

   * Envoyer une notification : l’agent ajoute un commentaire dans le flux de mise à jour, en identifiant l’utilisateur qui a demandé le travail, qui a affecté l’agent ou qui détient le projet.
   * Chargement de documents texte
   * Marquer la tâche comme terminée
   * Champs de tâche d’écriture : Select les formulaires et champs sur lesquels l’agent peut écrire.
   * Écrire des champs de projet : permet de Select les formulaires et champs sur lesquels l’agent peut écrire.

1. Cliquer sur **Enregistrer**.

### Configuration d’un collaborateur ou d’une collaboratrice dans l’environnement de prévisualisation {#configure-a-collaborator-in-the-preview-environment}

<div class="preview">

{{step-1-to-setup}}

1. Dans le volet de navigation de gauche, cliquez sur **Collaborateurs AI**.
1. Cliquez sur **Nouveau collaborateur** dans le coin supérieur droit de l&#39;écran.
1. Sur la page **Ajouter un collaborateur**, cliquez sur le type de collaborateur que vous souhaitez configurer :

   * Pour connecter un agent à partir d&#39;une plateforme telle que Copilot Studio, Claude, OpenAI, IBM ou Writer, sous **Collaborateurs personnalisés**, cliquez sur **Connecter un agent tiers**.
   * Pour connecter un agent que vous avez créé dans Adobe Agent Builder, sous **Collaborateurs personnalisés**, cliquez sur **Connecter un agent personnalisé**.
   * Pour utiliser un collaborateur fourni par Adobe, sous **Collaborateurs natifs Adobe**, cliquez sur **CX Coworker** ou **Coordinateur d’admission**.

1. Dans le champ Nom du collaborateur de l’IA, saisissez un nom pour le collaborateur. Il s’agit du nom qui apparaît dans la liste des délégataires disponibles pour une tâche.
1. Dans le champ Description du collaborateur de l’IA, saisissez une description de l’objectif du collaborateur ou des actions qu’il effectue.
1. Dans le champ Niveau d&#39;accès , sélectionnez un niveau d&#39;accès pour ce collaborateur. Ce niveau d’accès contrôle ce que le collaborateur peut faire, de la même manière qu’un niveau d’accès contrôle ce qu’un utilisateur peut faire.
1. (Facultatif) Dans le champ Groupes, sélectionnez les groupes auxquels le collaborateur sera associé.

   >[!NOTE]
   >
   >Si vous êtes un administrateur de groupes, ce champ affiche uniquement les groupes pour lesquels vous êtes un administrateur. Les administrateurs et administratrices de groupe doivent sélectionner au moins un groupe.

1. (Conditionnel) Si vous avez sélectionné un collaborateur natif Adobe, vous n’avez pas besoin de fournir d’informations d’identification de plateforme externe. Pour plus d’informations sur les collaborateurs natifs d’Adobe, y compris des descriptions, consultez [Configurer des collaborateurs AI préconfigurés](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

   >[!NOTE]
   >
   >Après l’activation d’un collaborateur d’IA préconfiguré, l’approvisionnement prend environ 30 secondes. Une double flèche s&#39;affiche jusqu&#39;à ce que le collaborateur soit prêt.

1. (Sous condition) Si vous avez sélectionné **Connecter un agent tiers**, saisissez les détails d&#39;authentification pour la plateforme de l&#39;agent :

   | Platform | Authentification requise |
   |---|---|
   | Claude Managed Agents | Clé API anthropique<br>ID d’agent<br>ID d’environnement |
   | Copilot Studio | Secret de canal web |
   | IBM watsonx Orchestrate | URL du service<br>ID de l&#39;agent de la clé API<br> |
   | Agents OpenAI | Clé API <br>ID d&#39;agent |
   | Playbooks du rédacteur | Clé API </br> ID de playbook |

1. (Conditionnel) Si vous avez sélectionné **Connecter un agent tiers** ou **Connecter un agent personnalisé**, cliquez sur **Tester la connexion**. Vous pouvez ainsi savoir si la connexion a été correctement configurée.
1. Dans la zone **Triggers**, vérifiez quand le collaborateur commence les tâches ou événements qui lui sont affectés. Par défaut, le collaborateur commence lorsqu&#39;il est affecté et que le travail est prêt à commencer. Pour modifier ce paramètre, cliquez sur l’icône **Modifier** et sélectionnez un déclencheur. Pour plus d&#39;informations, cliquez sur **Fonctionnement de ces déclencheurs**.
1. (Conditionnel) Si vous avez sélectionné un agent tiers ou personnalisé, dans le **Une fois que le collaborateur a terminé son travail, il peut** activer les actions que vous souhaitez que le collaborateur entreprenne.

   * Envoyer une notification : l’agent ajoute un commentaire dans le flux de mise à jour, en identifiant l’utilisateur qui a demandé le travail, qui a affecté l’agent ou qui détient le projet.
   * Chargement de documents texte
   * Marquer la tâche comme terminée
   * Champs de tâche d’écriture : Select les formulaires et champs sur lesquels l’agent peut écrire.
   * Écrire des champs de projet : permet de Select les formulaires et champs sur lesquels l’agent peut écrire.

1. Cliquer sur **Enregistrer**.

</div>

Pour plus d&#39;informations sur les agents de travail, y compris sur la manière de les affecter à des tâches, consultez [Utiliser des agents de travail](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

### Bonnes pratiques relatives à la création d’un agent pour un agent de travail

Les bonnes pratiques suivantes peuvent s’avérer utiles lors de la création d’un agent à utiliser comme agent de travail dans Workfront. Pour afficher les bonnes pratiques, cliquez sur la section de l’application dans laquelle vous créez l’agent.

+++ Claude

1. Accédez à la console Claude sur [platform.claude.com](https://platform.claude.com/).
1. Créez une clé API.
   1. Sous Clés API, cliquez sur **Créer une clé** dans le coin supérieur droit.
   1. Indiquez un nom et une date d’expiration.
   1. Copiez la clé et enregistrez-la dans un endroit sûr et sécurisé. Vous aurez besoin de cette clé pour configurer l’agent de travail dans Workfront.

1. Créer un environnement.
   1. Sous **Agents gérés** > **Environnements**, cliquez sur **Créer un environnement** dans le coin supérieur droit.
   1. Indiquez un nom et un type d’hébergement, le cas échéant.
   1. Configurez les packages et métadonnées partagés selon les besoins. Les environnements peuvent être réutilisés sur plusieurs agents et permettent de partager des packages et des métadonnées.
      L’identifiant d’environnement s’affiche sous le nom de l’environnement dans le coin supérieur gauche.

1. Créez un agent.
   1. Sous Agents gérés > Agents, cliquez sur **Créer un agent** dans le coin supérieur droit.
   1. Attribuez un nom, un modèle, une invite système, des compétences et des outils, le cas échéant. Soyez explicite, car les agents de travail transmettent le contexte de la tâche à cet agent, qui exécute ensuite le travail.
      L’ID de l’agent s’affiche sous le nom de l’agent dans le coin supérieur gauche.

1. Configurez l’agent de travail dans Workfront.
   1. Saisissez votre clé API, votre identifiant d’environnement et votre identifiant d’agent
   1. Cliquez sur **Tester la connexion** pour vérifier.

1. Affectez l’agent de travail à une tâche Workfront.
   1. L’agent de travail se déclenche une fois toutes les tâches antérieures terminées.

+++
<!--
+++ Copilot Studio


+++
-->

## Configuration d’un coordinateur de projet

Le coordinateur de projet est un collaborateur prêt à l’emploi qui surveille le statut des projets et contribue à maintenir le travail sur la bonne voie. Contrairement aux agents de travail, le coordinateur de projet ne nécessite pas que vous configuriez un agent externe.


{{step-1-to-setup}}

1. Dans le volet de navigation de gauche, cliquez sur **Collaborateurs AI**.
1. Cliquez sur **Nouveau collaborateur** dans le coin supérieur droit de l&#39;écran.
1. Dans l’environnement de production, sélectionnez **Coordinateur de projet**, puis cliquez sur **Continuer**.

   Ou

   <span class="preview">Dans l&#39;environnement de prévisualisation, sur la page **Ajouter un collaborateur**, sous **Collaborateurs natifs Adobe**, cliquez sur **Coordinateur de projet**.</span>

1. Dans le champ **Nom du collaborateur de l&#39;IA**, saisissez un nom pour le coordinateur de projet. Il s’agit du nom qui s’affiche en tant que collaborateur dans votre projet.
1. (Facultatif) Dans le champ **Description du collaborateur de l&#39;IA**, saisissez une description de ce que fait le coordinateur de projet ou de son objectif.
1. Dans le champ **Niveau d&#39;accès**, sélectionnez un niveau d&#39;accès pour le coordinateur de projet. Ce niveau d’accès contrôle ce que le collaborateur peut faire dans les projets, de la même manière qu’un niveau d’accès contrôle ce qu’un utilisateur peut faire.
1. (Facultatif) Dans le champ **Groupes**, sélectionnez les groupes auxquels le coordinateur de projet sera associé.

   >[!NOTE]
   >
   >Si vous êtes un administrateur de groupes, ce champ affiche uniquement les groupes pour lesquels vous êtes un administrateur. Les administrateurs et administratrices de groupe doivent sélectionner au moins un groupe.

1. Dans la zone **Actions du coordinateur**, indiquez comment le coordinateur de projet envoie les mises à jour des projets. Le coordinateur de projet doit être autorisé à effectuer ces actions. Un coordinateur de projet peut également commenter le projet et ses tâches.

   Les mises à jour de projet peuvent inclure un résumé de l&#39;avancement, de l&#39;intégrité du projet, des tâches ou approbations en retard ou à risque, ainsi que des champs ou affectations manquants.

   * Dans le champ **Cadence**, indiquez si le coordinateur de projet envoie des mises à jour tous les jours ou toutes les semaines.
   * (Conditionnel) Si vous avez sélectionné Hebdomadaire, dans le champ **Jour**, sélectionnez le jour de la semaine où les mises à jour sont envoyées.
   * Dans le champ **Heure**, sélectionnez l’heure d’envoi des mises à jour.
   * Dans le champ **Fuseau horaire**, sélectionnez le fuseau horaire de l&#39;heure de mise à jour.
   * Dans le champ **Qui obtient la mise à jour**, indiquez si la mise à jour est envoyée au propriétaire du projet ou aux parties prenantes du projet. La valeur par défaut est le propriétaire du projet.

1. Cliquer sur **Enregistrer**.

Après avoir enregistré le coordinateur de projets, ajoutez le champ **Coordonnateur de projets** à l’en-tête du projet dans les modèles de mise en page que vos utilisateurs utilisent. Les utilisateurs ne peuvent pas affecter un coordinateur de projet à un projet tant que le champ n&#39;est pas disponible dans l&#39;en-tête.

Pour obtenir des instructions, voir [Personnaliser des en-têtes d&#39;objet à l&#39;aide d&#39;un modèle de disposition](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-object-headers.md).

Pour plus d&#39;informations sur le coordinateur de projets, y compris sur la manière de l&#39;affecter à des projets, consultez [Utiliser le collaborateur du coordinateur de projets](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md).

## Gérer les collaborateurs d’IA

Vous pouvez modifier, copier et supprimer des collaborateurs IA existants.

>[!NOTE]
>
>Les administrateurs de groupe ne peuvent afficher et interagir qu’avec les collaborateurs de l’IA associés aux groupes pour lesquels ils sont administrateurs. Si d’autres groupes sont également associés à un collaborateur ou une collaboratrice de l’IA donné(e), un administrateur ou une administratrice de groupe peut les afficher, mais pas les modifier.

{{step-1-to-setup}}

1. Dans le volet de navigation de gauche, cliquez sur **Collaborateurs AI**.
1. (Conditionnel) Pour modifier un espace de collaboration, cliquez sur le nom de l&#39;espace de collaboration que vous souhaitez modifier, apportez des modifications dans la fenêtre Modifier l&#39;espace de collaboration, puis cliquez sur **Enregistrer**.
1. (Conditionnel) Pour supprimer un collaborateur, cliquez sur l’icône Supprimer ![icône Supprimer](assets/delete-collaborator-icon.png) dans la ligne du collaborateur d’IA que vous souhaitez supprimer, puis cliquez sur **Supprimer**.
