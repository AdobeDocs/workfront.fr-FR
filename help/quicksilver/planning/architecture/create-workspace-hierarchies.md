---
title: Création de hiérarchies Workspace
description: En tant que gestionnaire d'espace de travail, vous pouvez créer plusieurs hiérarchies d'espaces de travail entre les types d'enregistrements dans Adobe Workfront Planning. Après avoir connecté des types d’enregistrements dans un espace de travail et créé une hiérarchie, les types d’enregistrements sont connectés les uns aux autres, un type d’enregistrement étant désigné comme parent et jusqu’à 3 autres types d’enregistrements étant configurés comme enfants.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 2f83c427-4439-499d-a0b2-fc8630552cae
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/SrMrI5ZjxxF1E40TcOgwNjTwWUMpQ3EeXREFjDmr45E'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '973'
ht-degree: 5%
---
# Créer des hiérarchies d’espace de travail

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>    

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

En tant que gestionnaire d&#39;espace de travail, vous pouvez créer plusieurs hiérarchies d&#39;espaces de travail entre les types d&#39;enregistrements dans Adobe Workfront Planning.

Une fois les types d’enregistrements connectés dans un espace de travail, vous pouvez créer une hiérarchie qui organise ces connexions.

Les hiérarchies organisent les types d&#39;enregistrements et d&#39;objets en relations parent-enfant et peuvent contenir jusqu&#39;à 4 types d&#39;objets chacun. Vous pouvez créer jusqu’à 5 hiérarchies dans un espace de travail.

S’il n’existe pas encore de connexion entre deux types d’enregistrements, elle peut être créée lorsque vous configurez la hiérarchie. Une fois définie, la hiérarchie établit un chemin d’accès structuré entre les types d’enregistrements associés dans l’espace de travail.

Les hiérarchies génèrent des chemins de navigation <!--<span class="preview"> and hierarchy maps </span>--> pour leurs enregistrements respectifs qui s’affichent dans leurs en-têtes. Ainsi, les utilisateurs savent où ils se trouvent dans la hiérarchie à n’importe quelle étape de leur workflow.

Pour obtenir des informations générales sur les hiérarchies et les chemins de navigation, consultez [Présentation des hiérarchies et des chemins de navigation](/help/quicksilver/planning/architecture/hierarchy-and-breadcrumb-overview.md).

<!--
<div class="preview">

For information about record hierarchies, see [Manage the record page layout](/help/quicksilver/planning/records/manage-the-record-page.md). 

</div>
-->

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès afin d’effectuer les étapes de cet article :  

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
<ul> 
<li><p>Tout Workfront ou workflow avec un package Planning</p></li>
Ou
<li><p>Tout package Planning lorsqu’il est acheté en tant que produit autonome</p></li></ul>
   </td> </tr>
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
   <td> <p>Vous devez ajouter un workflow et un type de licence Planning au niveau d'accès lorsque vous disposez à la fois d'un workflow et d'un package Planning</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Autorisations d’objet</p></td> 
   <td>   <p>Gérer les autorisations d’un espace de travail</p>  
   <p>L’administration système a accès à tous les espaces de travail, y compris ceux qu’elle n’a pas créés.</p>  </td> 
  </tr>  
</tbody> 
</table>

Pour plus d’informations sur les exigences d’accès à Workfront, consultez [Exigences d’accès dans la documentation de Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Créer une hiérarchie d’espace de travail

{#step1-to-planning}

1. Cliquez sur une carte d’espace de travail.
1. Cliquez sur le menu **Plus** ![Plus](assets/more-menu.png) à droite du nom de l’espace de travail, puis cliquez sur **Paramètres**.
La section **Hiérarchies** s’ouvre par défaut.
1. Cliquez sur **Nouvelle hiérarchie** dans le coin supérieur droit de la page **Hiérarchies**.
1. Cliquez sur **Ajouter un objet** et sélectionnez un type d&#39;objet dans le menu déroulant. Il s&#39;agira du premier type d&#39;objet de votre hiérarchie. <!--logged bug to correct to "Add object type"-->

   Le premier type d&#39;objet ne peut être qu&#39;un type d&#39;enregistrement Planning.

   Les projets Workfront ne peuvent pas être sélectionnés en tant que parents d&#39;autres types d&#39;objets dans une hiérarchie.

1. Cliquez sur **Ajouter un objet** pour ajouter un second type d&#39;objet qui est le premier enfant de votre hiérarchie, puis sélectionnez un autre type d&#39;objet dans le menu déroulant.
Chaque type d&#39;objet supplémentaire devient l&#39;enfant des types d&#39;objet précédents.

   ![Nouvelle zone de hiérarchie sans champ sélectionné](assets/new-hierarchy-modal-without-connecte-fielf-selected.png)

1. Cliquez sur **Champ connecté Select** pour indiquer quel champ connecte les deux objets.
1. (Conditionnel) S’il existe plusieurs champs de connexion, sélectionnez-en un dans la liste,

   Ou

   Cliquez sur **Ajouter une nouvelle connexion** pour ajouter un nouveau champ de connexion.

   Cela crée un champ de connexion à partir du type d’enregistrement que vous utilisez en tant que parent et un champ de connexion correspondant à celui-ci à partir du type d’enregistrement que vous utilisez en tant qu’enfant.

   Si vous créez une connexion à des projets Workfront, aucun champ n’est créé pour le projet.

1. (Conditionnel) Si aucun champ connecté n’est disponible, cliquez sur **Créer une connexion** et ajouter une nouvelle connexion, puis cliquez sur **Enregistrer**.

1. (Conditionnel) Si vous ajoutez une nouvelle connexion, procédez comme suit :

   1. Ajoutez un nom pour votre champ connecté dans la zone **Nom**.
   1. Select avec les types de connexion suivants :

      * **Plusieurs à plusieurs**
      * **Un à plusieurs**
      * **Plusieurs à un**
      * **Un à un**

   1. Select l’un des types d’apparences d’enregistrement suivants :

      * **Nom et image**
      * **Nom**
      * **Image**

      Pour plus d’informations, voir [Connecter les types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).

   1. Cliquer sur **Enregistrer**.

1. (Conditionnel) Si l’option **Créer le champ correspondant sur le type d’enregistrement lié** n’a pas été sélectionnée lors de la création du champ connecté, vous obtenez une erreur et devez d’abord effectuer les opérations suivantes : <!--check back on these steps; this is supposed to be seamless, but now you have to abandon creating a hierarchy to do this-->

   1. Cliquez sur **Annuler** dans la zone **Nouvelle hiérarchie**.
   1. Cliquez sur la flèche vers l’arrière à gauche du nom de l’espace de travail, puis cliquez sur la carte du type d’enregistrement que vous souhaitez choisir comme parent.
   1. Ouvrez la vue Tableau du type d&#39;enregistrement que vous avez sélectionné à l&#39;étape ci-dessus, puis accédez au champ de connexion avec le type d&#39;objet que vous souhaitez utiliser comme enfant, survolez l&#39;en-tête de colonne et cliquez sur le champ **Modifier**.
   1. Activez le paramètre **Créer le champ correspondant sur le type d’enregistrement lié**, puis cliquez sur **Enregistrer**.
   1. Revenez à la zone **Paramètres** de l’espace de travail et cliquez de nouveau sur **Nouvelle hiérarchie**, puis suivez les étapes pour créer une hiérarchie.

1. (Facultatif) Continuez à ajouter jusqu’à 4 types d’objets à vos hiérarchies en suivant les étapes ci-dessus. Vous pouvez d’abord ajouter tous vos types d’objets, puis ajouter les champs de connexion entre eux.
1. (Facultatif) Cliquez sur l’icône **Supprimer** ![Icône Supprimer](assets/minus-icon.png) pour supprimer une connexion.
1. Cliquez sur **Enregistrer** pour enregistrer votre hiérarchie.

   >[!TIP]
   >
   >Le bouton **Enregistrer** est grisé si tous les champs connectés ne sont pas en place.

   Les événements suivants se produisent :

   * La hiérarchie est ajoutée à la section **Hiérarchies** de l’espace de travail.
   * Les enregistrements qui renseignent les champs de connexion affichent toutes les connexions dans leurs chemins de navigation, lorsque vous accédez à la page d&#39;un enregistrement.

   <!--
   <div class="preview">

   * The hierarchy map is created for the record's Connections page. For information, see [Manage the record page layout](/help/quicksilver/planning/records/manage-the-record-page.md).
   
   </div>
   -->

   >[!NOTE]
   >
   >Vous pouvez connecter un enregistrement d&#39;un type d&#39;enregistrement enfant à un maximum de 10 enregistrements d&#39;un type d&#39;enregistrement parent.
   >
   >Pour plus d&#39;informations, consultez [Présentation de la hiérarchie et du chemin de navigation](/help/quicksilver/planning/architecture/hierarchy-and-breadcrumb-overview.md).

1. (Facultatif) Passez la souris sur une hiérarchie, puis cliquez sur le menu **Plus**.

   ![Menu Hiérarchie plus développé](assets/hierarchy-more-menu-expanded.png)

1. Cliquez sur l’une des options suivantes :

   * **Modifier** : ouvre la boîte **Modifier la hiérarchie** dans laquelle vous pouvez apporter des modifications.
   * **Supprimer** : cette opération supprime définitivement la hiérarchie. Les hiérarchies supprimées ne peuvent pas être récupérées. Les champs de connexion ne sont pas supprimés.

1. (Facultatif) Cliquez sur le nom du dernier type d’enregistrement de votre hiérarchie, puis sur le nom d’un enregistrement de la vue de ce type d’enregistrement. Cette action ouvre la page des détails de l’enregistrement. Recherchez la hiérarchie que vous avez créée dans le chemin de navigation d&#39;un enregistrement en haut de la page de l&#39;enregistrement.

   Pour plus d&#39;informations, voir [Gérer la mise en page de la page d&#39;enregistrement](/help/quicksilver/planning/records/manage-the-record-page.md).





