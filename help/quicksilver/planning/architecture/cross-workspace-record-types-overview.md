---
title: Présentation du type d’enregistrement de l’espace de travail croisé
description: Vous pouvez activer les types d’enregistrements pour qu’ils soient globaux ou connectables. Les types d'enregistrements globaux peuvent être ajoutés à plusieurs espaces de travail à partir d'un espace de travail principal ou central dans Adobe Workfront Planning, tandis que les types d'enregistrements connectables peuvent être connectés à partir d'autres espaces de travail que le leur.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: aeedd871-dcd3-4fb3-bfc5-99db3e7c9296
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/G0zsfMcj1dSM-QN3lPprt8rPSoG1Wli4lWqDzMiG3c4'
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
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: b0fe98167b8547ff05fc964e5d21593560b6e7bd
workflow-type: tm+mt
source-wordcount: '2078'
ht-degree: 3%
---
# Présentation du type d’enregistrement de l’espace de travail croisé

<span class="preview">Les informations mises en surbrillance sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Une fois la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides. </span>

<span class="preview">Pour plus d’informations sur les versions rapides, consultez la section [Activer ou désactiver les versions rapides pour votre entreprise](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md).</span>


{{planning-important-intro}}

Vous pouvez activer les fonctionnalités inter-espaces de travail pour un type d’enregistrement dans Adobe Workfront Planning. Un type d’enregistrement entre espaces de travail peut être référencé ou accessible à partir de plusieurs espaces de travail.

>[!IMPORTANT]
>
>Votre entreprise doit acheter les packages suivants pour pouvoir activer les fonctionnalités inter-espaces de travail pour les types d’enregistrements :
>
>Pour configurer les types d’enregistrements connectables :
>
>
>* Tout package Workfront et tout package Planning
>
>   Ou
>
>* Tout workflow et un package Planning Prime ou Ultimate
>
>Pour configurer les types d’enregistrements globaux :
>
>* Tout package Workfront et un package Planning Plus
>     
>   Ou
>
>* Tout workflow et un package Planning Prime ou Ultimate
>
>Pour plus d’informations sur les composants inclus dans chaque package Workfront Planning, contactez votre représentant de compte Workfront.
>Pour plus d’informations, consultez [Présentation de l’accès à Adobe Workfront Planning](/help/quicksilver/planning/access/access-overview.md).

Vous trouverez ci-dessous des fonctionnalités inter-espaces de travail de types d’enregistrements :

* **Types d’enregistrements globaux** : les utilisateurs peuvent ajouter des types d’enregistrements globaux à d’autres espaces de travail qu’ils gèrent.

* **Types d’enregistrement connectables** : les utilisateurs peuvent se connecter à ce type d’enregistrement à partir d’autres espaces de travail.

Cet article vous donne un aperçu des types d’enregistrements de l’ensemble des espaces de travail. Pour plus d&#39;informations sur la définition des fonctionnalités inter-espaces de travail d&#39;un type d&#39;enregistrement, consultez [Configurer les fonctionnalités inter-espaces de travail pour les types d&#39;enregistrements](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).

## Présentation des types d’enregistrements globaux

Les types d’enregistrements globaux peuvent être ajoutés à plusieurs espaces de travail à partir d’un espace de travail principal ou central dans Workfront Planning.

Lors de l’implémentation de Workfront Planning pour une organisation multi-équipes avec des workflows communs, vous devrez peut-être définir une structure et des métadonnées cohérentes pour les types d’enregistrements clés (tels que les campagnes ou les éléments livrables) qui peuvent être ajoutés aux espaces de travail de chaque équipe pour capturer et gérer leur travail.

Vous pouvez également avoir besoin du travail de chaque équipe pour atteindre un niveau central.

Dans un tel workflow, vous pouvez vous assurer que les équipes capturent leur travail de manière cohérente tout en déverrouillant la visibilité entre les équipes, sans avoir à tout ajouter à un espace de travail ou à tous les membres de l’organisation à chaque espace de travail. Pour ce faire, vous pouvez utiliser des types d’enregistrements globaux.

Pour utiliser des types d’enregistrements globaux, procédez comme suit :

1. Dans un espace de travail que vous gérez, configurez un type d’enregistrement comme étant global.

   Un gestionnaire d’espace de travail peut accorder des autorisations aux utilisateurs disposant d’une licence Standard, ou aux équipes, groupes, rôles et sociétés pour ajouter un type d’enregistrement choisi aux espaces de travail qu’ils gèrent.

   Le type d’enregistrement d’origine existera dans son espace de travail d’origine, mais sera rendu visible dans d’autres espaces de travail.

   Pour plus d&#39;informations, consultez [Configurer les fonctionnalités de l&#39;espace de travail croisé pour les types d&#39;enregistrements](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).
1. Ajoutez un type d’enregistrement à un espace de travail secondaire à partir d’un espace existant qui a été configuré en tant que type d’enregistrement global.

   Le type d’enregistrement existe dans les espaces de travail suivants :

   * Son espace de travail d’origine où il a été désigné comme type d’enregistrement global.
   * Un espace de travail secondaire.

   Pour plus d&#39;informations, voir [Ajouter des types d&#39;enregistrements existants depuis un autre espace de travail](/help/quicksilver/planning/architecture/add-existing-record-types-from-another-workspace.md).

   Les sections suivantes décrivent les points à prendre en compte concernant les types d’enregistrements globaux et leur fonctionnement dans leurs espaces de travail d’origine ou secondaires.

### Considérations sur les types d’enregistrements globaux dans leur espace de travail de Principal d’origine

Le type d’enregistrement configuré pour être global possède les propriétés suivantes :

* Toutes ses informations (aspect, champs d’origine) ne peuvent être modifiées que dans l’espace de travail d’origine.

* Vous pouvez effectuer les actions suivantes sur le type d’enregistrement global à partir de son espace de travail d’origine :

  * Le modifier.

    La modification d’un type d’enregistrement global inclut la modification de son apparence, des fonctionnalités de plusieurs espaces de travail et de tous les champs créés dans l’espace de travail d’origine.
  * Partager

    Le partage d’un type d’enregistrement ajoute des utilisateurs à l’espace de travail et partage également les enregistrements avec ces utilisateurs.
  * Le supprimer.

    Vous ne pouvez supprimer un type d’enregistrement global de son espace de travail d’origine qu’après avoir supprimé toutes les instances de s’il dans tous les espaces de travail secondaires où il a été ajouté.

    Pour plus d’informations, consultez la section [Supprimer des types d’enregistrement](/help/quicksilver/planning/architecture/delete-record-types.md).
  * Rendre connectable depuis d’autres espaces de travail
  * Créer et gérer des formulaires de demande
  * Création et gestion des automatisations
  * Créer et gérer les règles métier

* Les enregistrements suivants s’affichent dans l’espace de travail du Principal d’un type d’enregistrement global :

  * Enregistrements ajoutés à partir du type d’enregistrement global dans l’espace de travail Principal
  * Enregistrements ajoutés à partir des types d’enregistrements globaux dans les espaces de travail secondaires où ils ont été ajoutés

    Les enregistrements que vous ajoutez à partir d’un espace de travail secondaire sont cumulés et affichés dans l’espace de travail principal. Tous les membres de l’espace de travail principal d’origine obtiennent des autorisations d’affichage pour eux et les enregistrements ne leur sont visibles qu’à partir de l’espace de travail de Principal, même s’ils ne disposent pas des autorisations sur l’espace de travail secondaire.
* Les scénarios suivants existent pour le type d’autorisations dont vous disposez sur les enregistrements affichés dans l’espace de travail principal, en fonction de l’endroit d’où ils ont été ajoutés :

  * Vous disposez des mêmes autorisations pour les enregistrements créés dans l’espace de travail du Principal que pour l’espace de travail et pour le type d’enregistrement global d’origine.
  * Vous disposez des mêmes autorisations pour les enregistrements créés dans un espace de travail secondaire que pour l&#39;espace de travail secondaire et pour le type d&#39;enregistrement global dans cet espace.

  <!--
    Removed this as this was too confusing: 
    * When the original global record type is added to multiple secondary workspaces, users gain the following visibility to the records added to the global record types: 
        * Members of the original workspace automatically gain View permissions to all records added from any workspace, even if they are  not members of those workspaces. They can view these records in the following workspaces, only if they are a member of these following workspaces: 
            * The primary workspace
            * The secondary workspace where the records were added. Secondary workspace members can view only records from workspaces where they are a member.
    -->

* Les types d’enregistrement connectés à un type d’enregistrement global seront disponibles pour la connexion à partir des espaces de travail où ce type d’enregistrement est ajouté.

  Par exemple, si vous disposez d’un type d’enregistrement global Campaign ayant une connexion avec un type d’enregistrement Régions et que vous ajoutez le type d’enregistrement Campaign à un espace de travail secondaire, les régions pourront être connectées entre espaces de travail à partir de l’espace de travail secondaire. Les membres secondaires de l’espace de travail peuvent désormais créer des campagnes et les lier à des régions.

* Les champs créés pour un type d’enregistrement global à partir de l’espace de travail d’origine sont visibles de tous les espaces de travail où le type d’enregistrement est ajouté.

  Vous pouvez ajouter jusqu’à 500 champs à un type d’enregistrement dans l’espace de travail principal.

  Vous ne pouvez modifier les paramètres de champ qu’à partir de l’espace de travail d’origine.

  Les paramètres des champs créés dans l’espace de travail d’origine sont en lecture seule dans les espaces de travail secondaires pour tous les membres, quelles que soient leurs autorisations sur l’espace de travail secondaire.

  Les gestionnaires d’espace de travail Secondaire ne peuvent pas modifier les paramètres des champs configurés dans l’espace de travail d’origine. Seuls les gestionnaires d’espace de travail de l’espace de travail d’origine peuvent modifier les paramètres de champ dans l’espace de travail d’origine.

  <span class="preview">Les champs créés pour les types d’enregistrements globaux dans leurs espaces de travail secondaires ne sont pas visibles dans l’espace de travail principal.</span>

### Considérations relatives aux types d’enregistrements globaux dans un espace de travail secondaire

* Les contributeurs Secondaire à l’espace de travail obtiennent l’autorisation Contribuer au type d’enregistrement global dans l’espace de travail de leur équipe. Ils peuvent y ajouter et y gérer des enregistrements à partir de l’espace de travail secondaire.

* Les observateurs de l’espace de travail Secondaire obtiennent l’autorisation d’affichage du type d’enregistrement global dans l’espace de travail de leur équipe. Ils ne peuvent pas y ajouter ni y gérer des enregistrements.

* Les gestionnaires d’espace de travail Secondaire peuvent effectuer les actions supplémentaires suivantes sur le type d’enregistrement ajouté à partir d’un type d’enregistrement global dans un espace de travail secondaire :

  * Supprimez-le.

    La suppression du type d’enregistrement d’un espace de travail secondaire le supprime uniquement de l’espace de travail secondaire. Les enregistrements qui lui ont été ajoutés à partir de l’espace de travail secondaire sont également supprimés de cet espace. Les enregistrements ajoutés dans l’espace secondaire restent dans l’espace de travail principal. Le type d’enregistrement n’est pas supprimé de son espace de travail d’origine ni de tout autre espace de travail secondaire où il a été ajouté.

    Pour plus d’informations, consultez la section [Supprimer des types d’enregistrement](/help/quicksilver/planning/architecture/delete-record-types.md).

  * Partager

    En partageant un type d’enregistrement global dans un espace de travail secondaire, les événements suivants se produisent également :

    * Les utilisateurs sont ajoutés à l’espace de travail avec des autorisations d’affichage.
    * Les utilisateurs reçoivent les mêmes autorisations pour tous les enregistrements du type d’enregistrement global dans l’espace de travail secondaire.
  * Partagez les vues des types d’enregistrements.

    Vous ne pouvez pas partager une vue publiquement à partir d’un type d’enregistrement global dans un espace de travail secondaire. Vous pouvez uniquement partager des vues en interne à partir d’un espace de travail secondaire. Vous pouvez partager une vue en interne et publiquement pour un type d’enregistrement global dans son espace de travail d’origine.

    Pour plus d&#39;informations, voir [Partager des vues](/help/quicksilver/planning/access/share-views.md).

  <div class="preview">

  * Créer et gérer les règles métier

    Les règles métier ajoutées à un type d’enregistrement dans l’espace de travail secondaire s’appliquent uniquement aux enregistrements de cet espace de travail.

  </div>

  <div class="preview">

  * Ajouter de nouveaux champs

    Les champs existent uniquement dans l’espace de travail secondaire et ne sont visibles dans aucun autre espace de travail.

    Vous pouvez ajouter jusqu’à 100 champs locaux à un type d’enregistrement dans l’espace de travail secondaire.

    Une vue partagée depuis l&#39;espace de travail secondaire ne sera accessible dans aucun autre espace de travail si elle contient des champs créés dans ces espaces de travail.

    Seuls les champs créés dans l’espace de travail principal sont visibles dans les autres espaces de travail.

  </div>



<!--
These two capabilities will come later - and edit some of the bullets below after these capabilities are released:
 
* Add request forms to it
* Add automations to it
-->

* Aucun utilisateur ne peut effectuer les actions suivantes sur un type d’enregistrement global dans un espace de travail secondaire :

  * Le modifier.

    Vous ne pouvez pas modifier son apparence, les fonctionnalités de l’espace de travail croisé ou les champs ajoutés à partir de l’espace de travail d’origine.
  * Création et gestion des automatisations
  * Créer et gérer des formulaires de demande

    Vous pouvez créer des enregistrements pour un type d’enregistrement secondaire à l’aide d’un formulaire de demande provenant de la page du type d’enregistrement secondaire ou en indiquant spécifiquement à quel espace de travail l’enregistrement doit être enregistré lors du remplissage d’un formulaire de demande créé pour le type d’enregistrement global principal et de la mise à jour du champ Workspace .
    Pour plus d’informations, voir [Soumettre des demandes Adobe Workfront Planning pour créer des enregistrements](/help/quicksilver/planning/requests/submit-requests.md).


* Les enregistrements ajoutés dans un espace de travail secondaire sont visibles à partir des espaces de travail suivants, lorsque vous disposez d&#39;autorisations d&#39;affichage ou supérieures pour ces espaces de travail :

  * Emplacement secondaire où ils ont été ajoutés
  * Espace de travail principal d’origine du type d’enregistrement global

* Les scénarios suivants existent pour accéder aux enregistrements créés dans les espaces de travail secondaires :

  * Si vous disposez d’autorisations de niveau Gérer sur l’espace de travail d’origine et d’aucune autorisation sur un espace de travail secondaire, vous pouvez afficher les enregistrements ajoutés à partir des espaces de travail secondaires dans l’espace de travail d’origine, mais vous ne pouvez pas les gérer à partir de l’espace de travail d’origine.
  * Si vous disposez des autorisations de gestion sur les espaces de travail d’origine et secondaire, vous pouvez gérer les enregistrements à partir de l’espace de travail d’origine du type d’enregistrement global et de l’espace de travail secondaire où ils ont été ajoutés.
  <!--
    not anymore: * You can view the records in additional secondary workspaces where the global record type is added only if you have View permissions to those workspaces
    -->
* Vous ne pouvez pas partager publiquement des vues à partir d’un type d’enregistrement global dans un espace de travail secondaire.

### Accès aux connexions d’un type d’enregistrement global

* Les types d’enregistrement connectés au type d’enregistrement global dans l’espace de travail d’origine deviennent visibles à partir d’autres espaces de travail où le type d’enregistrement global est ajouté et ils sont disponibles pour les connexions à partir des espaces de travail secondaires où le type d’enregistrement global est ajouté.

<div class="preview">

* Lorsque deux types d’enregistrements globaux connectés sont ajoutés à un espace de travail secondaire, vous pouvez désactiver la connectivité entre espaces de travail et toujours lier les enregistrements localement.

  Chaque type d’enregistrement secondaire affiche uniquement ses propres enregistrements pour les deux types d’enregistrement et peut les connecter les uns aux autres. Les enregistrements de l’espace de travail global et d’autres espaces de travail secondaires ne s’affichent plus.

</div>

### Accès API d’un type d’enregistrement global

Lors de l’ajout d’enregistrements à un type d’enregistrement global à partir d’un espace de travail secondaire à l’aide de l’API Workfront Planning, le système vérifie si l’utilisateur a accès à la création d’enregistrements dans l’espace de travail d’origine du type d’enregistrement global.

Les cas suivants existent :

* Si l’utilisateur y a accès, l’enregistrement est créé dans l’espace de travail d’origine des types d’enregistrements globaux.

* Si l’utilisateur n’y a pas accès, il est prévenu qu’il n’a pas accès à l’espace de travail d’origine du type d’enregistrement global et doit fournir l’identifiant de l’espace de travail auquel il a accès pour créer des enregistrements.

## Présentation des types d’enregistrements connectables

Vous pouvez vous connecter à un type d’enregistrement défini comme pouvant être connecté à partir de n’importe quel espace de travail que vous gérez.

Vos équipes peuvent avoir besoin que leurs enregistrements soient liés à des types d&#39;enregistrements d&#39;autres espaces de travail ou afficher des informations capturées sur des enregistrements appartenant à des enregistrements d&#39;autres espaces de travail. Vous pouvez effectuer cette configuration en désignant un type d’enregistrement comme connectable.

Pour utiliser des types d’enregistrements connectables, procédez comme suit :

1. Configurez un type d’enregistrement à connecter dans un espace de travail spécifique.

   Un gestionnaire d’espace de travail peut sélectionner les espaces de travail auxquels un type d’enregistrement désigné peut se connecter.

   Le type d’enregistrement d’origine existe dans son espace de travail d’origine et il peut être accessible pour se connecter à partir d’un autre espace de travail.

   >[!TIP]
   >
   >Seuls les administrateurs système peuvent désigner un type d’enregistrement à connecter à partir de tous les espaces de travail du système. Tous les autres gestionnaires d’espace de travail peuvent désigner des espaces de travail spécifiques à partir desquels se connecter au type d’enregistrement.
   >
   >Pour plus d&#39;informations, consultez [Configurer les fonctionnalités de l&#39;espace de travail croisé pour les types d&#39;enregistrements](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).
1. Connectez-vous à un type d’enregistrement désigné comme connectable à partir d’un autre espace de travail que vous gérez.

   Pour plus d’informations, consultez la section [Connecter des types d’enregistrements](/help/quicksilver/planning/architecture/connect-record-types.md).
