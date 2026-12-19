---
title: Migration de Airtable vers Workfront Planning avec CX Enterprise Coworker
description: Vous pouvez déplacer une base Airtable dans Adobe Workfront Planning à l’aide d’Adobe CX Enterprise Coworker. Coworker lit votre base, propose la manière dont sa structure est mappée à Planning, crée un espace de travail correspondant et y charge vos données. Vous passez en revue le plan et approuvez chaque modification avant de l’effectuer.
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-14T20:15:30.359Z'
TQID: 'https://experienceleague.adobe.com/sbbvb1V9vuwmJI88eASryDKMy2m-e48IY34u8K5qFiI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 4957f3f7f5c299a052244809ed80d805a24c2a99
workflow-type: tm+mt
source-wordcount: '1043'
ht-degree: 0%
---

# Migration de Airtable vers Workfront Planning avec CX Enterprise Coworker

<!-- add to TOC and miniTOC-->
<!--below - from Claude, not edited yet, as of D ec 18, 2026-->

## Vue d’ensemble

Vous pouvez déplacer une base Airtable dans Adobe Workfront Planning à l’aide du plug-in Migration Airtable pour Adobe CX Enterprise Coworker. Coworker lit votre base, propose la manière dont sa structure est mappée à Planning, crée un espace de travail correspondant et y charge vos données. Vous passez en revue le plan et approuvez chaque modification avant de l’effectuer.

Un collègue convertit du contenu Airtable en Planning comme suit :

* **Base :** devient un espace de travail Planning.
* **Tableaux :** deviennent des types d’enregistrements.
* **Les champs :** deviennent des champs sur le type d’enregistrement correspondant. Les champs à sélection unique conservent leurs options d’origine. Les dates deviennent des champs de date, le budget devient un champ de devise, les heures estimées deviennent un champ numérique et les champs de texte long, tels que le texte long de l’objectif.
* **Enregistrements :** sont chargés dans les types d&#39;enregistrements correspondants.
* **Les enregistrements liés :** deviennent des connexions Planning. Airtable stocke chaque lien sur les deux tables, de sorte que Coworker crée chaque relation une fois et ignore les champs inverses en double.

Coworker charge les données dans l’ordre suivant : espace de travail, types d’enregistrements et champs, enregistrements, puis connexions. Une fois l’opération terminée, il compare le nombre d’enregistrements pour chaque table et vérifie les enregistrements par sondage.

Coworker a un accès en lecture seule à votre base Airtable. Il ne modifie ni ne supprime rien dans Airtable.

L’exemple de cet article migre une base de lancement de produit de printemps avec quatre tables (Équipe, Canaux, Campagnes et Délivrables) et 33 enregistrements.

### Conditions d’accès

* Un administrateur Workfront doit effectuer la configuration ponctuelle décrite dans cet article.
* Vous avez besoin d’un compte Airtable qui peut accéder à la base que vous souhaitez migrer et qui peut créer un jeton d’accès personnel.
* Vous avez besoin d&#39;une autorisation pour créer des espaces de travail dans Workfront Planning.

### Limites

* Airtable est la seule source prise en charge. La migration depuis monday.com est répertoriée comme étant à venir.
* Coworker ne procède pas à une comparaison enregistrement par enregistrement distincte par rapport à Airtable. Vérifiez vos données une fois la migration terminée.
* Les champs Devise utilisent USD si le collaborateur ne peut pas déterminer le code de devise à partir du paramètre Table de montage.

## Terminer la configuration unique

Effectuez ces deux étapes avant votre première migration. Vous n’avez pas besoin de les répéter pour les migrations ultérieures.

### Autoriser les outils d’écriture

Un administrateur effectue cette étape une fois pour chaque instance Workfront. Sans outils d’écriture, Coworker peut lire Workfront, mais ne peut rien créer.

1. Dans Workfront, accédez à **Configuration** > **Système** > **Préférences**.
2. Dans la section **Préférences de collègues et MCP**, activez **Outils de création MCP**.
3. Sélectionnez **Enregistrer**.

### Installation du plug-in de migration Airtable

Chaque utilisateur installe le plug-in une fois. Un administrateur ou une administratrice peut également l’installer une seule fois pour l’ensemble de l’organisation.

1. Dans Workfront, ouvrez le sélecteur d’applications et sélectionnez **Collègue**.
2. Accédez à **Personnalisations** > **Modules externes**.
3. Recherchez **Airtable**.
4. Installez le plug-in **Migration Airtable**. Une fois installé, sa carte affiche un bouton **Supprimer**.
5. (Facultatif) Pour installer le plug-in pour l’ensemble de l’organisation, un administrateur sélectionne l’onglet **Org** en haut de la page et l’installe à cet endroit au lieu de le faire dans l’onglet **Utilisateur**.

## Migrer votre base Airtable

### Étape 1 : démarrer la migration

1. Dans Workfront Planning, accédez à la page **Workspaces** et sélectionnez **Créer un espace de travail**.
2. Select **Migrer les données**.
3. Dans la boîte de dialogue **Migrer des données à partir d’un autre outil**, sélectionnez **Airtable**, puis **Démarrer**.

Un collègue s’ouvre dans un panneau en regard de la page.

### Étape 2 : Connecter Airtable

Un collègue a besoin d’un jeton d’accès personnel qui lui donne un accès en lecture seule à votre base.

1. Dans la boîte de dialogue **Connecter Airtable**, sélectionnez **Créer un jeton dans Airtable**. Airtable Builder Hub s’ouvre dans un nouvel onglet.
2. Dans Builder Hub, sélectionnez **Créer un jeton**.
3. Dans le champ **Nom**, saisissez un nom pour le jeton, par exemple `Workfront Planning read access`.
4. Sous **Accès**, sélectionnez **Ajouter une base** et ajoutez uniquement la base à migrer.
5. Sous **Portées**, sélectionnez **Ajouter une portée** et ajoutez ces deux portées :
   * `data.records:read` pour lire vos enregistrements
   * `schema.bases:read` pour lire la structure de votre base
6. Select **Créez un jeton** et copiez le jeton.
7. Revenez à Workfront, collez le jeton dans le champ **Jeton d’accès personnel**, puis sélectionnez **Se connecter et démarrer**.

Coworker enregistre le jeton dans vos secrets Coworker et commence à lire votre base.

### Étape 3 : Examen du plan

Coworker répertorie vos bases Airtable, répertorie les tables et les nombres d&#39;enregistrements, puis propose un plan. Dans l’exemple, elle a trouvé les quatre tables et 33 enregistrements.

Avant de modifier quoi que ce soit, Coworker résume la manière dont il va mapper votre base à Planning et demande où charger les données.

1. Examinez le mappage proposé des tables, champs et liens.
2. Dans la question **Workspace**, sélectionnez l’une des options suivantes :
   * **Nouvel espace de travail :** crée un espace de travail nommé d&#39;après votre base et utilise le mappage comme illustré.
   * **Espace de travail existant :** charge les données dans un espace de travail que vous avez nommé.
   * **Mappage des modifications :** permet d&#39;abord de décrire les modifications apportées au mappage.
3. Sélectionnez **Soumettre**.

Vous pouvez également taper une question de clarification ou demander à un collègue de faire quelque chose de différent dans la boîte de message.

### Étape 4 : Approuver les modifications

Un collègue crée l’espace de travail après l’envoi de votre réponse. Il demande l’autorisation une fois pour chaque nouveau type de modification, par exemple la création de types d’enregistrements et la création d’enregistrements.

1. Lorsqu&#39;un collègue **a besoin de votre autorisation pour effectuer l&#39;opération suivante** apparaît, vérifiez l&#39;opération.
2. Select la coche pour l’approuver ou sélectionnez le X pour la refuser.
3. Répétez l’opération pour chaque carte qui s’affiche jusqu’à ce que Collègue ait terminé.

Si une étape échoue, Coworker tente de la relancer. Dans l’exemple, les champs de date ont échoué au format , et Coworker les a repris avec les champs de connexion.

## Vérifier les résultats

Une fois la migration terminée, Coworker signale ce qui a été déplacé. Le résumé comprend un tableau qui compare le nombre d&#39;enregistrements de chaque table Airtable au nombre d&#39;enregistrements créés dans Planning, ainsi que des notes sur la façon dont les champs et les liens ont été mappés.

1. Dans le résumé, sélectionnez **Ouvrir l&#39;espace de travail**.
2. Ouvrez chaque type d’enregistrement et vérifiez que les enregistrements, les valeurs de champ et les connexions semblent corrects. Par exemple, dans le type d’enregistrement Campagnes , vérifiez que le statut, le budget, l’objectif, la date de lancement, le propriétaire, les canaux et les éléments livrables ont été transmis.
3. Comparez les décomptes à votre base Airtable. Dans l’exemple, l’équipe avait 6 enregistrements, les canaux 7, les campagnes 5 et les éléments livrables 15, et tous ont été créés.

Votre base Airtable est maintenant prête à planifier dans Workfront.
