---
title: Définir les autorisations par défaut pour les enregistrements
description: Vous pouvez définir des autorisations par défaut pour les enregistrements lorsque vous modifiez le type d’enregistrement ou les paramètres de l’espace de travail. Vous pouvez accorder des autorisations d’ouverture ou restreintes à tous les enregistrements qui seront ajoutés pour un type d’enregistrement.
feature: Workfront Planning
role: User
author: Alina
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
source-git-commit: 7f8e35111021c1bddf42537607f83b39f6f2c28c
workflow-type: tm+mt
source-wordcount: '973'
ht-degree: 5%
---

# Définition des autorisations par défaut pour les enregistrements

<span class="preview">Les informations mises en surbrillance sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>\
<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}


Vous pouvez définir des autorisations par défaut pour les enregistrements lorsque vous modifiez le type d’enregistrement ou les paramètres de l’espace de travail.

Vous pouvez accorder des autorisations d’ouverture ou restreintes à tous les enregistrements qui seront ajoutés pour un type d’enregistrement.


## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article. 

<!--
at GA, check that the Workfront plans article linked below has Planning info
-->

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr>

<tr> 
   <td role="rowheader"><p>Package Adobe Workfront</p></td> 
   <td> 
<p>Tout Workfront ou workflow avec un package Planning</p> 
Ou
<p>Tout package de produit autonome Workfront Planning</p> 
 </tr>

<tr> 
   <td role="rowheader"><p>Licence Adobe Workfront</p></td> 
   <td><p>Tous</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licence Adobe Planning</p></td> 
   <td><p>Tous</p> 
   <p><b>NOTE</b></p>
   <p>Seules les personnes disposant d'une licence Planning Standard peuvent se voir accorder des autorisations de gestion des enregistrements. Toutes les autres licences ne peuvent avoir que des autorisations d’affichage et l’option Gérer est grisée pour celles-ci.</p>
  </td> 
  </tr> 
<td role="rowheader"><p>Configuration du niveau d’accès</p></td> 
   <td> <p>Vous devez ajouter un workflow et un type de licence Planning au niveau d'accès lorsque vous disposez à la fois d'un workflow et d'un package Planning</p>   
</td>   
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Autorisations d’objet</p></td> 
   <td>  <p>Gestion des autorisations relatives à un espace de travail et à un type d’enregistrement</p>  
   <p><b>IMPORTANT</b></p>
   <p>Seuls les utilisateurs disposant d’autorisations de niveau Gérer pour un espace de travail peuvent partager un enregistrement</p></td> 
  </tr>
</tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Considérations relatives à la définition des autorisations d’enregistrement par défaut

Tenez compte des points suivants lors de la configuration des autorisations d’enregistrement par défaut :

* Une seule règle d’autorisation par défaut peut être active par type d’enregistrement à la fois.
* La modification de la règle affecte uniquement les enregistrements créés après la modification. Les enregistrements existants conservent leurs autorisations actuelles.
* Les administrateurs système et les responsables d’espace de travail conservent toujours un accès de niveau Gérer à chaque enregistrement, quelle que soit la règle.
* Une fois un enregistrement créé, ses autorisations peuvent être modifiées indépendamment dans sa boîte de dialogue de partage sans affecter la règle par défaut.
* Pour les types d’enregistrements globaux, chaque espace de travail (principal et secondaire) peut configurer sa propre règle par défaut, et les nouveaux enregistrements adoptent la règle de l’espace de travail dans lequel ils sont créés.

## Configuration des autorisations d’enregistrement par défaut pour un espace de travail

>[!IMPORTANT]
>
><span class="preview">Il n&#39;est plus possible de configurer les autorisations d&#39;enregistrement par défaut pour un espace de travail dans l&#39;environnement Aperçu.</span>


1. Accédez à un espace de travail > menu **Plus** ![Menu supplémentaire](assets/more-menu.png) > **Paramètres** > **Types d’enregistrements**.

   ![Zone des paramètres des types d’enregistrements Workspace](assets/workspace-record-types-settings-area.png)

1. (Facultatif) Cliquez dans la cellule d’un **type d’enregistrement** pour modifier les noms des types d’enregistrement.

1. Dans la colonne **Nouvelle autorisation d&#39;enregistrement par défaut**, cliquez sur la cellule du type d&#39;enregistrement dont vous souhaitez mettre à jour les autorisations.

1. Choisissez l’une des options suivantes :

   * **Ouvrir** : tous les contributeurs de Workspace peuvent gérer l’enregistrement nouvellement créé. Il s’agit du comportement par défaut actuel pour tous les types d’enregistrements existants et nouveaux.
   * **Restreint** : seul le créateur de l’enregistrement et toute personne que vous ajoutez explicitement peuvent modifier les enregistrements nouvellement créés. Tous les autres utilisateurs bénéficient d’un accès en lecture seule.

1. (Conditionnel) Si vous modifiez les autorisations par défaut de **Restreint** en **Ouvrir**, cliquez sur **Basculer** dans la zone **Basculer sur Ouvrir** pour confirmer votre choix.
1. (Sous condition) Si vous avez sélectionné **Restreint**, ajoutez des éditeurs supplémentaires dans la colonne **Qui peut modifier les enregistrements**. Vous pouvez ajouter des utilisateurs, des groupes, des équipes, des rôles ou des sociétés.

   >[!NOTE]
   >
   >* Le créateur d’enregistrement est toujours inclus et ne peut pas être supprimé.
   >* Vous pouvez uniquement sélectionner des entités qui disposent déjà d’autorisations de niveau Contribuer ou Gérer pour le type d’enregistrement.

   Les modifications sont enregistrées automatiquement. Une fois enregistrée, la règle prend effet immédiatement et s’applique automatiquement à tous les enregistrements créés pour ce type d’enregistrement.

## Configuration des autorisations d’enregistrement par défaut pour un type d’enregistrement

La configuration des autorisations d&#39;enregistrement par défaut pour un type d&#39;enregistrement varie en fonction de l&#39;environnement utilisé pour accéder aux enregistrements.

### Configuration des autorisations d’enregistrement par défaut pour un type d’enregistrement en production

1. Accédez à un type d’enregistrement > menu **Plus** ![Menu supplémentaire](assets/more-menu.png) > **Paramètres** > **Paramètres d’enregistrement**.

   ![Onglet Paramètres d’enregistrement dans la zone Paramètres de type d’enregistrement](assets/record-settings-tab-in-record-type-settings-area.png)

1. Dans le champ **Type d&#39;autorisation d&#39;enregistrement**, cliquez sur l&#39;une des options suivantes :

   * **Ouvrir** : tous les contributeurs de Workspace peuvent gérer l’enregistrement nouvellement créé. Il s’agit du comportement par défaut actuel pour tous les types d’enregistrements existants et nouveaux.
   * **Restreint** : seul le créateur de l’enregistrement et toute personne que vous ajoutez explicitement peuvent modifier les enregistrements nouvellement créés. Tous les autres utilisateurs bénéficient d’un accès en lecture seule.
1. (Conditionnel) Si vous modifiez les autorisations par défaut de **Restreint** en **Ouvrir**, cliquez sur **Basculer** dans la zone **Basculer sur Ouvrir** pour confirmer votre choix.
1. (Conditionnel) Si vous avez sélectionné **Restreint**, ajoutez des éditeurs supplémentaires dans le champ **Qui peut modifier les enregistrements**. Vous pouvez ajouter des utilisateurs, des groupes, des équipes, des rôles ou des sociétés.

   >[!NOTE]
   >
   >* Le créateur d’enregistrement est toujours inclus et ne peut pas être supprimé.
   >* Vous pouvez uniquement sélectionner des entités qui disposent déjà d’autorisations de niveau Contribuer ou Gérer pour le type d’enregistrement.

   Les modifications sont enregistrées automatiquement. Une fois enregistrée, la règle prend effet immédiatement et s’applique automatiquement à tous les enregistrements créés pour ce type d’enregistrement.


<div class="preview">

### Configuration des autorisations d’enregistrement par défaut pour un type d’enregistrement dans l’aperçu

1. Accédez à un type d’enregistrement > menu **Plus** ![Menu supplémentaire](assets/more-menu.png) > **Paramètres** > **Paramètres d’enregistrement**.

   ![Onglet Paramètres d’enregistrement dans la zone Paramètres de type d’enregistrement](assets/record-settings-tab-in-record-type-settings-area-with-only-invited-drop-down.png)
1. Select **Tous les utilisateurs autorisés à accéder au type d&#39;enregistrement peuvent afficher** dans le menu déroulant des autorisations afin de permettre à tous les utilisateurs d&#39;afficher tous les enregistrements de ce type d&#39;enregistrement.
1. (Facultatif) Désélectionnez le paramètre **Désactivé** pour **les autorisations héritées** à partir du type d’enregistrement. Aucun utilisateur n’héritera des autorisations du type d’enregistrement lorsque ce dernier est désélectionné.

   Les créateurs d’enregistrements disposent toujours des autorisations pour gérer leurs enregistrements.

1. Dans le menu déroulant des autorisations, sélectionnez **Seules les personnes invitées peuvent accéder à**, puis ajoutez des utilisateurs, des groupes, des équipes, des rôles ou des sociétés dans le champ **Personnes Select**.
1. Ajustez les autorisations pour chaque entité que vous avez ajoutée.

   >[!NOTE]
   >
   >Le créateur d’enregistrement est toujours inclus et ne peut pas être supprimé.

   Les modifications sont enregistrées automatiquement. Une fois enregistrée, la règle prend effet immédiatement et s’applique automatiquement à tous les enregistrements créés pour ce type d’enregistrement.

</div>
