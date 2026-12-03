---
product-area: requests
navigation-topic: create-requests
title: Création et soumission de demandes
description: Le travail prévu est représenté dans Adobe Workfront par des projets et des tâches. Cependant, il se peut que vous travailliez dans un environnement où du travail non prévu - sous forme de demandes aléatoires - peut arriver à tout moment. Workfront fournit un workflow permettant de répondre à ce type d’environnement grâce à l’utilisation de files d’attente des demandes.
author: Alina
feature: Work Management
exl-id: 8b023a3d-326d-4d63-9e1e-8171553a9e23
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/6meiGiiAKIASHWC5a8p7WnQ9W1JY0xL71LsUqbAAukY
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '2953'
ht-degree: 68%
---
# Créer et soumettre des demandes

<!--Audited: 03/2026-->

<!--
<p>(NOTE: Linked to the UI - do not change/ remove; THIS IS NOW SPLIT IN THREE ARTICLES>> MAKE SURE THE TRANSITION TO THE OTHER TWO IS CLEAR SINCE THIS IS LINKED TO UI)</p>
<p>(NOTE: this article is linked from Submitting Workfront Requests from Salesforce) </p>
-->

<span class="preview">Les informations mises en surbrillance sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

Le travail prévu est représenté dans Adobe Workfront par des projets et des tâches. Cependant, il se peut que vous travailliez dans un environnement où du travail non prévu, sous forme de demandes, peut arriver à tout moment. Workfront fournit un workflow permettant de répondre à ce type d’environnement grâce à l’utilisation de files d’attente des demandes.

Après avoir créé une demande dans une file d’attente, vous pouvez soit l’assigner pour qu’elle soit complétée, soit la convertir en tâche ou en projet.\
Pour plus d’informations sur la conversion des problèmes en tâches ou en projets, voir l’article [Vue d’ensemble de la conversion des problèmes dans Adobe Workfront](../../../manage-work/issues/convert-issues/convert-issues.md).

Vous pouvez créer une requête Workfront des manières suivantes :

* À partir de zéro, tel que décrit dans cet article.
* À partir de brouillons. Pour plus d’informations, voir [Créer des demandes à partir de brouillons](../../../manage-work/requests/create-requests/create-requests-from-drafts.md).
* À partir d’une demande existante, en copiant et en envoyant une copie. Pour plus d’informations, voir [Copier et envoyer des demandes](../../../manage-work/requests/create-requests/copy-and-submit-requests.md).

Si votre société a acheté Adobe Workfront Planning, vous pouvez également créer une demande Workfront Planning à partir de zéro en procédant comme suit :

* À partir d’un lien vers un formulaire de demande Workfront Planning.

* À partir d’un formulaire de demande Workfront Planning dans la zone des Demandes de Workfront.

Les demandes Planning créent des enregistrements dans Workfront Planning.

Pour plus d’informations, consultez la section [Créer des demandes à l’aide d’un formulaire de demande Workfront Planning](#create-requests-using-a-workfront-planning-request-form) dans cet article.

Cet article décrit comment créer et envoyer des requêtes Workfront à l’aide des files d’attente de requêtes Workfront.

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
 <tbody> 
  <tr> 
   <td role="rowheader">Package Adobe Workfront</td> 
   <td> <p>Tout package de Workfront ou de workflow</p>
   <p>Vous devez disposer de tout package Adobe Workfront Planning pour créer des demandes Planning</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licence Adobe Workfront</td> 
   <td> <p>Contributeur Workfront ou version ultérieure</p>
   <p>Requête Workfront ou version ultérieure</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurations des niveaux d’accès</td> 
   <td> <p>Modifier l’accès aux problèmes</p>  </td> 
  </tr>  
 </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Conditions préalables à l’utilisation des files d’attente des demandes

Les informations de cette section font référence aux files d’attente des demandes Workfront. Pour plus d&#39;informations sur les formulaires de demande Planning, voir [Création et gestion d&#39;un formulaire de demande dans Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

Un administrateur ou une administratrice Workfront doit créer des files d’attente des demandes et les mettre à la disposition des utilisateurs et utilisatrices avant que ceux-ci ne puissent utiliser cette fonctionnalité. Un utilisateur ou une utilisatrice disposant d’une licence de planification et d’un accès à la modification des projets et à la gestion d’un projet spécifique peut également créer des files d’attente des demandes.

Pour plus d’informations sur la création de files d’attente des demandes, voir l’article [Créer une file d’attente des demandes](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

Un administrateur ou une administratrice Workfront doit créer les composants suivants d’une file d’attente des demandes :

* Un projet au statut actuel, publié en tant que file d’attente des demandes d’aide.
* Des rubriques de file d’attente.\
  Pour plus d’informations, voir l’article [Créer des rubriques de file d’attente](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md).

* Des règles de routage.\
  Pour plus d’informations, voir l’article [Créer des règles de routage](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md).

* (Facultatif) Des groupes de sujets.\
  Pour plus d’informations, voir l’article [Créer des groupes de sujets](../../../manage-work/requests/create-and-manage-request-queues/create-topic-groups.md).

* (Facultatif) Un formulaire personnalisé de demande.\
  Pour plus d&#39;informations, consultez l&#39;article [Créer un formulaire personnalisé](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

* (Facultatif) Un processus d’approbation des demandes.\
  Pour plus d’informations, voir l’article [Créer un processus d’approbation pour les éléments de travail](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md).

## Créer des demandes et générer des brouillons dans l’application web Workfront

Lorsque vous créez une demande dans l’application web Workfront, Workfront enregistre la demande en tant que brouillon avant que vous ne l’envoyiez. Workfront crée un brouillon dès que vous sélectionnez votre file d’attente des demandes et que vous commencez à saisir des informations.

Vous pouvez continuer à soumettre la demande ou compléter les informations dont vous disposez pour le moment puis quitter la demande pour revenir la terminer plus tard. Workfront enregistre le brouillon de demande que vous avez démarré.

Vous trouverez des brouillons de demandes dans les domaines suivants des expériences de demande suivantes :

* Nouvelle expérience de requête : la liste des requêtes. Les brouillons sont des demandes dont le statut est Brouillon.
* Expérience de requête héritée : dossier Brouillons de la liste des requêtes.

>[!IMPORTANT]
>
>Tenez compte des éléments suivants lorsque vous travaillez avec des brouillons :
>
>* Workfront ne crée pas de projets de demande lorsque vous les soumettez à partir d’une application tierce, par exemple en les envoyant par e-mail à Workfront ou en les créant à l’aide d’une autre application. Lorsque vous soumettez une demande depuis l’extérieur de l’application web Workfront, la demande est enregistrée dans la section Envoyées.
>* Si la structure d’une file d’attente des demandes est modifiée, vous ne pouvez plus accéder aux projets existants. Par exemple, si une rubrique de file d’attente est supprimée ou si un groupe de rubriques est ajouté, les brouillons sauvegardés ne sont plus accessibles.
>
>* Les brouillons ne sont jamais supprimés. Elles sont conservées dans Workfront jusqu’à ce que vous les soumettiez et qu’elles deviennent des demandes soumises ou que vous les supprimiez.

Pour plus d’informations sur la création de demandes à partir de projets existants, voir [Créer des demandes à partir de brouillons](../../../manage-work/requests/create-requests/create-requests-from-drafts.md). Pour plus d’informations sur la suppression des brouillons de demandes, voir également [Supprimer une demande envoyée ou un brouillon de demande](../../../manage-work/requests/create-requests/delete-request-draft.md).

Pour créer une demande dans l’application web Workfront :

{{step1-to-requests}}

1. (Facultatif et conditionnel) Select le paramètre **Basculer vers une nouvelle expérience** dans le coin supérieur droit de l’écran.

1. (Conditionnel) Si vous utilisez l’expérience de demande héritée, cliquez sur **Nouvelle demande** dans le coin supérieur droit de la page.

   >[!TIP]
   >
   >* Vous pouvez accéder à l’option Nouvelle demande à partir de n’importe quelle section de la zone des Demandes .
   >* L’option Nouvelle requête est grisée lorsque vous n’avez pas accès à la création de problèmes.

   La boîte **Nouvelle demande** s’ouvre.

1. (Conditionnel) Si vous passez à la nouvelle expérience , effectuez l’une des opérations suivantes :

   * Select l’un des chemins ou formulaires de file d’attente des demandes Workfront
   * Cliquez sur la boîte de dialogue conversation en haut de la page
   * <span class="preview">Dans l&#39;environnement Aperçu, cliquez sur **Requête** dans la boîte de dialogue Conversation.</span>

     Lorsque vous cliquez sur la zone de conversation, une liste déroulante s’affiche, affichant d’abord les files d’attente et les formulaires les plus récemment utilisés. Select un élément de la liste ou commencez à saisir et sélectionnez la file d’attente ou le formulaire lorsqu’il apparaît.

     >[!TIP]
     >
     >La liste comprend les files d’attente des demandes de Workfront et les formulaires de demande de Workfront Planning.

1. (Conditionnel) Si vous passez à la nouvelle expérience , sélectionnez vos groupes de rubriques et rubriques de file d’attente et continuez à mettre à jour le formulaire.

   Dans l’expérience héritée, cliquez dans le champ **Type de requête** et effectuez l’une des opérations suivantes :

   * Dans la section **Chemins d’accès récents**, sélectionnez un chemin que vous avez utilisé récemment pour ouvrir une file d’attente des demandes. Un chemin d’accès comprend la file d’attente des demandes, les groupes de rubriques et la rubrique de file d’attente à laquelle vous avez récemment envoyé une demande. Les trois derniers chemins s’affichent par défaut.

     >[!NOTE]
     >
     >Workfront n’enregistre un chemin d’accès que lorsque vous lui avez envoyé une demande. Des chemins pour les brouillons de demande ne sont pas créés.

     ![Liste des chemins d’accès récents et des files d’attente de demandes lors de la saisie d’une nouvelle demande](assets/list-of-recent-paths-and-request-queues-when-entering-new-request-nwe-350x295.png)

   * Dans la section **Files d’attente des demandes**, sélectionnez une file d’attente des demandes.
   * Saisissez un mot-clé appartenant à un chemin précédemment consulté pour rechercher une file d’attente des demandes.

     Par exemple, si vous avez une file d’attente des demandes nommée « Centre d’assistance » avec un groupe de rubriques nommé « Emplacement » et une rubrique de file d’attente nommée « Distant », vous pouvez saisir « distant » et toutes les files d’attente des demandes qui contiennent « distant » dans n’importe quel élément de leur chemin d’accès s’affichent.

     >[!TIP]
     >
     >Lorsque vous saisissez un nom contenant un caractère spécial, la file d’attente des demandes, la rubrique de file d’attente ou le groupe de rubriques s’affichent même si vous ne saisissez pas le caractère.

     ![Résultats de la recherche dans la file d’attente de demandes avec les résultats en surbrillance](assets/request-queue-search-findings-with-highlighted-results-350x210.png)

     La liste des files d’attente des demandes disponibles et des chemins d’accès récents est mise à jour dynamiquement pour inclure uniquement les chemins d’accès qui contiennent le mot-clé mis en surbrillance dans les résultats.

     Les résultats de la recherche s’affichent dans les zones suivantes :

     <table style="table-layout:auto"> 
      <col> 
      <col> 
      <tbody> 
       <tr> 
        <td role="rowheader">Files d’attente des demandes</td> 
        <td>Files d’attente des demandes dont le nom contient le mot-clé</td> 
       </tr> 
       <tr> 
        <td role="rowheader">Chemins d’accès aux demandes</td> 
        <td> <p>Chemins (qui comprennent les files d’attente des demandes, les groupes de rubriques, les rubriques de file d’attente) qui contiennent le mot-clé dans l’un des noms de leurs éléments.</p> </td> 
       </tr> 
      </tbody> 
     </table>

   >[!TIP]
   >
   >* Les 200 premières files d’attente des demandes s’affichent par défaut, par ordre alphabétique.
   >* Le nom de la file d’attente des demandes est le nom du projet qui a été publié en tant que file d’attente des demandes d’aide.
   >* La description du projet configuré comme file d’attente des demandes sélectionnée s’affiche à droite du nom de la file d’attente des demandes.
   >   
   >Pour plus d’informations sur la manière de publier un projet en tant que file d’attente des demandes d’aide, voir l’article [Créer une file d’attente des demandes](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

1. (Conditionnel) Si vous soumettez la demande à partir de la nouvelle expérience de demande et que votre organisation autorise **le remplissage de formulaire** optimisé par l’IA, vous pouvez charger des documents, des e-mails ou des liens vers d’autres objets (projet, tâches ou problèmes) sous forme d’invites. L’IA utilise ces éléments pour remplir le formulaire et vous pouvez accepter ou refuser les suggestions de l’IA avant d’envoyer la requête.


   Pour obtenir des instructions, consultez [Utiliser le remplissage de formulaire optimisé par l’IA pour remplir une demande à l’aide d’invites ou de documents](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).

1. Dans le formulaire **Nouvelle demande**, effectuez l’une des opérations suivantes :

   * (Le cas échéant) Sélectionnez un brouillon disponible dans le message de notification affiché dans le champ Type de demande.

     Cette zone ne s’affiche que si vous avez déjà enregistré des brouillons sans les envoyer.

     Les trois brouillons les plus récents de trois rubriques de file d’attente différentes s’affichent par défaut.

     ![Nouveaux brouillons après la suppression d&#39;une nouvelle zone de demande](assets/new-drafts-after-new-request-area-was-removed-350x162.png)

   * Commencez à saisir une nouvelle demande dans la file d’attente sélectionnée.

     Un nouveau brouillon est automatiquement enregistré pour vous dans la section **Brouillons** une fois que vous avez commencé à saisir des informations pour la nouvelle demande et que vous avez donné un nom à la demande dans le champ Objet.

1. (Facultatif) Si votre file d’attente des demandes comprend des groupes de rubriques, sélectionnez le nom du groupe de rubriques dans le premier champ déroulant. Sinon, sélectionnez une rubrique de file d’attente.

   >[!TIP]
   >
   >Lorsque vous pointez sur un groupe de rubriques ou une rubrique de file d’attente, le champ Description s’affiche à droite. Il contient des informations supplémentaires sur le groupe de rubriques ou la rubrique de file d’attente.
   >
   >
   >![Afficher la description sur la rubrique de file d&#39;attente lors de la soumission de la demande](assets/show-description-on-queue-topic-when-submitting-request-nwe-350x81.png)
   >

   Vous pouvez intégrer jusqu’à 10 niveaux de groupes de rubriques dans votre file d’attente des demandes.\
   Pour plus d’informations sur la création de groupes de rubriques, voir l’article [Créer des groupes de rubriques](../../../manage-work/requests/create-and-manage-request-queues/create-topic-groups.md). Pour plus d’informations sur la création de rubriques de file d’attente, voir l’article [Créer des rubriques de file d’attente de rubriques](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md).

   >[!TIP]
   >
   >Si vous avez sélectionné un brouillon ou un chemin précédent, les groupes de rubriques et les rubriques de file d’attente sont déjà sélectionnés. Vous pouvez en sélectionner un autre, si nécessaire.

1. En fonction des champs activés par l’administrateur ou l’administratrice Workfront dans la section **Nouveaux champs de problème** du sous-onglet **Détails de file d’attente** du projet, vous pouvez trouver l’un des champs suivants lorsque vous envoyez une nouvelle demande :

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"><strong>Objet</strong> </td> 
      <td>Indiquez un nom pour votre demande. Champ obligatoire.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Description</strong> </td> 
      <td>Ajoutez une description de votre demande.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>URL</strong> </td> 
      <td> <p>Indiquez une URL susceptible de correspondre à votre demande.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Priorité</strong> </td> 
      <td> <p>Indiquez une priorité pour votre demande. La priorité doit définir la vitesse à laquelle vous estimez que cette demande doit être résolue. Les options par défaut sont les suivantes : </p> 
       <ul> 
        <li>Aucun</li> 
        <li>Faible </li> 
        <li>Normal</li> 
        <li>Élevé</li> 
        <li>Urgent</li> 
       </ul> <p>Votre administrateur ou administratrice système peut modifier les noms des priorités.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Gravité</strong> </td> 
      <td> <p>Indiquez le degré de gravité de votre demande. La gravité doit définir l’impact de cette demande sur votre travail si elle n’est pas résolue à temps. Les options par défaut sont les suivantes :</p> 
       <ul> 
        <li>Décoratif</li> 
        <li>Cause de la confusion</li> 
        <li>Bogue qui a une solution</li> 
        <li>Bogue sans solution</li> 
        <li>Erreur fatale</li> 
       </ul> <p>Votre administrateur ou administratrice système peut modifier les noms des gravités.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Contact principal</strong> </td> 
      <td>Le contact principal d’une demande vous est attribué par défaut, car vous êtes la personne de référence pour répondre à toute question relative à la demande. Cependant, vous pouvez l’attribuer à tout autre utilisateur ou toute autre utilisatrice de Workfront.</td> 
     </tr> 
     <tr data-mc-conditions="QuicksilverOrClassic.Quicksilver"> 
      <td role="rowheader"><strong>Affectations</strong> </td> 
      <td> <p><span>Indiquez le nom d’une personne, d’une fonction ou d’une équipe active à laquelle la demande doit être affectée.</span> </p> <p>Vous ne pouvez spécifier qu’une seule équipe.</p>

   <p> Selon la façon dont la file d’attente des demandes a été configurée, il se peut que vous ne puissiez attribuer qu’un ou deux types de ressources à la demande, au lieu des trois (par exemple, vous ne pouvez attribuer la demande qu’à des personnes).</p>

   <p>Si une règle de transmission est également associée à la file d’attente des demandes et qu’elle achemine automatiquement la demande vers un autre type de ressource (par exemple, une équipe), votre demande est affectée à la fois à l’entité que vous avez spécifiée manuellement lors de la soumission de la demande (les personnes) et à la ressource spécifiée dans la règle de transmission (l’équipe). </p>

   <p> Pour plus d’informations, consultez les articles suivants :</p> 
      <ul> 
      <li> <p><a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">Créer une file d’attente des demandes</a> </p> </li> 
      <li> <p><a href="../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md" class="MCXref xref">Créer des règles de routage</a> <br> </p> </li> 
      </ul> </p>

   <p><span>Nous vous recommandons d’utiliser des règles de routage pour vos files d’attente des demandes afin qu’elles puissent être automatiquement acheminées vers les ressources appropriées.</span> </p> </td> 
     </tr>

   <tr> 
      <td role="rowheader"><strong>Nombre d’heures prévues</strong> </td> 
      <td> <p>Estimer le nombre d’heures nécessaires à la réalisation de cette demande.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Date de début prévue</strong> </td> 
      <td> <p>Indiquez la date à laquelle le travail sur cette demande doit commencer.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Date d’achèvement prévue</strong> </td> 
      <td>Indiquez la date à laquelle vous souhaitez que cette demande soit résolue.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Statut</strong> </td> 
      <td>Le statut par défaut d’une nouvelle demande est « Nouveau ». Votre administrateur ou administratrice système peut avoir modifié le nom de ce statut. Vous pouvez également modifier le statut à partir de ce menu déroulant.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Documents</strong> </td> 
      <td> <p>Ajoutez des documents à votre demande. </p> <p> En fonction de la configuration de la file d’attente des demandes, la section Documents peut s’afficher avant ou après les champs personnalisés. </p> <p>Les documents que vous téléchargez dans Workfront sont stockés pendant 24 heures dans une demande en préparation. Par la suite, vous devez les rattacher lorsque vous revenez pour éditer et soumettre le brouillon. Les documents liés à partir de lecteurs externes sont enregistrés définitivement dans le brouillon. </p> 
      <p>Selon le type de stockage de documents sélectionné par votre administrateur Workfront pour votre environnement, les documents joints aux demandes sont ajoutés aux éléments suivants :</p>
      <ul><li>Pour les requêtes qui utilisent le stockage Workfront, les documents sont ajoutés à la section Documents de la requête nouvellement créée.</li>
      <li>Pour les demandes utilisant l’espace de stockage dans le cloud d’Adobe, les documents sont ajoutés à un dossier nouvellement créé portant le même nom que la demande, automatiquement ajoutés à la demande pendant le processus d’envoi. </li></ul>
      <p>Votre instance Workfront peut ne pas avoir les deux types de stockage de documents.</p>
      <p>Le type de stockage des événements et des demandes est hérité du projet. </p>
      <p>Pour plus d'informations, consultez <a href="/help/quicksilver/manage-work/projects/manage-projects/manage-documents-on-projects.md">Présentation de la gestion des documents pour les projets et les objets associés</a>.</p> 
      </td> 
     </tr> 
    </tbody> 
   </table>

1. (Facultatif) Si votre administrateur ou administratrice Workfront a associé un formulaire personnalisé à la file d’attente des demandes ou à la rubrique de file d’attente, spécifiez les champs du formulaire personnalisé.

   Les formulaires personnalisés sont différents pour chaque instance Workfront.

1. (Facultatif et le cas échéant) À tout moment de la saisie de la demande, cliquez sur [!UICONTROL **Ignorer le brouillon**] si vous souhaitez supprimer le brouillon créé automatiquement. Cette opération supprime le brouillon, qui ne pourra plus être récupéré. Un message de confirmation s’affiche pour confirmer la suppression du brouillon.

1. (Facultatif) Cliquez sur [!UICONTROL **Annuler**] dans le message de confirmation si vous souhaitez annuler votre action et conserver le brouillon.

1. Utilisez l’une des méthodes suivantes :

   * Cliquez sur **Soumettre** si vous voulez soumettre la demande. La demande est enregistrée dans la section Envoyé . En fonction de la règle de transmission de la file d’attente des demandes, cette demande peut être transmise vers un projet différent de celui désigné comme file d’attente des demandes. Pour plus d’informations sur les règles de transmission, voir la section [Créer des règles de transmission](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md).

     Ou

     Cliquez sur **Fermer** si vous ne souhaitez pas soumettre immédiatement la demande et que vous pouvez revenir la terminer plus tard. Votre demande est enregistrée dans la section Brouillons et sera disponible la prochaine fois que vous soumettrez une demande pour cette file d’attente des demandes.

     ![Bouton Envoyer, fermer, ignorer le brouillon sur la nouvelle demande](assets/nwe-submit-close-discard-draft-buttons-on-new-request-350x340.png)

   Lorsque vous soumettez la demande, le brouillon est automatiquement supprimé et ne peut pas être restauré.

   Les requêtes envoyées sont répertoriées dans la section **Soumises** de la zone des Requêtes, lors de l’utilisation de l’expérience héritée. Si vous utilisez la nouvelle expérience , les demandes envoyées par Workfront s’affichent dans la liste des demandes.

   >[!NOTE]
   >
   >Tenez compte des points suivants concernant la liste des requêtes dans la nouvelle expérience de requête :
   >
   >* Vous pouvez filtrer la liste par type d’objet.
   >
   >* Les brouillons se trouvent dans la même liste que les requêtes envoyées.

   Pour plus d’informations sur le traitement des demandes entrantes, consultez l’article [Gérer les demandes de travail et d’équipe](../../../people-teams-and-groups/work-with-team-requests/manage-work-and-team-requests.md).

   Pour plus d’informations sur la localisation des demandes envoyées ou des brouillons de demandes, voir également [Afficher les demandes envoyées](../../../manage-work/requests/create-requests/locate-submitted-requests.md).

## Créer des demandes en dehors de Workfront

Vous pouvez partager un lien direct vers une file d’attente des demandes lorsque vous soumettez une nouvelle demande, et l’incorporer dans d’autres applications. Les utilisateurs et utilisatrices qui accèdent à ce lien à partir du web ou d’autres applications doivent également être connectés avec un compte Workfront actif pour pouvoir accéder à cette file d’attente et y soumettre des demandes.

Pour plus d’informations, consultez [Partager un lien vers une file d’attente des demandes](../../../manage-work/requests/create-requests/share-link-to-request-queue.md).

## Créer des demandes en envoyant un e-mail à Workfront

Si votre file d’attente des demandes est activée pour recevoir des demandes par e-mail, vous pouvez envoyer vos demandes directement à l’adresse e-mail associée à la file d’attente.

Le corps de texte de l’e-mail est ajouté à la description de la demande.

>[!NOTE]
>
>Le formatage HTML est supprimé lorsque la demande entre dans Workfront, mais les signatures et le contenu du fil de réponse existant ne sont pas supprimés et apparaissent dans la description de la demande.

Pour plus d’informations sur la manière d’activer une file d’attente des demandes pour recevoir des demandes par e-mail, consultez [Permettre aux utilisateurs et utilisatrices d’envoyer par e-mail un problème dans un projet de la file d’attente des demandes](../../../manage-work/requests/create-requests/enable-email-issues-into-projects.md).

## Création de requêtes à l’aide de l’application mobile Workfront

Vous pouvez soumettre des demandes en utilisant l’application mobile sur votre smartphone. Vous pouvez créer une demande et la soumettre aux files d’attente des demandes auxquelles vous avez accès dans l’application web.

Pour plus d’informations sur l’envoi de demandes via l’application mobile, consultez la section Demandes dans les articles :

* [Adobe Workfront pour Android](../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/workfront-for-android.md#requests)
* [Adobe Workfront pour iOS](../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/workfront-for-ios.md#requests)

## Créer des demandes à partir d’autres applications

Vous pouvez soumettre des demandes à l’aide de n’importe quelle application intégrée à Workfront :

* Vous pouvez créer une intégration personnalisée entre Workfront et une autre application qui vous permet de soumettre des demandes à Workfront à partir de l’autre application.\
  Pour plus d’informations sur les intégrations Workfront personnalisées, consultez l’article [Intégrations Adobe Workfront](../../../administration-and-setup/configure-integrations/workfront-integrations-1.md).

## Création de requêtes à l’aide d’un formulaire de requête Workfront Planning

Vous pouvez ajouter une demande Planning Workfront à l’aide d’un formulaire de demande Planning. L&#39;ajout de demandes Workfront Planning peut créer des enregistrements Planning, si le formulaire de demande est approuvé ou s&#39;il ne nécessite pas d&#39;approbation.

Votre entreprise doit acheter un package Workfront Planning pour pouvoir soumettre des demandes Planning.

Pour plus d’informations, voir les articles suivants :

* [Créer et gérer un formulaire de demande dans Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).
* [Envoyez des demandes Adobe Workfront Planning pour créer des enregistrements](/help/quicksilver/planning/requests/submit-requests.md).

## Localiser les demandes envoyées

Pour plus d’informations sur la localisation des demandes envoyées ou des brouillons de demandes, voir [Afficher les demandes envoyées](../../../manage-work/requests/create-requests/locate-submitted-requests.md).
