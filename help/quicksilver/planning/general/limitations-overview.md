---
title: Présentation Des Limites Des Objets De Planification D’Adobe Workfront
description: Adobe Workfront Planning comporte des limites quant au nombre d’objets que vous pouvez créer dans votre instance. Des limites d’objet sont en place pour améliorer les performances du produit et votre expérience avec Workfront Planning.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 2a640cd5-f4a8-4ff3-81b6-32f85f6e4535
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/WmG-52JaTKD-0-bH2qKniwUBrpGyOKz5jJ3s9nwd12A'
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
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
source-git-commit: fa658b5cb085e16da5c92763a0b5d5dcc778ea13
workflow-type: tm+mt
source-wordcount: '653'
ht-degree: 16%
---
<!--keep the 30 connection limit in yellow till Jan 2026-->

# Vue d’ensemble des limites d’objets d’Adobe Workfront Planning

<span class="preview">Les informations mises en surbrillance sur cette page font référence à des fonctionnalités qui ne sont pas encore disponibles de manière générale. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients. Après la version à prévisualiser, les mêmes fonctionnalités sont également disponibles tous les mois dans l’environnement de production pour les clients qui ont activé les versions rapides.</span>

<span class="preview">Pour plus d’informations sur les versions rapides, voir [Activer ou désactiver les versions rapides pour votre organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}


Adobe Workfront Planning comporte des limites quant au nombre d’objets que vous pouvez créer dans votre instance. Des limites d’objet sont en place pour améliorer les performances du produit et votre expérience avec Workfront Planning.

Le tableau suivant indique les limites du nombre d’objets que vous pouvez créer dans la planification Workfront. Les limitations peuvent changer.

| Objet de la planification Adobe Workfront | Limite |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
| Nombre d’espaces de travail pour une instance Workfront | Illimité* |
| Nombre de sections d’un espace de travail | 50 |
| Nombre de types d’enregistrements pour un espace de travail | 100 (y compris les types d’enregistrement de toutes les sections et ceux créés lors de l’utilisation d’un modèle d’espace de travail) |
| Nombre d’enregistrements pour un type d’enregistrement en production | 25,000 |
| <span class="preview">Nombre d&#39;enregistrements pour un type d&#39;enregistrement dans l&#39;aperçu</span> | <span class="preview">Planning Select : 25 000 <br> Planning Prime : 50 000 <br> Planning Ultimate : 100 000</span> |
| Nombre d’enregistrements pour un espace de travail | Planning Select : 25 000 <br> Planning Prime : 500 000 <br> Planning Ultimate : 1 000 000 |
| Nombre total d&#39;enregistrements pour une instance de Workfront Planning | Planning Select : 500 000 <br> Planning Prime : 2 000 000 <br> Planning Ultimate : Illimité |
| Nombre de champs pour un type d’enregistrement ou une taxonomie | 500 |
| Nombre de caractères d’un champ de texte monoligne | 1 000 caractères |
| Nombre de caractères d’un champ de paragraphe | 10 000 caractères |
| Nombre de champs de paragraphe pour un type d’enregistrement | 20 champs de paragraphe |
| Taille du fichier que vous pouvez utiliser pour importer des informations dans une table de type enregistrement | 1 Mo |
| Taille du fichier que vous pouvez utiliser pour importer des informations dans une table de type enregistrement via l’API | 1,5 Mo |
| Vitesse à laquelle les demandes d’API peuvent être effectuées | 200 demandes par minute |
| Nombre de vues qu’un utilisateur peut créer pour un type d’enregistrement | 100 |
| Taille du fichier CSV Excel que vous pouvez importer pour créer des types d’enregistrements | 5 Mo |
| Nombre de lignes que vous pouvez importer dans un fichier CSV ou Excel pour créer des types d’enregistrements | 25 000 |
| Nombre de colonnes que vous pouvez importer dans un fichier CSV ou Excel pour créer des types d’enregistrements | 500 |
| Nombre de lignes que vous pouvez importer dans un fichier CSV ou Excel à l’aide de CX Enterprise Coworker pour créer des enregistrements | plus de 10 000 |
| Nombre de champs de formule pour un type d&#39;enregistrement | 20 |
| Nombre de champs de connexion pour un type d’enregistrement | 30 |
| Nombre de caractères dans une expression de champ de formule | 50 000 |
| Nombre d&#39;entités (utilisateurs, rôles, équipes, sociétés, groupes) avec lesquelles vous pouvez partager un objet Planning | 100 |
| Nombre d’enregistrements que vous pouvez partager en bloc à la fois | 100 |
| Nombre de types d’enregistrements dans une hiérarchie | 4 |
| Nombre de hiérarchies dans un espace de travail | 5 |
| Nombre d&#39;enregistrements d&#39;un type d&#39;enregistrement parent connecté à un enregistrement d&#39;un type d&#39;enregistrement enfant, dans une hiérarchie | 10 |
| Nombre d’enregistrements connectés à un enregistrement dans un type de connexion à sélection multiple, sans hiérarchie configurée entre les enregistrements | 500 |
| <span class="preview">Nombre de champs de recherche par type d&#39;enregistrement</span> | 40 |
| <span class="preview">Nombre de champs de recherche de texte long par type d’enregistrement</span> | 5 |
| <span class="preview">Nombre de caractères dans la valeur d&#39;une seule cellule de champ de recherche de texte long (en mode Tableau)</span> | 50 000 caractères |
| <span class="preview">Nombre d&#39;espaces de travail dans lesquels un type d&#39;enregistrement global peut être importé(e) dans </span> | 100 |
| <span class="preview">Nombre de champs qu’un type d’enregistrement global peut avoir </span> | <span class="preview">500 dans l’espace de travail d’origine principal <br> 100 champs locaux dans tous les autres espaces de travail secondaires</span> |



*Nous vous recommandons de ne pas avoir trop d’espaces de travail, car ils pourraient devenir difficiles à gérer et vos workflows pourraient être trop fragmentés.

Pour plus d’informations sur les prix et les packages de Workfront Planning, contactez votre gestionnaire de compte.

<!--
****************KEEP THIS COMMENTED OUT:

**This functionality has been temporarily removed and it will be available at a later date.**********************
-->


<!--
OLD limitations (before GA:)

|       Adobe Workfront Planning  object                                                          |                                                        Limit                                                    |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
|     Number of Workspaces for one Workfront instance                                      |   1,000                                                                                                         |
|     Number of sections for one workspace                                      |   50                                                                                                         |
|     Number of Record Types for one workspace                                            |   1,000 (this includes record types from all sections and those that are created when using a workspace template)  |
|     Number of records for one record type                                               |   50,000                                                                                                        |
|     Number of fields for one record type or taxonomy                            |   500                                                                                                           |
|     Number of characters for a text field                                                               |   1,000 characters                                                                                              |
|     Size of file that you can paste in a record type table                    |   1MB                                                                                                           |
|     Size of file that you can import through the API for a record type table  |   1.5MB                                                                                                         |
|     The rate at which API requests can be made                                    |   200 requests per minute                                                                                       |
| Number of views one user can create for one record type | 100 |

-->
<!--| Size of CSV of Excel file you can import* | 5MB |-->

<!--
[!IMPORTANT]
>
>*This functionality has been temporarily removed and it will be available at a later date.
-->
