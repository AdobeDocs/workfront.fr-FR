---
title: Gestion des utilisateurs dans Adobe Workfront Planning en tant que produit autonome
description: Cet article décrit comment gérer les utilisateurs et les équipes dans Adobe Workfront Planning lorsque Planning est acheté en tant que produit autonome.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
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
source-wordcount: '850'
ht-degree: 1%
---

# Gestion des utilisateurs dans Adobe Workfront Planning en tant que produit autonome

>[!IMPORTANT]
>
>Les informations de cet article font référence à Adobe Workfront Planning, lorsqu’il est acheté en tant que produit autonome. Reportez-vous à cet article lorsque votre société a acheté un package Adobe Workfront Planning uniquement sans acheter de package Workfront Workflow.
>
>Pour plus d&#39;informations sur Adobe Workfront Planning lorsqu&#39;il est acheté avec un package Workfront, consultez [Prise en main d&#39;Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
>

Vous pouvez gérer les utilisateurs dans Adobe Workfront Planning en tant que produit autonome de la même manière que vous les gérez dans Adobe Workfront.

Les niveaux d’accès que vous pouvez attribuer aux utilisateurs dans Workfront Planning présentent certaines limites.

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
   <td role="rowheader"><p>Package Adobe Workfront Planning</p></td> 
   <td> 
<p>Tout Workfront Planning sous forme de package autonome</p>

</td> </tr>
  <tr> 
   <td role="rowheader"><p>Licence Adobe Workfront</p></td> 
   <td><p>Administrateur ou administratrice de planification</p>
   </td> 
  </tr>

</tbody> 
</table>

Pour plus d&#39;informations sur l&#39;accès nécessaire pour Workfront en tant que package autonome, consultez [Accès nécessaire pour Adobe Workfront Planning en tant que produit autonome](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md).
+++    

## Niveaux d&#39;accès dans Adobe Workfront Planning

Vous pouvez attribuer les niveaux d’accès suivants aux utilisateurs dans Workfront Planning lors de l’achat en tant que produit autonome :

* Administrateur ou administratrice de planification
* Norme de planification

Pour plus d&#39;informations sur les fonctionnalités incluses dans chaque accès, voir [Accès nécessaire pour Adobe Workfront Planning en tant que produit autonome](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md).

Tenez compte des points suivants lorsque vous utilisez des niveaux d’accès dans Workfront Planning en tant que produit autonome :

<!--* In the Production environment: modify indent here*******-->

* Vous ne pouvez pas créer ni modifier des niveaux d&#39;accès dans Workfront Planning. Ils sont préconfigurés.

* Une fois que vous avez ajouté un utilisateur à Adobe Admin Console, il est automatiquement affecté à ce niveau d&#39;accès dans Workfront Planning et son niveau d&#39;accès ne peut pas être modifié dans Planning. Lorsque vous ajoutez un utilisateur au Adobe Admin Console en tant qu&#39;administrateur, il est automatiquement affecté en tant qu&#39;administrateur système dans Planning.
* Vous pouvez uniquement attribuer un niveau d&#39;accès Planning Standard aux utilisateurs dans Planning, après les avoir ajoutés à Admin Console. Il s’agit du seul niveau d’accès que vous pouvez affecter manuellement à un utilisateur.

<!--
<div class="preview">

* In the Preview environment:

    * You can configure and assign custom access levels in Workfront Planning. 

    * After you add a user to the Adobe Admin Console, you can assign them a custom access level in Planning. 
    * You can only assign a Planning Standard license to an access level in Planning. This is the only license available to assign to an access level in Planning when purchased as a standalone product. 

        For information, see [Manage your instance of Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/manage-planning-sta-instance.md). 

</div>
-->

## Gestion des utilisateurs dans Workfront Planning en tant que produit autonome

1. En tant qu&#39;administrateur de Planning, effectuez l&#39;une des opérations suivantes :

   * Si vous êtes un nouveau client Workfront Planning, vous recevez un e-mail d’Adobe Workfront vous informant que vous disposez désormais d’un compte dans Adobe Workfront. Utilisez le lien contenu dans l’e-mail pour vous connecter à Admin Console.

   * Si vous êtes déjà administrateur Workfront Planning et que vous souhaitez en ajouter d’autres à votre compte, connectez-vous à Admin Console.

   Pour plus d&#39;informations, voir [Gérer les utilisateurs dans le Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).

1. Dans Admin Console, commencez à ajouter des utilisateurs dans l’un des onglets suivants :

   * **Administrateurs** : les utilisateurs sont automatiquement créés en tant qu&#39;utilisateurs administrateurs de Planning dans Planning.
   * **Utilisateurs** : vous devez attribuer un niveau d&#39;accès dans Workfront Planning.

1. (Conditionnel) Connectez-vous à Workfront à partir de l’Accueil Adobe CX Enterprise.

   Workfront Planning s’ouvre.
1. Cliquez Sur **Menu Principal** > **Utilisateurs** > **Nouvel Utilisateur**.

   ![Nouvelle zone Utilisateur dans Planning Stand-alone](assets/new-user-box-planning-sta.png)

1. Dans la zone **Nouvel utilisateur**, mettez à jour les informations suivantes :

   * **Prénom(s)** : même nom que celui que vous avez ajouté à Admin Console.
   * **Nom** : même nom que celui que vous avez ajouté à Admin Console.
   * **Adresse électronique (nom d’utilisateur)** : adresse électronique que vous avez ajoutée à Admin Console.
   * **Utilisateur actif** : pour indiquer que l&#39;utilisateur est actif et peut se connecter à Workfront Planning et être affecté à des enregistrements, activez le paramètre.
   * **Niveau d&#39;accès** : Select Planning Standard pour un utilisateur non administrateur. C&#39;est la seule option.

     >[!TIP]
     >
     >L&#39;ajout d&#39;un utilisateur déjà configuré en tant qu&#39;administrateur dans Admin Console ajoute automatiquement le niveau d&#39;accès Administrateur Planning à l&#39;utilisateur. Ce ne peut pas être modifié.

   * **Équipes** : dans le menu déroulant, sélectionnez les équipes à associer à l’utilisateur. Des équipes doivent être créées avant de pouvoir les affecter aux utilisateurs.

     Pour plus d’informations, voir [Gérer les équipes](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md).

1. Cliquez sur **Télécharger maintenant** pour ajouter une image de profil, puis sur **Enregistrer**.

1. Cliquez sur **Enregistrer** ou **Ajouter une personne et en démarrer une autre** pour enregistrer l’utilisateur et en ajouter un autre.

   Les utilisateurs ajoutés recevront un courrier électronique leur permettant de se connecter à Workfront Planning.
1. (Facultatif) Pour modifier un utilisateur existant, effectuez l’une des opérations suivantes :

   * Pointez sur le nom de l’utilisateur dans la liste, puis cliquez sur le menu **Plus** ![Plus](assets/more-menu.png) > **Modifier l’utilisateur**
   * Select l’utilisateur dans la liste, puis cliquez sur **Modifier l’utilisateur** dans la barre d’outils bleue en bas de la page.
1. (Facultatif) Pour supprimer un utilisateur, effectuez l’une des opérations suivantes :

   * Pointez sur le nom de l’utilisateur dans la liste, puis cliquez sur le menu **Plus** ![Plus](assets/more-menu.png) > **Supprimer l’utilisateur**
   * Select l&#39;équipe dans la liste, puis cliquez sur **Supprimer l&#39;utilisateur** dans la barre d&#39;outils bleue en bas de la page
1. Cliquez sur **Supprimer** pour confirmer.
1. (Facultatif) Pour désactiver un utilisateur, effectuez l’une des opérations suivantes :

   * Pointez sur le nom de l’utilisateur dans la liste, puis cliquez sur le menu **Plus** ![Plus](assets/more-menu.png) > **Désactiver**
   * Select l&#39;équipe dans la liste, puis cliquez sur **Désactiver** dans la barre d&#39;outils bleue en bas de la page
1. Cliquez sur **Désactiver** pour confirmer.

   Pour conserver des enregistrements historiques de votre travail, nous vous recommandons de désactiver les utilisateurs au lieu de les supprimer.

