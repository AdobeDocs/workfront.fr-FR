---
title: Envoi de requêtes Adobe Workfront Planning
description: Une fois qu'une personne a partagé avec vous un lien vers un formulaire de demande à partir d'une page de type d'enregistrement dans Adobe Workfront Planning, vous pouvez ajouter une demande afin de créer des enregistrements pour le type d'enregistrement associé au formulaire de demande.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 635045c5-17e6-483e-912b-4e9617571137
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/-ksnbkmFi7s42lp3Fnb6uVaO3JCseU48W9VSacVY-GI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '3300'
ht-degree: 3%
---
# Envoyer des demandes Adobe Workfront Planning pour créer des enregistrements

<!--update title when there will be more functionality added to the Planning requests, besides creating records-->


<span class="preview">Les informations mises en surbrillance sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Une fois qu’un gestionnaire d’espace de travail a créé un formulaire de demande pour un type d’enregistrement dans Adobe Workfront Planning, vous pouvez utiliser le formulaire pour envoyer des demandes qui créeront des enregistrements pour le type d’enregistrement associé au formulaire.

Vous pouvez envoyer une demande Workfront Planning à partir des zones suivantes :

* Dans la zone des Requêtes de Workfront ou dans le widget Mes requêtes de l’Accueil.
* D’un lien direct vers le formulaire de demande qui a été partagé.
* À partir de la page Type d’enregistrement , lorsque vous ajoutez un nouvel enregistrement en soumettant une demande. Pour plus d’informations, voir [Créer des enregistrements](/help/quicksilver/planning/records/create-records.md).

Cet article décrit comment envoyer une demande d’ajout de nouveaux enregistrements à un type d’enregistrement à partir de la zone des Demandes de Workfront ou d’un lien partagé.

Les responsables Workspace peuvent créer des formulaires de demande que vous pouvez utiliser, en tant qu&#39;utilisateur ou personne externe, pour envoyer des demandes aux types d&#39;enregistrements Planning. Les demandes créent des enregistrements pour le type d’enregistrement associé au formulaire de demande.

Pour plus d&#39;informations sur la façon dont un responsable d&#39;espace de travail peut créer un formulaire de demande et l&#39;associer à un type d&#39;enregistrement, voir [Créer et gérer un formulaire de demande dans Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Package Adobe Workfront</p></td> 
   <td> 
<p>Tout Workfront ou workflow avec un package Planning</p> 
Ou
<p>Toute planification Workfront lors de l’achat en tant que produit autonome</p> 
 </tr> 
  <tr> 
   <td role="rowheader"><p>Licence Adobe Workfront</p></td> 
   <td><p>Tous</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licence Adobe Planning</p></td> 
   <td><p>Tous</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Configuration du niveau d’accès</p></td> 
   <td> <p>Vous devez ajouter un workflow et un type de licence Planning au niveau d'accès lorsque vous disposez à la fois d'un workflow et d'un package Planning</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Autorisations d’objet</p></td> 
   <td>   <p>Autorisations d’affichage ou supérieures pour un espace de travail et un type d’enregistrement, si vous êtes un utilisateur Workfront</p>  </td> 
  </tr>  
</tbody> 
</table>

Pour plus d’informations sur les exigences d’accès à Workfront, consultez [Exigences d’accès dans la documentation de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Conditions préalables

Les éléments suivants doivent être en place avant de pouvoir soumettre une demande à un formulaire de demande Workfront Planning :

* Les éléments suivants doivent exister dans Workfront Planning :

  * Un espace de travail
  * Un type d’enregistrement
  * Formulaire de demande associé à un type d’enregistrement.

    Pour plus d&#39;informations, voir [Création d&#39;un formulaire de demande dans Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

* Le formulaire de demande doit être partagé d&#39;une manière accessible. Les scénarios suivants sont possibles :

  * En interne, le formulaire doit être partagé avec les utilisateurs qui disposent d’autorisations d’affichage ou supérieures dans l’espace de travail.

    Les utilisateurs de Workfront peuvent accéder au formulaire à partir d’un lien ou le trouver dans la zone des Demandes de Workfront.

  * En externe, en partageant un lien vers le formulaire d’enregistrement avec des personnes externes qui ne disposent pas d’un compte Workfront.

    Les utilisateurs de Workfront peuvent également accéder au lien partagé avec des personnes externes.

* S’il est partagé avec un lien, le lien vers le formulaire ne doit pas expirer.

## Considérations relatives à l’envoi de requêtes à Workfront Planning

* Vous ne pouvez modifier une demande envoyée qu’avant la création d’un enregistrement à partir de celle-ci. Une fois l’enregistrement créé, vous ne pouvez plus modifier la demande envoyée.
* Chaque demande envoyée crée un enregistrement pour le type d’enregistrement associé au formulaire que vous utilisez, si le formulaire n’est pas associé à une approbation ou si l’approbation a été accordée par tous les approbateurs.
* Les enregistrements créés par l&#39;envoi de formulaires de demande sont identiques aux enregistrements ajoutés par le biais de toute autre méthode dans Workfront Planning.

  Pour plus d’informations, voir [Créer des enregistrements](/help/quicksilver/planning/records/create-records.md).
* Les enregistrements créés par l’envoi de formulaires de demande sont connectés à la demande d’origine. Impossible de supprimer cette connexion.
* Vous pouvez afficher à la fois les enregistrements créés et les requêtes utilisées pour les créer dans les zones suivantes :
  * Zone des requêtes dans Workfront.
  * Dans un champ connecté d’une page de type d’enregistrement dans Workfront Planning, lorsque vous ajoutez la requête en tant qu’enregistrement connecté.
  * Dans un champ connecté de la zone Détails d’un enregistrement dans Workfront Planning lorsque vous ajoutez la requête en tant qu’enregistrement connecté.

  >[!TIP]
  >
  >Vous pouvez afficher le nom de la demande dans le champ Objet de la zone Demandes de Workfront ou dans le champ Connexion à la demande d’origine de Workfront Planning.

* Les demandes Planning envoyées sont visibles uniquement dans la nouvelle expérience de demande. Les requêtes Planning ne s’affichent pas dans l’expérience des requêtes héritées.

  Pour plus d&#39;informations, voir [Création et envoi de requêtes](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).
* Il existe des limitations dans l’affichage de certains types de champs dans un formulaire de demande ou dans la page des détails de la demande après l’envoi d’un formulaire.

  Pour plus d&#39;informations, voir [Création et gestion d&#39;un formulaire de demande dans Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

* Lorsque vous soumettez un formulaire de demande pour créer des enregistrements à partir d&#39;un type d&#39;enregistrement global, les nouveaux enregistrements sont enregistrés dans le type d&#39;enregistrement principal ou secondaire, selon l&#39;endroit d&#39;où vous les soumettez.

  <!--
   Depending on which environment you use to submit requests and create records,
   -->
  Les scénarios suivants existent lorsque vous envoyez des formulaires pour des formulaires de demande associés à des types d’enregistrements globaux :

  * Lorsque vous envoyez un formulaire de demande à partir de la page d&#39;un type d&#39;enregistrement global secondaire, l&#39;enregistrement s&#39;affiche sur la page du type d&#39;enregistrement secondaire. Les utilisateurs verront également le nouvel enregistrement sur la page du type d’enregistrement principal, s’ils ont accès à l’espace de travail secondaire.
  * Lorsque vous soumettez un formulaire de demande à partir de la page type d&#39;enregistrement principal ou en utilisant toute autre méthode décrite dans cet article, les enregistrements s&#39;affichent dans la page type d&#39;enregistrement principal.
  * Si le champ **Workspace** est disponible dans le formulaire de demande et que l’utilisateur choisit manuellement un espace de travail spécifique auquel ajouter l’enregistrement, l’enregistrement est enregistré dans cet espace, que le formulaire ait été sélectionné dans les pages de type d’enregistrement principal ou secondaire.

  <!--
   * In the Production environment:
        * If you submit a request form associated with a global record type using any method described in this article, the records display in the primary record type's page. 
   -->

  Pour plus d&#39;informations, consultez [Présentation du type d&#39;enregistrement de l&#39;espace de travail &#x200B;](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).

* Vous pouvez partager une demande avec d’autres personnes après qu’elle a été soumise.

  Pour plus d&#39;informations, voir [Partage de requêtes Planning](/help/quicksilver/planning/requests/share-requests.md).


<!--
Not sure how to change the request status, but dev also said: Changing the names of the statuses might lead to some inconsistency between unified-approvals-service and intake-approvals-flow.
-->

## Envoyez une demande à Workfront Planning dans la zone des Demandes de Workfront.

{{step1-to-requests}}

1. Activez le paramètre **Utiliser une nouvelle expérience**, dans le coin supérieur droit de l’écran.
L’activation de ce paramètre rend les formulaires de demande Workfront Planning disponibles dans la zone **Demandes** de Workfront.

   >[!TIP]
   >
   >
   >Pour pouvoir envoyer des demandes Workfront Planning dans cette zone, vous devez remplir les conditions suivantes :
   >
   >* Votre société a acheté une licence Workfront Planning.
   >
   >* Vous avez accès à l’affichage d’au moins un espace de travail.

1. Cliquez à l&#39;intérieur du **Quelle requête voulez-vous soumettre ?** boîte de conversation pour ouvrir une liste de formulaires de demande

   Ou

   <span class="preview">Dans l&#39;environnement Aperçu, cliquez sur **Requête** dans la boîte de dialogue de conversation. </span>
1. Select un formulaire de demande dans la liste ou commencez à saisir son nom, puis sélectionnez-le lorsqu’il apparaît dans la liste.

   Une fenêtre s’ouvre avec le nom du formulaire de demande en haut.

   >[!TIP]
   >
   >Les files d’attente des demandes Workfront contiennent le nom de la file d’attente et le nom du formulaire dans la liste des demandes. Les formulaires de demandes Planning affichent uniquement le nom du formulaire dans la liste des demandes.

1. Mettez à jour le champ **Objet**. Il s’agit du nom de la requête. Champ obligatoire.
1. Mettez à jour le champ **Nom**. Il s’agit du nom du futur enregistrement.

   >[!TIP]
   >
   >Le champ **Nom** est propre à votre organisation et peut afficher un libellé différent dans votre instance Workfront. Le champ est le champ principal de l’enregistrement.

1. Mettez à jour les champs restants dans le formulaire de demande. Les champs avec un astérisque rouge sont obligatoires.

   >[!TIP]
   >
   >Les valeurs des champs d’enregistrement connectés dépendants sont limitées par les règles de dépendance entre les enregistrements. Pour plus d&#39;informations, voir [Gérer les connexions dépendantes](/help/quicksilver/planning/architecture/manage-dependent-connections.md).
   >
   ><span class="preview">En cas de conflit dans les valeurs sélectionnées d&#39;un champ dépendant du formulaire de demande, vous devez résoudre le conflit avant de pouvoir enregistrer le formulaire.</span>

1. (Facultatif et conditionnel) Cliquez sur **Remplir le formulaire** pour joindre un fichier et laisser AI remplir le formulaire pour vous avec des informations à l’intérieur du fichier. <!--Workfront fills in the fields on the form based on information from previous requests.-->

   >[!TIP]
   >
   >* Votre entreprise doit autoriser **le remplissage de formulaire par l&#39;IA** dans les Préférences système pour pouvoir utiliser la fonctionnalité Remplir le formulaire.
   >
   >     Pour obtenir des instructions, consultez [Utiliser le remplissage de formulaire optimisé par l’IA pour remplir une demande à l’aide d’invites ou de documents](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).
   >
   >* <span class="preview">Si le gestionnaire d&#39;espace de travail a ajouté une invite par défaut au formulaire de demande, AI remplit le formulaire avec des informations basées sur les règles établies dans l&#39;invite par défaut.
   >
   >     Pour plus d&#39;informations, voir [Création et gestion d&#39;un formulaire de demande dans Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).



1. (Conditionnel) Si votre organisation autorise le **remplissage de formulaire par l’IA**, vous pouvez charger des documents sous forme d’invites. L’IA utilise ces documents pour remplir le formulaire. Vous pouvez accepter ou refuser les suggestions de l’IA avant d’envoyer la requête.


   Pour obtenir des instructions, consultez [Utiliser le remplissage de formulaire optimisé par l’IA pour remplir une demande à l’aide d’invites ou de documents](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).
1. Cliquez sur **Soumettre**.

   Le formulaire de demande se ferme et vous revenez à la zone **Demandes**.

   Votre formulaire est envoyé et les événements suivants se produisent :

   * Si le formulaire de demande n’a pas été associé à une approbation, la demande est ajoutée à la liste des Demandes dans la zone des Demandes Workfront et du widget Mes demandes dans l’Accueil, et un nouvel enregistrement est ajouté au type d’enregistrement associé au formulaire.

     Les champs suivants affichent les informations de demande et d’enregistrement dans la zone des Demandes et le widget Mes demandes dans l’Accueil :

     * **Objet** : nom de la demande d’origine tel qu’ajouté dans la zone des Demandes. Vous ne pouvez pas masquer ni supprimer le champ **Objet** de la liste des demandes. Le nom comporte un lien qui ouvre la page de requête dans Planning.
     * **Objet créé** : nom de l&#39;enregistrement créé à partir de la demande tel qu&#39;il s&#39;affiche dans Planning. Le nom de l’objet Créé comporte un lien qui ouvre l’enregistrement créé à partir de la requête.
     * **Type d&#39;objet** : nom de l&#39;espace de travail et type d&#39;enregistrement dans lequel des enregistrements ont été créés à partir de la demande dans Planning.
     * **Statut** : statut de l’objet de la requête. Pour plus d’informations sur les statuts des demandes, voir [Afficher les demandes envoyées](/help/quicksilver/manage-work/requests/create-requests/locate-submitted-requests.md).
     * **Formulaire de demande** : nom du formulaire de demande associé au type d&#39;enregistrement dans Planning.
     * **Statut de l&#39;objet créé** : statut de l&#39;enregistrement créé.

   * Si le formulaire de demande a été associé à une approbation, la demande est ajoutée à la liste des Demandes dans la zone des Demandes Workfront et au widget Mes Demandes avec le statut **En attente de révision**. Un nouvel enregistrement n&#39;est ajouté à la page de type d&#39;enregistrement qu&#39;une fois que les approbateurs l&#39;ont approuvé.

     Pour plus d&#39;informations, voir [Ajouter une approbation à un formulaire de demande](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

   * Vous pouvez ajouter le champ de connexion **Demande d&#39;origine** à un type d&#39;enregistrement dans Planning pour afficher le nom de la demande d&#39;origine qui a créé un enregistrement. Pour plus d’informations, consultez la section [Connecter des types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).
   * La demande est visible uniquement par le propriétaire, l&#39;approbateur et les personnes qui disposent au moins des autorisations d&#39;affichage de l&#39;espace de travail. Les administrateurs et administratrices de Workfront peuvent afficher toutes les demandes envoyées à n’importe quel espace de travail du système.
   * Vous recevez une notification in-app et un e-mail vous informant que la demande a été soumise avec succès ou envoyée pour révision.
   * Si le formulaire de demande a été associé à une approbation, les approbateurs reçoivent une notification in-app et par e-mail pour examiner et approuver la demande.

     La demande est associée à un lien dans l’e-mail de confirmation ou de validation.

1. (Facultatif) Cliquez sur **Afficher votre demande** dans le message de confirmation ou sur le nom de la demande dans la liste pour ouvrir la demande, ou cliquez sur l’icône **X** pour fermer la confirmation.
1. (Facultatif) Pour gérer l’affichage des informations dans la liste des demandes, mettez à jour les éléments d’affichage suivants pour la liste :

   * Afficher
   * Filtre
   * Colonnes
   * Regroupement
   * Formater les cellules
   * Hauteur de ligne

   Pour plus d&#39;informations, voir [Utiliser des listes améliorées](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

1. Cliquez sur le nom d’une requête dans la liste.

   La page des détails de la requête s’ouvre.

   ![Demander une page avec un commentaire](assets/new-request-page-with-comment.png)

1. (Facultatif) Saisissez un commentaire dans la zone **Commentaires**.
1. (Facultatif et conditionnel) Si la demande est en attente d’approbation et que vous avez ouvert la demande, cliquez sur l’icône **Plus** ![Menu Plus](assets/more-menu.png) à droite du nom de la demande, puis cliquez sur **Modifier** ou double-cliquez sur les champs de la demande pour les modifier.

   >[!NOTE]
   >
   >
   >* La modification d’une demande n’est possible que lorsqu’un enregistrement n’a pas encore été créé et que la demande est en attente d’approbation.
   >* Certains champs sont en lecture seule et vous ne pouvez pas les modifier.
   >* Vous ne pouvez plus modifier une demande après la création d’un enregistrement à partir de celle-ci.
   >* <span class="preview">En cas de conflit dans les valeurs sélectionnées d&#39;un champ dépendant de la requête, vous devez résoudre le conflit avant de pouvoir enregistrer la requête.</span>

1. (Facultatif) Après modification de la demande, cliquez sur **Envoyer les modifications**.
1. (Conditionnel) Si le formulaire de demande n&#39;est pas associé à une approbation, ou si la demande a été approuvée, cliquez sur le nom de la demande, puis cliquez sur le nom de l&#39;enregistrement dans le champ **Objet créé**.

   La page de l’enregistrement s’ouvre dans Workfront Planning.

   >[!TIP]
   >
   >* Si le champ principal de l&#39;enregistrement n&#39;a pas été mis à jour dans le formulaire de demande, le nom de l&#39;enregistrement dans le champ Enregistrement de la demande affiche **Sans titre**.
   >
   >* Si le formulaire de demande est associé à une approbation, l&#39;approbation doit être accordée avant que vous puissiez accéder à l&#39;enregistrement à partir de la page de demande. L&#39;enregistrement n&#39;est pas créé tant que l&#39;approbation n&#39;a pas été accordée.
   >  Pour plus d’informations sur l’approbation des demandes, voir [Approuver une demande dans Adobe Workfront Planning](/help/quicksilver/planning/requests/approve-request.md).

1. (Facultatif) Cliquez sur le nom du **Type d’enregistrement**.

   La page de type d’enregistrement s’ouvre dans Workfront Planning.

<!-- 
Moved from line 223, just after the "For information, see [Use enhanced lists]..." This is due to rendering bug.
Removing this as this is covered at a higher level in the Use enhanced lists article: 
1. (Optional) From the requests list, do any of the following:
   * Click **Filters** and start adding conditions for what requests you want to view in the Requests list. 
      ![Editing filters in the Requests area](assets/filters-editing-box-in-requests-planning-tab.png)
      You can filter by the following fields:  
      * **Workspace**: The workspace the request form is associated with.
      * **Object type**: The record type the request form is associated with.
      * **Entry date**: The date when the request was submitted.
      * **Request form**: The name of the request form used to submit the request.
      * **Status**: The status of the request.
      * **Entered by**: The name of the user who added the request. If the request was added by someone outside of Workfront, the **Entered by** field shows `N/A`.
      You can have multiple filters joined by either **And** or **Or**.
      The request list is filtered automatically, as you add the filter conditions.  
   * Click **Columns** to open the **Fields visibility and order** box, then hide, show, or rearrange the columns in the request list. 
      >[!TIP]
      >
      >You cannot add any more columns. 
      ![Columns editing box in Requests area](assets/columns-editing-box-in-requests-planning-tab.png)
   * Click the **+** icon in the upper-right corner of the request list to open the **Column manager** and add or remove columns in the requests list. 
-->

## Soumettre une demande Planning à partir d&#39;une page de type d&#39;enregistrement

Vous pouvez soumettre une demande lorsque vous ajoutez de nouveaux enregistrements à partir d’une page de type d’enregistrement.

{{step1-to-planning}}

1. Cliquez sur la carte d’un espace de travail, puis sur la carte d’un type d’enregistrement pour lequel vous avez accès à la création d’enregistrements.
1. Depuis n&#39;importe quel affichage de la page de type d&#39;enregistrement, cliquez sur Nouvel enregistrement, puis sur **Soumettre une demande**.

   >[!TIP]
   >
   >Les formulaires de demande doivent être créés et publiés avant que l’option **Envoyer une demande** ne soit ajoutée à la fonctionnalité **Nouvel enregistrement**.

1. Cliquez sur **Continuer**.

1. (Conditionnel) Si le type d&#39;enregistrement comporte plusieurs formulaires de demande, cliquez sur le formulaire de demande à utiliser dans la zone **Nouvelle demande**.

   Le formulaire de demande s’ouvre.
1. Commencer à renseigner toutes les informations dans tous les champs disponibles

   Ou cliquez sur **Remplir le formulaire** pour que AI le remplisse pour vous. Workfront remplit les champs du formulaire en fonction des informations provenant de demandes précédentes.

   >[!TIP]
   >
   >Si votre organisation autorise le **remplissage de formulaire par l’IA** dans la zone des Préférences système, vous pouvez charger les documents sous forme d’invites. L’IA utilise ces documents pour remplir le formulaire. Vous pouvez accepter ou refuser les suggestions de l’IA avant d’envoyer la requête.
   >
   >Pour obtenir des instructions, consultez [Utiliser le remplissage de formulaire optimisé par l’IA pour remplir une demande à l’aide d’invites ou de documents](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).


1. Cliquez sur **Soumettre la demande**.

   La demande a été soumise.

1. (Facultatif) Cliquez sur l’une des options suivantes :

   * **Envoyez une autre demande** pour ouvrir un nouveau formulaire.
   * **Affichez votre demande** pour ouvrir votre nouvelle demande.
   * L’icône **X** dans le coin supérieur droit de la zone pour revenir à la page du type d’enregistrement.

   Si aucune approbation n&#39;est associée à votre demande, un enregistrement a été ajouté au type d&#39;enregistrement que vous avez sélectionné à l&#39;étape 2. <!--accurate??-->


## Envoyez une demande à Workfront Planning à partir d’un lien partagé vers un formulaire de demande

Les informations de cette section s’appliquent uniquement aux personnes qui envoient une demande à partir d’un lien partagé et qui peuvent ne pas disposer d’un compte Workfront.

Les personnes externes ne peuvent pas accéder aux zones internes de Workfront, telles que **Demandes** ou **Accueil**.

1. Accédez au lien partagé avec vous à partir d’un type d’enregistrement Workfront Planning .

1. Mettez à jour les champs disponibles dans le formulaire. Les champs avec un astérisque sont obligatoires.

   >[!TIP]
   >
   >   Si le champ **Objet** est disponible, il ne sera pas visible dans Workfront Planning, une fois la demande soumise.
   >
   >Nous vous recommandons de mettre à jour autant de champs que possible dans votre demande afin de rendre le nouvel enregistrement identifiable lorsqu&#39;il est ajouté au type d&#39;enregistrement dans Workfront Planning.

1. Cliquez sur **Soumettre**.

   Votre formulaire est envoyé et vous obtenez une confirmation.

   Si le formulaire est associé à une approbation, il doit être approuvé avant de créer un enregistrement.

1. (Facultatif) Cliquez sur **Soumettre une autre demande** pour ajouter une autre demande utilisant le même lien partagé.

   * Si le formulaire de demande n’a pas été associé à une approbation, la demande est ajoutée à la liste des Demandes dans la zone des Demandes Workfront et du widget Mes demandes dans l’Accueil, et un nouvel enregistrement est ajouté au type d’enregistrement associé au formulaire. Cette option est disponible uniquement lorsque vous vous connectez à Workfront.

   * Si le formulaire de demande a été associé à une approbation, la demande est ajoutée à la liste des Demandes dans la zone des Demandes Workfront et au widget Mes demandes a le statut En attente de révision. Un nouvel enregistrement n&#39;est ajouté à la page de type d&#39;enregistrement qu&#39;une fois que tous les approbateurs l&#39;ont approuvé. Cette option est disponible uniquement lorsque vous vous connectez à Workfront.

     Pour plus d&#39;informations, voir [Ajouter une approbation à un formulaire de demande](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

     >[!IMPORTANT]
     >
     >Vous pouvez afficher uniquement les requêtes que vous ou une autre personne avez envoyées aux espaces de travail que vous êtes au moins autorisé à afficher. Les administrateurs et administratrices de Workfront peuvent afficher toutes les demandes envoyées à n’importe quel espace de travail du système.

   * Vous recevez une notification in-app et un e-mail vous informant que la demande a été soumise avec succès ou envoyée pour révision.
   * Si le formulaire de demande a été associé à une approbation, les approbateurs reçoivent une notification in-app et par e-mail pour examiner et approuver la demande.

     Une fois la demande approuvée et l&#39;enregistrement créé, les champs Date d&#39;approbation par et Date d&#39;approbation affichent des informations sur l&#39;approbation dans l&#39;enregistrement.

1. (Facultatif) Cliquez sur **Afficher votre demande** pour ouvrir la demande dans Workfront.

   Ou

   Cliquez sur [Envoyer une autre demande](https://pulsar.devtest.workfront-dev.com/intake/6740a1ff44bf3a5600cf4481/request) pour ouvrir le formulaire de demande et ajouter une nouvelle demande.

   La page des détails de la requête s’ouvre.

   ![Demander une page avec un commentaire](assets/new-request-page-with-comment.png)

1. (Facultatif) Saisissez un commentaire dans la zone **Commentaires**.
1. (Conditionnel) Si le formulaire de demande n&#39;est pas associé à une approbation, ou si la demande a été approuvée, cliquez sur le nom de la demande, puis cliquez sur le nom de l&#39;enregistrement dans le champ **Objet créé**.

   La page de l’enregistrement s’ouvre dans Workfront Planning.

   >[!TIP]
   >
   >* Si le nom d&#39;enregistrement n&#39;a pas été ajouté au formulaire de demande, le nom de l&#39;enregistrement dans le champ Enregistrement de la demande s&#39;affiche comme **Sans titre**.
   >
   >* Si le formulaire de demande est associé à une approbation, l&#39;approbation doit être accordée avant que vous puissiez accéder à l&#39;enregistrement à partir de la page de demande.

1. (Facultatif) Cliquez sur le nom du **type d&#39;objet**.

   La page de type d’enregistrement s’ouvre dans Workfront Planning.

## Création d’une demande en copiant une demande existante

Vous pouvez copier une demande dans la liste des demandes de Workfront, puis modifier les détails et l’envoyer en tant que nouvelle demande.

Cette option est disponible uniquement dans la nouvelle expérience de demande.

La copie d’une demande Planning existante et son envoi en tant que nouvelle sont similaires à la copie d’une demande Workfront existante.

Pour plus d’informations, voir [Copier et soumettre des demandes](/help/quicksilver/manage-work/requests/create-requests/copy-and-submit-requests.md).

## Créer des brouillons et des demandes à partir de brouillons existants

Vous pouvez créer un brouillon d’une demande, puis revenir au brouillon et l’envoyer ultérieurement en tant que demande.

Cette option est disponible uniquement dans la nouvelle expérience de demande. La création de brouillons et de demandes à partir de brouillons existants dans Workfront Planning est identique à leur création à partir d’Adobe Workfront.

Pour plus d’informations, consultez la section [Créer des demandes à partir de brouillons](/help/quicksilver/manage-work/requests/create-requests/create-requests-from-drafts.md).

## Supprimer les brouillons ou les demandes envoyées

Vous pouvez supprimer des demandes envoyées ou leurs brouillons lorsque vous utilisez la nouvelle expérience de demandes.

Lorsque vous supprimez une demande Planning, les événements suivants se produisent :

* La requête ne peut pas être récupérée.
* L’enregistrement créé à partir de la demande n’est pas supprimé.
* Les brouillons supprimés ne peuvent pas être récupérés. Aucun enregistrement n&#39;est associé aux brouillons.

La suppression de demandes Planning d’une liste est similaire à la suppression de demandes Workfront.

Pour plus d&#39;informations, voir [Supprimer une demande soumise ou un brouillon de demande](/help/quicksilver/manage-work/requests/create-requests/delete-request-draft.md).

Pour supprimer une demande Planning après l&#39;ouverture de la demande :

1. Ouvrez une demande Planning en cliquant sur son nom dans la liste des demandes.
1. Cliquez sur l’icône **Plus** ![Menu Plus](assets/more-menu.png) à droite du nom de la requête, puis cliquez sur **Supprimer**.
1. Cliquez sur **Supprimer** dans la zone **Supprimer définitivement** pour confirmer.

   La demande est supprimée et ne peut pas être récupérée.







