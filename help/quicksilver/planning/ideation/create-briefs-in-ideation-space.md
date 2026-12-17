---
title: Créer des briefs dans l’espace Idéation
description: Cet article décrit comment réfléchir et élaborer des stratégies dans l'espace Idéation pour créer des briefs. Vous pouvez exporter les résumés d'idées terminés dans un fichier ou dans Workfront Planning pour créer ou mettre à jour des enregistrements.
feature: Workfront Planning
role: User, Admin
author: Alina
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '2414'
ht-degree: 2%
---

# Créer des briefs dans l’espace Idéation

<!--add to TOC and miniTOC-->

<span class="preview">Les informations de cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de façon générale. Il est disponible uniquement dans le cadre du programme **Beta Espace d’idéation**. </span>

<span class="preview">Pour plus d&#39;informations, consultez [Prise en main de l&#39;espace d&#39;idéation pour Adobe Workfront Planning](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md).</span>


>[!IMPORTANT]
>
>Les informations de cet article se rapportent à des fonctionnalités disponibles uniquement pour les clients Workfront qui disposent également d’Adobe Workfront Planning. Votre entreprise doit acheter un package Planning supplémentaire.
>
>La fonctionnalité décrite ici n’est pas disponible si votre entreprise a acheté Workfront Planning en tant que produit autonome.
>
>Pour obtenir des informations générales sur Workfront Planning, consultez [Prise en main d’Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>

<!--
Future - when they make it available in Planning: replace the above with this OR ... insert the snippet:

>[!IMPORTANT]
>
>The information in this article refers to Adobe Workfront Planning which your organization can purchase either as an Adobe Workfront package or a standalone product. 
>
>Not all capabilities included in the Planning package are available to Workfront Planning when it is purchased as a standalone product. 
>
>For general information about Workfront Planning, see [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>For information about Workfront Planning as a standalone product, see [Get started with Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/planning-sta-overview.md). 
>
-->

Grâce à l&#39;Espace d&#39;idéation, une nouvelle fonctionnalité d&#39;Adobe Workfront Planning, vous pouvez transformer des résumés en enregistrements Planning ou les enregistrer en tant que fichier externe. Les briefs exportés créent de nouveaux enregistrements ou mettent à jour des enregistrements existants.

Cet article décrit comment réfléchir et élaborer des stratégies dans l&#39;espace Idéation pour créer des briefs.

Vous pouvez effectuer les opérations suivantes :

* Pour créer ou mettre à jour des enregistrements, exportez les résumés d&#39;idéation terminés dans Workfront Planning.

* Pour utiliser les informations d&#39;un brief dans une autre application, exportez-les vers l&#39;un des types de fichiers suivants :

  * PDF
  * Mot
  * PowerPoint
  * Modèle PowerPoint

## Conditions d’accès

+++ Développez pour afficher les conditions d’accès requises pour la fonctionnalité de cet article. 

<!--
are there additional license restrictions or packages to be purchased to have access to Ideation space?? If yes, update the table below
-->

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr> 
<tr> 
   <td role="rowheader"><p>Exigences des fournisseurs de cloud</p></td> 
   <td><p>Amazon Web Services (AWS)</p>
   <p><b>NOTE :</b></p>
   <p>Nous ne prenons en charge aucun autre fournisseur de cloud.</p>
   </td> 
  </tr>
<tr> 
   <td role="rowheader"><p>Package Adobe Workfront</p></td> 
   <td> 
<ul> 
<li><p>Tout workflow avec un package Planning</p></li>
<!--
Add this at GA - not available in beta:
Or
<li><p>Any Planning package when purchased as a standalone product</p></li>
-->
</ul>
   </td> 
<!--
<tr> 
<td role="rowheader"><p>Additional products</p></td> 
<td><ul>
<li><p>Adobe GenStudio for Performance Marketing</p></li>
<li><p>Adobe Customer Journey Analytics</p></li>
</ul>
</td> 
</tr> 
-->
<tr> 
   <td role="rowheader"><p>Configuration requise</p></td> 
   <td><p>Les paramètres Préférences de Collègue et MCP dans les Préférences système de la zone Configuration doivent être activés</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licence de workflow Adobe</p></td> 
   <td><p>Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Licence Adobe Planning</p></td> 
   <td><p>Standard</p>
   </td> 
  </tr>  
<tr> 
   <td role="rowheader"><p>Configuration du niveau d’accès</p></td> 
   <td> 
   <ul>
   <li><p>Vous devez ajouter un type de licence Workflow et Planning au niveau d'accès <!--when you have both a Workflow and a Planning package--></p>   </li>
   <li><p>Le paramètre Désactiver l’espace d’idéation de votre niveau d’accès doit être désélectionné</p></li>
   <li><p>Le paramètre Désactiver le panneau CX Coworker dans Workfront dans votre niveau d’accès doit être désélectionné</p></li></ul>
</td> 
  </tr>  
   <tr> 
   <td role="rowheader"><p>Autorisations d’objet</p></td> 
   <td> <p>Autorisations de niveau Contributeur ou supérieur à l’espace de travail et au type d’enregistrement dans lesquels vous souhaitez ajouter des enregistrements </p>
      <p>L’administration système a accès à tous les espaces de travail, y compris ceux qu’elle n’a pas créés.</p>
      <!--
      not available right now:
      <p>View permissions to Workfront objects to add them to briefs </p>
      -->
      <p>Autorisations d’éditeur dans l’espace Idéation pour créer des résumés</p>
   </td> 
  </tr>  
    <!--
    <tr> 
    <td role="rowheader"><p>Adobe GenStudio for Performance Marketing user roles</p></td> 
    <td><p><ul><li>Any GenStudio user role to access Campaigns, Products, and Personas</li>
    <li>GenStudio System Manager to access Activations and Events</li></ul>
    For information, see <a href="https://experienceleague.adobe.com/fr/docs/genstudio-for-performance-marketing/user-guide/intro/user-roles">User roles and permissions</a>. 
    </p>
    </td> 
    </tr> 
    -->
</tbody> 
</table>

Pour plus d’informations sur les exigences d’accès à Workfront, consultez [Exigences d’accès dans la documentation de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++  

## Créer des résumés d’espace d’idéation

Vous pouvez créer des résumés pour créer ou modifier des enregistrements Planning ou pour créer des fichiers que vous pouvez exporter vers d&#39;autres applications.

1. Connectez-vous à Workfront avec Planning dans lequel Coworker a été activé, puis effectuez l’une des opérations suivantes pour ouvrir l’espace Idéation pour la première fois afin de créer des notes :

   * Accédez au **Menu principal** ![Menu principal](assets/main-menu-lines.png) > cliquez sur **Espace d’idéation**

     La zone principale **Espace d’idéation** s’ouvre.

     ![Espace d&#39;idéation dans le menu principal](assets/ideation-space-area-icon-in-main-menu.png)

   * Accédez à **Menu principal** ![Menu principal](assets/main-menu-lines.png) > **Planification** > cliquez sur un espace de travail > cliquez sur un type d’enregistrement > cliquez sur **Nouvel enregistrement** > cliquez sur **Démarrer l’espace d’idéation**

     Une nouvelle zone de travail immédiatement connectée à un nouvel enregistrement s’ouvre.

     ![Espace d&#39;idéation dans le nouvel enregistrement](assets/ideation-space-in-planning-new-record.png)

   * Accédez à **Menu principal** ![Menu principal](assets/main-menu-lines.png) > **Planification** > cliquez sur un espace de travail > cliquez sur un type d’enregistrement > cliquez sur un enregistrement existant > cliquez sur **Ouvrir dans l’espace d’idéation**

     La zone de travail connectée à l’enregistrement sélectionné s’ouvre.

     ![Espace d’idéation dans les détails de l’enregistrement](assets/ideation-space-button-in-details-page.png)

     Pour plus d&#39;informations sur la création d&#39;enregistrements Planning à l&#39;aide de l&#39;espace Idéation, consultez [Créer des enregistrements Planning à partir de résumés d&#39;espace Idéation](/help/quicksilver/planning/ideation/create-records-in-ideation-space-for-planning.md).

     >[!IMPORTANT]
     >
     >Le point à partir duquel vous lancez l&#39;Espace d&#39;idéation détermine la structure brève. Les scénarios suivants sont possibles :
     >
     >* Lorsque vous le lancez à partir du bouton Nouvel enregistrement dans Planning, le brief contient les mêmes champs que le type d&#39;enregistrement de départ.
     >
     >* Lorsque vous le lancez à partir d&#39;un enregistrement Planning existant, le brief contient les mêmes champs avec les mêmes valeurs que l&#39;enregistrement.
     >
     >* Lorsque vous le lancez à partir du menu principal de Workfront, le brief contient les champs et les informations des fichiers que vous téléchargez sur la zone de travail.

1. Lisez le contrat bêta et cliquez sur **Accepter**. Vous devez signer le contrat pour utiliser l&#39;espace d&#39;idéation.
1. (Conditionnel) Si vous avez accédé à l&#39;Espace d&#39;idéation à partir du **Menu principal**, effectuez l&#39;une des opérations suivantes pour ouvrir une zone de travail d&#39;idéation :

   * Cliquez sur une zone de travail récemment ouverte.
   * Cliquez sur **Créer une zone de travail** pour ouvrir une nouvelle zone de travail et commencer à créer un brief d’idéation.

     La zone de travail Espace d’idéation s’ouvre et la nouvelle idéation porte automatiquement le titre suivant :

     `Untitled ideation - Month date, year at time`

     ![Zone de travail d&#39;idéation vide avec résumés et collègues réduits au minimum](assets/empty-ideation-space-with-brief-minimized.png)
   * Recherchez les zones de travail existantes dans le coin supérieur droit de la liste **Toutes les zones de travail**, puis cliquez dessus lorsqu&#39;elles apparaissent dans la liste

     ![Zone d&#39;accueil de l&#39;espace d&#39;idéation](assets/ideation-space-home-area.png)

     >[!TIP]
     >
     >Toutes les zones de travail de la zone d&#39;Accueil de l&#39;Espace de l&#39;idéation ne sont pas connectées aux enregistrements Planning.

1. (Facultatif) Dans la zone **Toutes les zones de travail**, effectuez l’une des opérations suivantes :

   * Cliquez sur l’icône **Filtre** ![Icône Filtre](assets/filter-icon.png) pour appliquer un filtre à la liste des zones de travail. Vous pouvez filtrer selon les critères suivants :

     * Types d’enregistrements connectés à une zone de travail d’emplacement
     * Date de dernière modification ou de création de la zone de travail.
   * Cliquez sur **Actualiser** ![Icône Actualiser](assets/refresh-icon.png) pour renouveler la liste de toutes les zones de travail disponibles.
   * Cliquez sur l’icône **carte** ![Carte](assets/card-icon.png) pour afficher les zones de travail disponibles sous forme de cartes.
   * Cliquez sur l’icône de **liste** ![icône de liste](assets/list-icon.png) pour afficher les zones de travail disponibles dans une vue de liste.
1. (Facultatif) Dans une zone de travail ouverte, cliquez sur l’icône **Accueil** ![Icône Accueil de l’espace d’idéation](assets/ideation-space-home-icon.png) dans la zone supérieure gauche de l’écran pour revenir à la zone principale **Espace d’idéation**.

   >[!TIP]
   >
   >L&#39;icône Espace d&#39;idéation icône Accueil ![Espace d&#39;idéation icône Accueil](assets/ideation-space-home-icon.png) est disponible dans n&#39;importe quelle zone de travail, même lorsque vous l&#39;avez ouverte à partir de Workfront Planning.

1. (Recommandé) Cliquez sur le nom de l’idéation pour le modifier, si vous l’avez ouverte pour la première fois.

1. (Conditionnel et facultatif) Pour ouvrir une autre zone de travail existante, cliquez sur le menu déroulant à droite du nom de l’idéation, recherchez-la par nom, puis cliquez sur l’idéation lorsqu’elle s’affiche dans la liste.

1. Utilisez l’invite du collègue pour décrire le type de brief que vous souhaitez créer.

   Par exemple, tapez « Créer une campagne de rentrée pour les élèves de la maternelle à la 12e année pour le mois d’août, pour les parents et les enseignants aux États-Unis ».  Pour que le résumé soit aussi complet que possible, indiquez autant d’informations que vous disposez sur le type de campagne, le calendrier, les parties prenantes, les points de contrôle des approbations et d’autres détails.
1. (Facultatif) Cliquez sur l’icône **+** dans la zone d’invite du collaborateur et joignez les informations comme suit :

   * **Commandes** : utilisez une commande de la liste pour demander du contenu à Coworker.
   * **Joindre le fichier** : joignez un fichier à la zone d&#39;invite pour l&#39;ajouter ou ses informations à la zone de travail d&#39;idéation. Vous devez demander à votre collègue de créer des cartes basées sur le fichier pour envoyer ultérieurement les cartes au brief.
   * **Référencer un objet** : Select un objet de la liste pour le référencer dans votre idéation. L’objet doit exister dans Workfront.

1. Appuyez sur « Entrée ».

1. Répondez aux questions de votre collègue pour poursuivre l&#39;idéation, puis cliquez sur **Soumettre**

   Ou

   Cliquez sur **Ignorer le questionnaire** pour ignorer les questions supplémentaires.

1. (Conditionnel) Lorsque Coworker propose de créer des cartes pour l&#39;idéation, répondez **Oui**.

   Des cartes sont ajoutées à la zone de travail d’idéation. Vous pouvez voir les sources de chaque carte et décider laquelle ajouter à votre brief.

   >[!TIP]
   >
   >Vous ne pouvez pas ajouter de fichiers directement au brief. Vous devez d&#39;abord transférer les informations du fichier aux cartes que vous pouvez envoyer au brief.

1. (Facultatif) Cliquez sur l’icône **Conversations** ![Icône Conversations](assets/chats-icon-coworker.png) dans le coin supérieur droit du panneau Collègue, puis cliquez sur **Nouvelle conversation** pour ouvrir une nouvelle invite ou cliquez sur l’une des conversations précédentes de la liste pour revenir à une ancienne.

   Pour plus d’informations sur les conversations, voir [Gérer vos conversations](https://experienceleague.adobe.com/fr/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/ui-guide#manage-your-chats) dans la documentation d’Adobe CX Enterprise Coworker.

1. Cliquez sur l’icône **Rechercher** ![Icône de recherche](assets/search-icon.png) pour rechercher des éléments dans la zone de travail d’idéation, puis cliquez sur lorsqu’elle s’affiche dans la liste pour y accéder.

1. (Facultatif) Cliquez sur **Sources** au bas de chaque carte pour comprendre d’où proviennent les informations.

   Les informations peuvent être importées depuis Workfront Planning ou le Web.

   Vous pouvez également cliquer sur l’icône **Sources** ![Icône Sources](assets/sources-icon.png) dans le coin supérieur droit de l’espace pour afficher une liste de sources pour toutes les cartes de cet espace.
1. (Facultatif) Cliquez sur **Commentaires** ![Icône de commentaire](assets/comments-icon.png) dans le coin supérieur droit de la zone de travail et **@** marquez les autres pour commencer un brainstorming dans l’espace.

   Les utilisateurs recevront une notification par e-mail concernant la balise .

   >[!TIP]
   >
   >Vous pouvez ajouter des commentaires pour une carte ou un jeu de cartes.

1. (Facultatif) Cliquez sur l’icône **Filtrer** ![Icône Filtrer](assets/filter-comments-icon.png) dans la carte de commentaire pour filtrer les commentaires selon les critères suivants :


   * Réviseurs
   * Heure à laquelle le commentaire a été ajouté
   * Statut (le commentaire a été résolu ou est en attente)
   * Non lu (affiche uniquement les commentaires non lus)
1. (Facultatif) Utilisez les icônes **Pouces vers le haut** ou **Pouces vers le bas** sur une carte ![Pouces vers le haut ou vers le bas](assets/thumbs-up-and-down-icons.png) pour donner votre avis sur l’exactitude des informations sur la carte.
1. Cliquez sur une carte ou sur le cadre contenant toutes les cartes, puis cliquez sur **Ajouter au brief** pour ajouter leurs informations au brief.

   Workfront associe chaque information au champ qu’il trouve le plus susceptible de la stocker.

   Par exemple, les chronologies sont ajoutées aux champs de type date et les descriptions aux champs de type paragraphe.

1. (Conditionnel) Cliquez sur une carte, puis sur **Demander à l’IA de ...** pour obtenir des idées sur l’étape suivante, avant d’ajouter les informations au brief. Les réponses se situent dans le contexte des informations de chaque carte.
1. Cliquez sur l’icône **Ajouter des documents** ![Icône Ajouter des documents](assets/add-documents-in-ideation-space.png) dans le coin supérieur gauche de la zone de travail Idéation pour charger des documents dans l’espace. Vous pouvez ajouter de nouveaux documents ou des documents que vous avez déjà ajoutés à l&#39;espace.

   >[!TIP]
   >
   >Le paramètre Documents doit être activé pour pouvoir accéder aux documents et les charger dans l’espace.
   >Pour plus d’informations, consultez la section [Configurer la zone de travail de l’espace d’idéation](#configure-the-ideation-space-canvas) dans cet article.
   > 
1. Cliquez sur l&#39;icône **Ajouter des enregistrements Workfront Connected Planning** ![Ajouter des enregistrements Workfront Connected Planning](assets/add-from-wf-planning-on-ideations-space.png) et sélectionnez un type d&#39;enregistrement connecté, puis un enregistrement de chaque type pour ajouter les informations de cet enregistrement au type d&#39;enregistrement que vous avez sélectionné.

   Une carte est créée pour l’enregistrement que vous avez sélectionné pour l’ajouter à l’espace. Le type d’enregistrement s’affiche dans le coin supérieur gauche de la carte de l’enregistrement.

   >[!TIP]
   >
   >* L&#39;icône **Ajouter des enregistrements Planning connectés Workfront** n&#39;est pas disponible lorsque vous accédez à l&#39;espace Idéation à partir du menu Principal et le brief n&#39;est pas associé à un enregistrement Planning.
   >
   >* Seuls les enregistrements de planification connectés seront disponibles pour être ajoutés à la zone de travail de l&#39;espace d&#39;idéation comme contexte de votre idéation. Chaque carte d’enregistrement connectée ajoutée à la zone de travail influence le type de contenu créé et utilise ce contexte, le cas échéant, lors de votre idéation.
   >
   >   Par exemple, si vous souhaitez créer une campagne qui doit utiliser les types d’enregistrements existants, ajoutez ces enregistrements à la zone de travail.

1. (Facultatif) Cliquez sur le menu **Plus** ![Plus](assets/more-menu.png) sur la carte d’enregistrement connectée et cliquez sur **Afficher dans Workfront**.

   La page de détails de l’enregistrement s’ouvre dans un autre onglet du navigateur dans Workfront Planning.
1. (Facultatif) Select le cadre d’idéation ou une carte, cliquez sur l’icône **Supprimer**, puis sur **Supprimer** pour confirmer. La carte est supprimée de la zone de travail de l’Espace d’idéation .

   Lorsque vous supprimez des cartes correspondant à un document stocké ou à un enregistrement, les éléments sont supprimés de la zone de travail, mais ils restent dans leurs applications respectives.

1. (Facultatif) Utilisez à tout moment la case **Demander à un collègue** dans le coin inférieur droit pour affiner votre idée.

   Par exemple, saisissez `regenerate` pour une carte spécifique afin que l’IA rétablisse cette carte à l’aide du contexte mis à jour. L&#39;espace idéation reprend ses étapes de raisonnement (recherche, synthèse, citation) et met à jour les cartes concernées.

1. (Facultatif) Cliquez sur l&#39;un des connecteurs violets de n&#39;importe quel jeu de cartes d&#39;idéation, puis cliquez sur l&#39;icône **Copier l&#39;invite complète** pour copier l&#39;invite qui a généré la carte dans le presse-papiers, puis collez-la dans la zone d&#39;invite de Coworker.

   ![Copier sur l&#39;icône de la barre d&#39;invite](assets/copy-to-prompt-bar-icon-highlighted.png)

1. (Facultatif) Cliquez sur les icônes **Annuler** ou **Rétablir** ![Annuler et rétablir](assets/undo-redo-icons.png) en haut de la zone de travail pour annuler ou inverser une action.
1. Effectuez un zoom arrière pour obtenir une vue d’ensemble : l’objectif de votre campagne d’origine, toutes les cartes conceptuelles générées par l’IA avec des citations, des documents supplémentaires, les enregistrements Workfront Planning réels que vous avez extraits (produits, personnes, etc.). La vignette de résumé **Brief** dans le coin inférieur gauche regroupe tout.

1. Cliquez sur l’image d’aperçu du résumé dans le coin inférieur gauche et passez en revue le résumé, puis cliquez sur l’une des options suivantes :

   * **Exporter dans un fichier**. Vous pouvez exporter le brief vers les types de fichiers suivants :

     * PDF
     * Mot
     * PowerPoint (avec ou sans modèle)
   * **Exporter vers Workfront Planning**. L&#39;exportation remplace toutes les données de champ existantes dans l&#39;enregistrement Planning correspondant à l&#39;idéation.

   >[!TIP]
   >
   >**L&#39;option Exporter vers Workfront Planning** est grisée lorsque vous accédez à l&#39;espace Idéation à partir du menu Principal et le brief n&#39;est pas associé à un enregistrement Planning.

   Cela met fin à la création de l’enregistrement ou du fichier avec les informations supplémentaires. Si vous avez démarré à partir d’un enregistrement existant, les informations du brief sont ajoutées à l’enregistrement. Si vous avez commencé avec un nouvel enregistrement, celui-ci est créé avec les informations contenues dans le mémoire.

   Pour plus d&#39;informations sur la mise à jour des enregistrements Planning à l&#39;aide de résumés, reportez-vous à la section « Considérations relatives à l&#39;utilisation de l&#39;espace Idéation pour créer des enregistrements » de l&#39;article [Créer des enregistrements Planning à partir de résumés d&#39;espace Idéation](/help/quicksilver/planning/ideation/create-records-in-ideation-space-for-planning.md).
1. (Facultatif) Cliquez sur **Partager** pour partager la zone de travail d&#39;idéation avec d&#39;autres personnes.

   Pour plus d&#39;informations, voir [Partager un espace d&#39;idéation avec d&#39;autres](/help/quicksilver/planning/ideation/share-the-ideation-space.md).

## Configuration de la zone de travail de l’espace d’idéation

Il existe des commandes pour l’espace Idéation qui configurent ce que vous voyez à l’écran et vous aident à naviguer dans la zone de travail.

1. Cliquez sur l’icône **Paramètres** ![Paramètres](assets/setting-icon.png) pour contrôler où l’IA extrait les informations, puis choisissez l’un des **types de Source** suivants :

   * **Documents** — documents chargés dans l&#39;espace sélectionné
   * **Recherche Web** — Recherche Web externe
   <!--
     **CJA** — Adobe Customer Journey Analytics
    -->
1. Cliquer sur **Enregistrer**.

1. Cliquez sur le menu déroulant **niveau de zoom** à gauche de l&#39;icône **Aide** ![Icône Aide](assets/more-information-icon.png) pour sélectionner une option.

   Choisissez l’une des options suivantes :

   * **Zoom pour ajuster**
   * **Zoom avant**
   * **Zoom arrière**
   * Zoom sur **50**, **100**, **150** ou **200 %**
   * **Afficher la grille à points** : activez la sélection pour afficher la grille à points.
   * **Visite guidée du produit** : désactivez la sélection pour exclure les indications de guidage lors de l’utilisation de l’espace Idéation.

1. Cliquez sur l’icône **Aide** ![Icône d’aide](assets/more-information-icon.png) pour consulter les raccourcis clavier que vous pouvez utiliser pour parcourir la zone de travail ou sélectionner une autre valeur de zoom :

| Action | Raccourci |
| --- | --- |
| Zoom avant/arrière | Ctrl/⌘ + / − |
| Zoom à 100 % / | Ctrl/⌘ 1 / 1 |
| Zoom à 200 % / | Ctrl/⌘ 2 / 2 |
| Zoom pour ajuster | Ctrl/⌘ 0 / 0 |
| Zoom pour ajuster la sélection | Alt Ctrl 0 |
| Zoom sur le curseur | Ctrl/⌘ défilement |
| Panoramique | Glisser l’espace de maintien |
| Afficher/masquer la grille de points | Go |

<!--

    Once opened, the Ideation space agent goes through the following steps:

    1. **Data ingestion and synthesis**:  Pulls relevant information from connected sources. For example: 
    
        * Existing record types or the existing record type that you started from. 
        * Recent documents you might have uploaded in the ideation space. 
        * Web information that matches your prompt criteria.

            >[!TIP]
            >
            >The Web search setting must be turned on for AI to be able to look for information on the web.  
            >For information, see the section [Configure the Ideation space](#configure-the-ideation-space)in this article.
            >
    1. **Audience definition**: Identifies or recommends target audience parameters based on historical patterns
    1. **Strategy framing**: Structures the strategic narrative for the campaign
    1. **Messaging and concept ideation**: Generates initial message options and creative concept directions
    1. **Brief generation and planning handoff**: Produces a structured brief that feeds back into the Workfront Planning workspace

        When the Ideation agent finishes the process of collecting all the information, the following things occur: 
    
        * Five cards are created and are organized by relevant and like-information. 

            The cards are titled using various steps in the creation of the requested record, for easy recognition. 
    
            For example, they could be named:

            * Plan
            * Timeline
            * Segments
            * Mechanics  
            * Messaging 

        The cards titles are custom to each card in the ideation. 

        * The cards are placed inside the same frame indicating this is the result of one ideation. 

        * A brief is created and displays in a preview image in the lower-left corner of the Ideation space. <!
    
        The brief contains suggested fields that the system considers pertinent to the ideas you are exploring. 
-->






