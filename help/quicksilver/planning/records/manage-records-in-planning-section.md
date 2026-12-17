---
title: Gestion des enregistrements dans la section Planification des objets Adobe Workfront
description: Vous pouvez afficher les enregistrements Workfront Planning connectés aux objets Adobe Workfront dans la section Planning d'un objet Workfront, dans le panneau de gauche.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: d86cf3f9-cacc-4457-acb3-a5122ae91be8
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/-QH0K-HG7X7i6xwKxrBkXQzUbefI2-HI1RliZJMCIDU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: d6b8847675bdda4450ffbd635019881090626e4c
workflow-type: tm+mt
source-wordcount: '1790'
ht-degree: 4%
---
<!--add also Group and Company when they are available-->

# Gérer les connexions d’enregistrement à partir d’objets Workfront

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md).</span>
-->

{{planning-important-intro}}

Vous pouvez afficher les enregistrements Workfront Planning dans Workfront dans les zones suivantes des objets qui y sont connectés :

* La section Planning d’un objet Workfront : affiche tous les types d’enregistrements connectés à un objet et leurs enregistrements correspondants connectés.
* Un champ personnalisé de connexion Planning : affiche un type d’enregistrement, ses enregistrements connectés respectifs et jusqu’à 7 champs de recherche des enregistrements connectés.

## Conditions d’accès

+++ Développez pour afficher les conditions d’accès requises pour la fonctionnalité de cet article. 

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
   <td role="rowheader"><p>Package Adobe Workfront</p></td> 
   <td> 
<p>Tout Workfront ou workflow avec un package Planning</p>
Ou
<p>Tout package Planning lorsqu’il est acheté en tant que produit autonome</p>
   </td> 
  <tr> 
   <td role="rowheader"><p>Licence Adobe Workfront</p></td> 
   <td><p>Norme de workflow</p>
   </td> 
  </tr> 
   <tr> 
   <td role="rowheader"><p>Licence Adobe Planning</p></td> 
   <td><p>Norme de planification</p>
   </td> 
  </tr>
  <tr>
   <td role="rowheader"><p>Configuration du niveau d’accès</p></td>
   <td><p>Vous devez ajouter un workflow et un type de licence Planning au niveau d'accès lorsque vous disposez à la fois d'un workflow et d'un package Planning</p> 
   <p>Accès en affichage ou supérieur aux projets, programmes et portefeuilles</p> 
</td>
  </tr>
<tr>
   <td role="rowheader"><p>Autorisations d’objet</p></td>
   <td>
   <p>Dans Workfront, autorisations d'affichage ou supérieures pour un projet, un portfolio ou un programme</a> </p> 
   <p>Dans Workfront Planning :</p>
   <ul><li>Afficher les autorisations d’accès à un espace de travail et le type d’enregistrement pour afficher tous les enregistrements connectés </li>
   Ou
   <li> Accorder des autorisations supérieures ou égales à un espace de travail et un type d’enregistrement et Gérer les autorisations d’un enregistrement pour connecter ou déconnecter des enregistrements</a></li></ul> 
   <p>Les administrateurs système disposent d’autorisations sur tous les espaces de travail Workfront Planning, y compris ceux qu’ils n’ont pas créés</p> 
  </td>
  </tr>   
</tbody> 
</table>

Pour plus d’informations sur les exigences d’accès à Workfront, consultez [Exigences d’accès dans la documentation de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++   


<!--
Old:
<table style="table-layout:auto">
 <col>
 </col>
 <col>
 </col>
 <tbody>
    <tr>
<tr>
<td>
   <p> Products</p> </td>
   <td>
   <ul><li><p> Adobe Workfront</p></li>
   <li><p> Adobe Workfront Planning<p></li></ul></td>
  </tr>  
 <tr>
   <td role="rowheader"><p>Adobe Workfront plan*</p></td>
   <td>
<p>Any of the following Workfront plans:</p>
<ul><li>Select</li>
<li>Prime</li>
<li>Ultimate</li></ul>
<p>Workfront Planning is not available for legacy Workfront plans</p>
   </td>

<tr>
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td>
   <td>
<p>Any</p>
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p>
   </td>

<tr>
   <td role="rowheader"><p>Adobe Workfront platform</p></td>
   <td>
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p>
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p>
   </td>
  </tr>
  </tr>
  <tr>
   <td role="rowheader"><p>Adobe Workfront license*</p></td>
   <td>
   <p>Standard</p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p>
  </td>
  </tr>
  <tr>
   <td role="rowheader"><p>Access level configuration</p></td>
   <td> <p>View or higher access to Projects, Programs, and Portfolios</p>  
   <p>There is no access level configuration for Workfront Planning. </p>
</td>
  </tr>
<tr>
   <td role="rowheader"><p>Object permissions</p></td>
   <td>
   <p>In Workfront, View or higher permissions to a project, portfolio, or program</a> </p> 
   <p>In Workfront Planning:
   <ul><li>
   View permissions to a workspace and record type to view any connected records </li>
   or
   <li> Contribute or higher permissions to a workspace and record type  to connect or disconnect records</a></li></ul> </p>  
   <p>System Administrators have permissions to all Workfront Planning workspaces, including the ones they did not create</p> 
  </td>
  </tr>
 </tbody>
</table>
-->


## Gestion des enregistrements dans la section Planification

Vous pouvez utiliser la section Planification d’un objet Workfront pour afficher tous les types d’enregistrements et leurs enregistrements respectifs connectés à l’objet Workfront.
La section Planning est disponible pour les objets Workfront suivants :

* Projet
* Portfolio
* Programme
<!--
* Group
* Company
-->

### Considérations relatives à la section Planification des objets Workfront

Tenez compte des points suivants lorsque vous affichez les enregistrements Workfront Planning à partir de la section Planning d’un objet Workfront :

* Les types d’enregistrements Workfront Planning doivent d’abord être connectés aux types d’objets Workfront.

  Pour plus d’informations, voir les articles suivants :

  * [Connecter les types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md)
  * [Connecter des enregistrements](/help/quicksilver/planning/records/connect-records.md)
* Vous pouvez afficher la section Planning à partir d&#39;un objet Workfront, même si aucun enregistrement n&#39;est associé à l&#39;objet Workfront.
* Un type d&#39;enregistrement ne s&#39;affiche dans la zone Planning d&#39;un objet Workfront que lorsque vous activez le champ Créer correspondant dans le paramètre de type d&#39;enregistrement lié lors de la création de la connexion entre deux types d&#39;enregistrement.

  Pour plus d’informations, consultez la section [Connecter des types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).

### Gérer les connexions aux enregistrements à partir de la section Planification

{{step1-to-planning}}

1. Cliquez sur la vignette d’un espace de travail.

   L’espace de travail s’ouvre et les types d’enregistrements s’affichent sous forme de cartes.

1. Cliquez sur la carte d’un type d’enregistrement connecté à un projet, un portfolio ou un programme Workfront.
1. Accédez à un champ d’enregistrement connecté ayant une connexion avec un objet Workfront, en mode Tableau ou à partir de la page de détails d’un enregistrement. Pour plus d’informations, consultez la section [Connecter les enregistrements](/help/quicksilver/planning/records/connect-records.md).
1. Cliquez sur le nom d’un objet Workfront dans le champ d’enregistrement connecté.
La page de l’objet s’ouvre dans Workfront.

   >[!NOTE]
   >
   >  Si vous connaissez un objet Workfront déjà connecté à un enregistrement Planning, vous pouvez accéder à la section Planning à partir de l&#39;objet Workfront.

1. Cliquez sur **Planification** dans le panneau de gauche.

   >[!NOTE]
   >
   >   Votre administrateur Workfront ou de groupe doit ajouter la section Planification à votre modèle de mise en page avant qu’elle ne s’affiche pour un projet, un portfolio ou un programme Workfront.

   La section Planification s’affiche avec les informations suivantes :

   * Les enregistrements connectés s’affichent sur des cartes individuelles contenant les informations suivantes :
     * Nom de l’enregistrement
     * La miniature de l’enregistrement
     * Nom du champ d’enregistrement connecté tel qu’il s’affiche dans Workfront Planning.
   * Les enregistrements s’affichent dans leur espace de travail et leur type d’enregistrement respectifs.

   ![Section Planification du projet](assets/planning-section-on-project.png)

1. (Facultatif) Cliquez sur **Afficher toutes les connexions** pour afficher tous les types d’enregistrements connectés, y compris ceux sans enregistrements connectés. Par défaut, les types d’enregistrements sans enregistrements connectés ne s’affichent pas.
1. Cliquez sur une carte d’enregistrement pour afficher plus d’informations sur l’enregistrement. La zone de prévisualisation des enregistrements s’affiche.
1. (Facultatif) Commencez à modifier les champs dans la zone d’aperçu de l’enregistrement. Vos modifications sont enregistrées automatiquement.
1. (Facultatif) Cliquez sur l&#39;icône **Ouvrir dans un nouvel onglet** ![Ouvrir les détails dans une nouvelle icône d&#39;onglet](assets/open-details-in-a-new-tab-icon.png) dans le coin supérieur droit de la zone d&#39;aperçu pour ouvrir la page des détails de l&#39;enregistrement. La page de détails de l’enregistrement s’ouvre dans Workfront Planning.
1. (Facultatif) Pointez sur une carte d’enregistrement, puis cliquez sur l’icône Déconnecter l’enregistrement **-**, puis sur **Déconnecter**.
Les événements suivants se produisent :
   * L’enregistrement n’est plus connecté à l’objet Workfront.
   * L’objet Workfront est également supprimé du champ connecté de l’enregistrement dans Workfront Planning.
   * Les valeurs des champs de recherche Workfront liés à l&#39;enregistrement Planning sont également supprimées.
1. Cliquez sur **Connexion** pour connecter d&#39;autres enregistrements pour les types d&#39;enregistrements connectés.

   Pour plus d’informations, consultez [Connecter les enregistrements](/help/quicksilver/planning/records/connect-records.md).
1. (Facultatif) Si vous ne parvenez pas à trouver un enregistrement à connecter et que vous souhaitez l’ajouter, cliquez sur **+ Ajouter** pour ajouter un nouvel enregistrement. Pour plus d&#39;informations, consultez la section « Créer des enregistrements en les connectant à partir d&#39;autres enregistrements » dans l&#39;article [Créer des enregistrements](/help/quicksilver/planning/records/create-records.md).

   Les événements suivants se produisent :

   * Les enregistrements sont immédiatement associés à l&#39;objet Workfront et s&#39;affichent dans la section Planning.
   * L’objet Workfront est ajouté au champ connecté de l’enregistrement Workfront Planning.
   * Les valeurs des champs de recherche Workfront connectés à l’enregistrement Planning sont renseignées dans Workfront Planning.

## Gérer les enregistrements dans le type de champ de connexion Planning

Vous pouvez utiliser un champ personnalisé de connexion Planning sur un objet Workfront pour afficher un type d’enregistrement et ses enregistrements respectifs connectés à l’objet Workfront.

Vous pouvez contrôler quels types d&#39;enregistrements Planning s&#39;affichent pour l&#39;objet Workfront lorsque vous créez des champs personnalisés de connexion Planning.

* Le champ de connexion Planning affiche les enregistrements Planning après l&#39;établissement d&#39;une connexion et lorsque le champ est joint à des formulaires pour les objets Workfront suivants :

  * Projet
  * Portfolio
  * Programme
  * Groupe
  * Entreprise

Pour plus d&#39;informations, voir [Créer un formulaire](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

### Considérations relatives au type de champ de connexion Planning

Tenez compte des points suivants lorsque vous affichez les enregistrements Workfront Planning à partir du champ de connexion Planning d’un objet Workfront :

* Un champ de connexion Planning s’affiche de la manière suivante sur le formulaire personnalisé d’un objet Workfront, une fois les enregistrements Planning connectés à l’objet Workfront :

  * Si seul le champ principal de l&#39;enregistrement connecté est sélectionné, le champ de connexion Planning s&#39;affiche sous la forme d&#39;un champ à plusieurs valeurs, si la connexion permet de lier plusieurs enregistrements. Pour plus d&#39;informations, consultez [Présentation des types d&#39;enregistrements Connect](/help/quicksilver/planning/architecture/connect-record-types-overview.md).
  * Si votre administrateur Workfront ou de groupe a ajouté des champs de recherche supplémentaires à partir de l’enregistrement connecté dans le formulaire personnalisé, le champ de connexion Planning s’affiche sous la forme d’une table. Vous pouvez sélectionner jusqu&#39;à 7 champs pour le champ de connexion Planification . La vue Tableau est en lecture seule.

* Vous ne pouvez associer qu&#39;un seul type d&#39;enregistrement à un champ de connexion Planning. Le nombre de champs de connexion Planning d’un formulaire n’est pas limité.
* Vous devez disposer des droits d&#39;accès et des autorisations appropriés sur l&#39;objet, l&#39;enregistrement et Workfront Planning pour joindre un formulaire personnalisé avec un champ personnalisé de connexion Planning à un objet Workfront.
* Vous devez disposer des autorisations de niveau Contribution pour un espace de travail dans Workfront Planning afin de pouvoir connecter ou déconnecter des enregistrements du champ de connexion Planning d&#39;un objet Workfront.
* Les types d’enregistrements Workfront Planning doivent d’abord être connectés aux types d’objets Workfront. Pour plus d’informations, consultez la section [Connecter des types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).Les enregistrements Workfront Planning sont ainsi accessibles depuis Workfront.
* Vous pouvez connecter ou déconnecter des enregistrements du champ de connexion Planning d&#39;un objet Workfront uniquement pour les objets qui peuvent avoir des connexions Workfront Planning.

  Par exemple, vous pouvez joindre aux tâches un formulaire personnalisé avec un champ de connexion Planning, mais vous ne pouvez pas connecter les objets Workfront Planning aux tâches.
* Vous ne pouvez pas modifier un champ de connexion Planning lors de la modification en bloc d’objets Workfront.
* Un type d&#39;enregistrement ne s&#39;affiche dans un champ personnalisé de connexion Planning d&#39;un objet Workfront que lorsque vous activez le paramètre Créer le champ correspondant dans le type d&#39;enregistrement lié lors de la création de la connexion entre deux types d&#39;enregistrement.

  Pour plus d’informations, consultez la section [Connecter des types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).

### Gérer les connexions d&#39;enregistrement à partir du type de champ de connexion Planning

1. Accédez à l&#39;un des types d&#39;objets suivants qui a été connecté à un type d&#39;enregistrement Workfront Planning :

   * Projet
   * Portfolio
   * Programme
   * Entreprise
   * Groupe

1. Cliquez sur **&lt; Objet > Détails** dans le panneau de gauche.
1. (Conditionnel) Ajoutez un formulaire personnalisé avec au moins un champ de connexion Planning pour l&#39;objet que vous avez sélectionné, s&#39;il n&#39;en existe pas.

   >[!NOTE]
   >
   >Votre administrateur Workfront ou de groupe doit d&#39;abord créer le formulaire et y ajouter un champ de connexion Planning avant de pouvoir l&#39;ajouter à un objet.


1. Cliquez dans le champ pour ajouter des enregistrements connectés, puis cliquez sur la flèche pointant vers le bas à l’intérieur du champ pour sélectionner des enregistrements dans la liste.

   ![Champ de connexion Planning sur le projet avec liste d&#39;enregistrements ouverte](assets/planning-connection-field-on-project-with-record-list-open.png)

   >[!TIP]
   >
   >Vous ne pouvez pas ajouter d&#39;enregistrements aux champs de connexion Planning qui sont associés à des objets Workfront autres que l&#39;objet que vous avez sélectionné lors de la configuration du champ.
   >
   >Par exemple, vous ne pouvez pas ajouter d’enregistrements à un champ de connexion Planning créé pour une connexion Portfolio à partir du formulaire personnalisé d’un projet.
   >
   >Cela indique que l’objet du champ et l’objet que vous avez sélectionné ne correspondent pas.
   >
   >![Avertissement du champ de connexion Planning d&#39;objet non pris en charge sur le formulaire](assets/warning-unsupported-object-planning-connection-field-on-form.png)

1. Cliquez en dehors de la liste pour la fermer.

   Les événements suivants se produisent :

   * Les enregistrements sont immédiatement associés à l&#39;objet Workfront et s&#39;affichent dans le champ de connexion Planning ainsi que dans la section Planning de l&#39;objet Workfront.
   * L’objet Workfront est ajouté au champ connecté de l’enregistrement Workfront Planning.
   * Les valeurs des champs de recherche Workfront connectés à l’enregistrement Planning sont renseignées dans Workfront Planning.
   * Si votre administrateur Workfront ou votre administrateur de groupes a ajouté des champs de recherche d’enregistrement lors de la création du formulaire personnalisé, les champs de recherche d’enregistrement sont automatiquement renseignés dans une vue Tableau. La vue Tableau du champ de connexion Planning est en lecture seule.

     ![Champ de connexion Planning avec table sur le formulaire personnalisé des détails du projet](assets/planning-connection-field-with-table-on-project-details-custom-form.png)

     >[!NOTE]
     >
     >La vue Tableau s&#39;affiche uniquement lorsque des champs de recherche ont été ajoutés au champ Connexions Planning du formulaire personnalisé.


1. (Facultatif) Cliquez sur le nom d&#39;un enregistrement ou survolez-le avec la souris, puis cliquez sur l&#39;icône **Ouvrir l&#39;enregistrement** ![Icône Ouvrir l&#39;enregistrement sur le formulaire personnalisé de la connexion Planning](assets/open-record-icon-on-planning-connection-custom-form.png) dans le champ Connexion Planning pour l&#39;ouvrir dans Workfront Planning.
La zone d&#39;aperçu des détails des enregistrements Workfront Planning s&#39;ouvre.
1. Passez en revue ou modifiez les informations sur l’enregistrement, ou cliquez sur l’icône **Ouvrir dans un nouvel onglet**![Ouvrir l’enregistrement dans un nouvel onglet](assets/open-details-in-a-new-tab-icon.png) pour ouvrir la page des détails de l’enregistrement.

1. (Facultatif) Dans le formulaire personnalisé de Workfront, cliquez sur l’icône **Supprimer** ![Icône Supprimer](assets/remove-icon.png) à côté du nom de l’enregistrement pour le supprimer du champ de connexion Planning et le déconnecter de l’objet Workfront.
L&#39;objet Workfront est déconnecté de l&#39;enregistrement Planning et toutes les informations de recherche de Workfront sont supprimées de l&#39;enregistrement.

1. Cliquez sur **Enregistrer les modifications** pour enregistrer le formulaire personnalisé et toute autre modification apportée à l’objet Workfront.
