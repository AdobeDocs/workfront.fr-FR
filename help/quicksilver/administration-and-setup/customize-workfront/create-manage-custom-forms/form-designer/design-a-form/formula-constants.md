---
title: Créer et utiliser des constantes de formule
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: Les constantes de formule sont des expressions réutilisables définies globalement que vous pouvez référencer dans des champs calculés.
author: Becky
feature: System Setup and Administration, Custom Forms
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '716'
ht-degree: 6%
---
# Créer et utiliser des constantes de formule

{{preview-fast-release-general}}

<!-- BECKY CHECK ME: Confirm the preview/fast-release tag and release timing. -->

Les constantes de formule sont des expressions réutilisables définies globalement que vous pouvez référencer dans les champs calculés d’Adobe Workfront.

Tout comme un champ calculé, une constante de formule comporte trois composants :

* **Nom :** identifiant unique qui ne peut pas être modifié après la création de la constante.
* **Expression :** Expression de formule valide.
* **Description :** (facultatif) Objet de la constante de formule.

Contrairement aux champs calculés, dont les expressions sont définies dans un formulaire personnalisé spécifique, les constantes de formule sont définies globalement. Vous pouvez réutiliser la même expression sur plusieurs formulaires personnalisés sans dupliquer la logique de calcul.

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Package Adobe Workfront</td> 
   <td><p>Tous</p></td> 
  </tr> 
  <tr> 
   <td>Licence Adobe Workfront</td> 
   <td><p>Standard</p>
       <p>Plan</p></td>
  </tr> 
  <tr> 
   <td>Configurations des niveaux d’accès</td> 
   <td> <p>Accès administratif aux formulaires personnalisés</p> </td> 
  </tr>  
 </tbody> 
</table>

<!-- BECKY CHECK ME: Access requirements copied from the calculated fields article. Confirm they apply to formula constants. -->

Pour plus d’informations, voir [Conditions d’accès dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Créer une constante de formule

{{step-1-to-setup}}

1. Dans le volet de gauche, cliquez sur **Custom Forms**, puis sur **Constantes de formule**.

   La page Constantes de formule affiche une liste des constantes de formule existantes.

1. Cliquez sur **Nouvelle constante de formule**.
1. Saisissez un nom unique pour la constante de formule.

   Vous ne pouvez pas modifier le nom après avoir enregistré la constante de formule.
1. Saisissez une expression valide.
1. (Facultatif) Saisissez une description.
1. Cliquer sur **Enregistrer**.

<!-- BECKY CHECK ME: Confirm the navigation path (Setup > Custom Forms > Formula constants) and the button labels. -->

>[!INFO]
>
>**Exemple :** La constante de formule suivante calcule le nombre de jours entre la date de début prévue d&#39;un projet et une date de publication personnalisée.
>
><table style="table-layout:auto">
>&gt; <col>
>&gt; <col>
>&gt; <tbody>
>&gt;  <tr><td role="rowheader">Nom</td><td>DaysUntilRelease</td></tr>
>&gt;  <tr><td role="rowheader">Expression...</td><td><code>DATEDIFF({DE:releaseDate}, {plannedStartDate})</code></td></tr>
>&gt;  <tr><td role="rowheader">Description</td><td>Calcule le nombre de jours entre la date de début planifiée et la date de publication.</td></tr>
>&gt; </tbody>
>&gt;</table>
>
>Cette expression combine un champ natif (`plannedStartDate`) et un champ personnalisé (`releaseDate`).

<!-- BECKY CHECK ME: Confirm the DATEDIFF argument order and that the result is the number of days. -->

## Utiliser une constante de formule dans un champ calculé

1. Ouvrez un formulaire personnalisé.
1. Select un champ calculé.
1. Cliquez sur **Agrandir** pour ouvrir l’éditeur de calcul.
1. Recherchez la section **Constantes de formule** dans la partie droite de l&#39;éditeur.
1. Cliquez sur la constante de formule pour l&#39;insérer dans l&#39;expression ou saisissez directement sa référence dans l&#39;éditeur d&#39;expression.

Les références constantes de formule utilisent la syntaxe `{CONST:constantName}`, tout comme les références de champ personnalisé, qui utilisent la syntaxe `{DE:fieldName}`.

<!-- BECKY CHECK ME: Confirm the "Formula constants" section name and its location in the calculation editor. -->

>[!INFO]
>
>**Exemple :** Pour référencer la constante de formule DaysUntilRelease, saisissez `{CONST:DaysUntilRelease}`.
>
>Vous pouvez également combiner des constantes de formule avec d&#39;autres fonctions, champs et opérateurs. Par exemple, l’expression suivante vérifie si le nombre de jours avant la libération dépasse 30 :
>
>`IF({CONST:DaysUntilRelease} > 30, "Extended", "Standard")`

Pour plus d&#39;informations sur les champs calculés, voir [Ajouter des champs calculés à un formulaire](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/add-a-calculated-field.md).

## Utiliser des champs natifs et personnalisés dans les constantes de formule

Les champs calculés sont associés aux types d’objet de leurs formulaires personnalisés. Leurs expressions ne peuvent donc référencer que les champs pris en charge par ces types d’objet. Par exemple, vous pouvez utiliser le champ natif `{firstName}` dans un champ calculé d’un formulaire personnalisé Utilisateur, mais pas dans un formulaire personnalisé Projet.

Les constantes de formule ne sont pas associées à un type d&#39;objet spécifique. Lorsque vous en définissez un, vous pouvez référencer n’importe quel champ natif ou personnalisé du système.

Les restrictions de type d&#39;objet s&#39;appliquent toujours lorsque vous utilisez une constante de formule dans une expression. Par exemple, une constante de formule nommée FullName possède cette expression :

`CONCAT({firstName}, " ", {lastName})`

Vous pouvez utiliser cette constante dans un champ calculé d’un formulaire personnalisé Utilisateur. Vous ne pouvez pas l&#39;utiliser sur un formulaire personnalisé de projet, car le type d&#39;objet du projet ne prend pas en charge les champs référencés.

La définition globale d&#39;une constante de formule ne remplace pas les restrictions de type d&#39;objet.

## Imbriquer les constantes de formule

Une constante de formule peut référencer d&#39;autres constantes de formule. Vous pouvez ainsi diviser des calculs complexes en expressions plus petites et réutilisables.

>[!INFO]
>
>**Exemple :** La constante de formule ReleaseDurationInWeeks fait référence à la constante de formule DaysUntilRelease pour calculer la durée en semaines.
>
>Nom : `ReleaseDurationInWeeks`
>
>Expression : `{CONST:DaysUntilRelease} / 7`

## Modification d&#39;une constante de formule

Après avoir créé une constante de formule, vous ne pouvez plus changer son nom. Vous pouvez mettre à jour son expression.

Lorsque vous modifiez une constante de formule, la boîte de dialogue de modification répertorie les formulaires personnalisés qui y font référence dans leurs expressions de champ calculées.

Lorsque vous enregistrez vos modifications, la case à cocher **Appliquer aux calculs existants** contrôle si les valeurs de champ calculé existantes sont recalculées avec l’expression mise à jour :

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Sélectionné</td> 
   <td>Après l’enregistrement, les calculs sont recalculés pour tous les objets existants auxquels les formulaires personnalisés affectés sont joints.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Non sélectionné</td> 
   <td>Les valeurs de champ calculé existantes ne changent pas lors de l’enregistrement. Les calculs suivants utilisent l’expression mise à jour.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether formula constants can be deleted, and whether recalculation on many objects is delayed. -->

## Limites des constantes de formule

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Unicité du nom</td> 
   <td>Chaque constante de formule doit avoir un nom unique.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Modification du nom</td> 
   <td>Vous ne pouvez pas modifier les noms après avoir créé la constante.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Constantes par expression calculée</td> 
   <td>Maximum de 100.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Profondeur constante imbriquée</td> 
   <td>10 niveaux maximum.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Compatibilité des types d'objets</td> 
   <td>Tous les champs référencés doivent être pris en charge par le type d'objet dans lequel vous utilisez la constante.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether the 100-constant maximum counts nested constants. -->
