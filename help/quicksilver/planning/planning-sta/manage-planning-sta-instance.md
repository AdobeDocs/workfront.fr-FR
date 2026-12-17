---
title: Gestion de votre instance d’Adobe Workfront Planning en tant que produit autonome
description: Cet article décrit comment gérer les préférences et les informations de votre client pour Adobe Workfront Planning lorsque votre entreprise a acheté est en tant que produit autonome.
author: Alina
feature: Workfront Planning
recommendations: noDisplay, noCatalog
role: User, Admin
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
source-wordcount: '731'
ht-degree: 6%
---

# Gérer votre instance d’Adobe Workfront Planning en tant que produit autonome

<!--

Add to this article the  "Administrator experience" section in this document, after Lilit proof it: https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B0EC828A2-7D86-42B5-B262-C79017BCF02A%7D&file=Without%20pricing_WFP_Standalone_Documentation.docx&action=default&mobileredirect=true

-->

>[!IMPORTANT]
>
>Les informations de cet article font référence à Adobe Workfront Planning, lorsqu’il est acheté en tant que produit autonome. Reportez-vous à cet article lorsque votre société a acheté un package Adobe Workfront Planning uniquement sans acheter de package Workfront Workflow.
>
>Pour plus d&#39;informations sur Adobe Workfront Planning lorsqu&#39;il est acheté avec un package Workfront, consultez [Prise en main d&#39;Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).

<span class="preview">Les informations mises en surbrillance sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

En tant qu’administrateur ou administratrice Workfront Planning, vous pouvez gérer votre instance Adobe Workfront Planning.

En plus de vous connecter en tant qu’autres utilisateurs, vous pouvez configurer les paramètres suivants pour Workfront Planning :

* [Trimestres personnalisés ou <span class="preview">Dates et événements</span>](#configure-dates-and-events)

<!--
<div class="preview">

* Access Levels

</div>
-->

* [Infos client](#configure-customer-info)
* [Préférences](#configure-your-systems-preferences)
* Équipes

  Pour plus d&#39;informations, consultez [Gérer les équipes dans Adobe Workfront Planning en tant que produit autonome](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md).
* Utilisateurs et utilisatrices

  Pour plus d&#39;informations, voir [Gérer les utilisateurs dans Adobe Workfront Planning en tant que produit autonome](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md).

La configuration de Workfront Planning en tant que produit autonome est similaire à la configuration de certains paramètres dans Adobe Workfront. Cependant, il existe des limitations quant aux informations disponibles dans Workfront Planning.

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

## Se connecter sous une autre identité

En tant qu&#39;administrateur Planning, vous pouvez vous connecter en tant qu&#39;utilisateur différent afin de résoudre les problèmes qui se posent à lui. La connexion en tant qu’autre utilisateur dans Workfront Planning est similaire à la connexion en tant qu’autre utilisateur dans Workfront.

Pour vous connecter en tant qu’autre utilisateur :

1. Connectez-vous en tant qu’administrateur système dans Workfront Planning.
1. Cliquez sur l&#39;icône **Menu principal** ![Menu principal](assets/main-menu-shell.png).
1. Cliquez Sur **Connexion En Tant Que**.

Pour plus d’informations, voir [Se connecter en tant qu’un autre utilisateur ou qu’une autre utilisatrice](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/log-in-as-another-user.md).


## Configurer des dates et des événements

Vous pouvez configurer des trimestres, semaines, jours fériés et événements personnalisés personnalisés personnalisés pour votre système. <span class="preview">Ils sont ensuite disponibles dans les vues chronologiques des enregistrements. </span>

Pour configurer des trimestres, semaines, jours fériés et événements personnalisés :

1. Connectez-vous en tant qu’administrateur système dans Workfront Planning.
1. Cliquez sur l&#39;icône **Menu principal** ![Menu principal](assets/main-menu-shell.png).
1. Cliquez sur **Dates et événements**, puis choisissez l’une des options suivantes :

   * **Trimestres personnalisés** : vous pouvez créer des trimestres personnalisés si les trimestres de votre organisation sont basés sur des critères spécifiques autres que les dates du calendrier (comme les jours ouvrables ou les jours ouvrables).

     Vous pouvez configurer jusqu’à 100 trimestres pour votre instance Workfront Planning. Vous pouvez utiliser ces trimestres personnalisés dans la vue chronologique.

     La configuration des trimestres personnalisés dans Workfront Planning est similaire à la configuration des trimestres personnalisés dans Workfront.

   <div class="preview">

   * **Jours fériés régionaux** : vous pouvez ajouter des jours fériés au calendrier de votre entreprise.
   * **Événements personnalisés** : vous pouvez ajouter à votre organisation des événements uniques susceptibles d’avoir un impact sur la disponibilité de l’équipe.

     Pour plus d&#39;informations, voir [Configurer des trimestres personnalisés pour Adobe Workfront Planning](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md).

   </div>

<!--
<div class="preview">

## Access Levels

<span class="preview">As a Planning administrator, you can control what users can see and do in the product. From the Access levels area in Setup, you can create, configure, and assign access levels to users. Planning as a standalone product includes a default Planning Standard license type. Access levels are available to all existing and new Planning customers.</span>

To configure access levels: 

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **Access Levels**. 

1. Select the access level you want to copy and customize, then click **Copy**.

   Or

   If you are editing an existing access level, select the access level by clicking the box at the left of that access level, then click **Edit**.

1. In the box that displays, update the following to configure the custom access level:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Name</td> 
      <td> <p>Type a name for your access level. </p> <p>If you just copied an access level to create a new one, the default name is Access Level Name (Copy), where Access Level Name is the access level you copied.</p> <p><strong>Tip</strong>: We recommend that you include the original name of the access level in the name of the copy. For example, at ACME company, a copy of the Standard access level might be named ACME Standard.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Description </td> 
      <td>Type a description for the access level. It's helpful to list here what an user with this access level will be able to access.</td> 
     </tr> 
   
    </tbody> 
   </table>

1. Select any of the following: 


   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     
     <tr> 
      <td role="rowheader">View only updates in which they have been included in the conversation</td> 
      <td> Enables users to see only comments where their name or the name of their team has been included. <p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Never allow users to delete comments </td> 
      <td> Prevents users from deleting the comments they make on items.  <p><b>NOTE</b>:</p> <p>No one can delete the comments of other users.</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">Disable Ideation space</td> 
      <td>
      <p>Select this setting to allow users to access Ideation space.</p> 
      <p>This is selected by default.</p>
      <p>For more information, see <a href="/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md" class="MCXref xref">Get started with Ideation space for Adobe Workfront Planning </a>.</p>
      <p>This is selected by default.</p>
      </td> 
     </tr>
     <tr>
      <td role="rowheader">Disable the CX Coworker panel in Workfront</td> 
      <td>
      <p>Select this setting to allow users to access the Coworker panel.</p> 
      <p>For more information, see <a href="/help/quicksilver/ai-in-workfront/coworker-in-workfront/use-coworker-in-workfront.md" class="MCXref xref">Use CX Enterprise Coworker in Workfront</a>.</p>
      <p><b>NOTE:</b></p>
      <p>Not all customers have access to Coworker.</p>
      </td> 
     </tr>
      
     
    
    </tbody> 
   </table>

  
1. Click **Save**.

   After the access level is created, you can assign it to a user (unless it is a System Administrator access level). 
   
   For more information, see [Edit a user's profile](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md). 
   
   For information about how an Adobe administrator assigns a System Administrator access level to a users, see the section [Create system administrators in Workfront with the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md#create-system-administrators-in-workfront-with-the-adobe-admin-console). in the article Manage users in the Adobe Admin Console.

</div>

-->

## Configurer les informations sur le client

Dans le cadre de la configuration de votre produit Adobe Workfront Planning, vous pouvez gérer les détails de votre organisation dans la section Informations sur le client de la configuration.

La configuration de la section Informations du client dans Workfront Planning est similaire à sa configuration dans Workfront.

1. Connectez-vous en tant qu’administrateur système dans Workfront Planning.
1. Cliquez sur l&#39;icône **Menu principal** ![Menu principal](assets/main-menu-shell.png).
1. Cliquez sur **Système**, puis sur **Informations sur le client**.

   Pour plus d’informations, voir [Configurer les informations de base pour votre système](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md).


## Configuration des préférences du système

En tant qu&#39;administrateur de Planning, vous pouvez configurer des préférences pour votre système de planification Workfront.

Les modifications apportées à la zone Préférences système de la Configuration ont un impact sur tous les utilisateurs de votre système et sur leur expérience dans Workfront Planning.

Nous vous recommandons de configurer vos préférences système au cours de la planification Workfront en tant qu’implémentation de produit autonome et de ne les revoir qu’occasionnellement par la suite.

La configuration des préférences système de Workfront Planning est similaire à leur configuration dans Workfront.

1. Connectez-vous en tant qu’administrateur système dans Workfront Planning.
1. Cliquez sur l&#39;icône **Menu principal** ![Menu principal](assets/main-menu-shell.png).
1. Cliquez sur **Système**, puis sur **Préférences**.

   Pour plus d&#39;informations, voir [Configurer les préférences système](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

