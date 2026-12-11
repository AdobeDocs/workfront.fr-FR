---
user-type: administrator
product-area: system-administration;setup
title: Réviseur de demande
description: Découvrez comment le réviseur de demandes, un collaborateur d’IA préconfiguré, vérifie les demandes pour détecter des informations manquantes, peu claires ou incohérentes.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 4122da6486db9acb0d3cddb9b6bd39cbc6fd8198
workflow-type: tm+mt
source-wordcount: '529'
ht-degree: 5%
---
# Réviseur de demande

<div class="preview">Les informations de cette page font référence à des fonctionnalités qui ne sont pas encore généralement disponibles. Elle est disponible uniquement dans l’environnement de Prévisualisation pour tous les clients.</div>

Le réviseur de demandes est un collaborateur d’IA prédéfini qui vérifie les détails, les formulaires personnalisés et les pièces jointes des demandes pour rechercher des informations manquantes, peu claires ou incohérentes. Il publie des commentaires ou apporte des modifications avec l’approbation de l’utilisateur.

Pour plus d’informations sur les collaborateurs d’IA préconfigurés, consultez [Configurer des collaborateurs d’IA préconfigurés](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] paquet</td> 
   <td><p>Select, Prime ou Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licence</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Configurations des niveaux d’accès</td> 
   <td><p>Vous devez être administrateur système [!UICONTROL] ou administrateur de groupe pour configurer le réviseur de demandes.</p><p>Aucun niveau d’accès particulier n’est requis pour utiliser le réviseur de demandes.</p></td> 
  </tr> 
  </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Conditions préalables

* Adobe CX Coworker doit être activé pour votre organisation. Pour plus d’informations, consultez [Présentation de CX Enterprise Coworker dans Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Vous devez disposer de crédits CX Enterprise Coworker suffisants pour effectuer les opérations utilisées par le réviseur de la demande.

## Configuration du réviseur de demandes

{{step-1-to-setup}}

1. Dans le volet de navigation de gauche, cliquez sur **Collaborateurs AI**.
1. Cliquez sur **Nouveau collaborateur** dans le coin supérieur droit de l&#39;écran.
1. Sur la page **Ajouter un collaborateur**, sous **Collaborateurs natifs Adobe**, cliquez sur **Demander un réviseur**.
1. Dans le champ **Nom du collaborateur de l’IA**, saisissez un nom pour le collaborateur. Il s’agit du nom qui apparaît dans la liste des délégataires disponibles pour une tâche.
1. Dans le champ **Description du collaborateur d&#39;IA**, saisissez une description de l&#39;objectif du collaborateur ou des actions qu&#39;il effectue.
1. Dans le champ **Niveau d&#39;accès**, sélectionnez un niveau d&#39;accès pour ce collaborateur. Ce niveau d’accès contrôle ce que le collaborateur peut faire, de la même manière qu’un niveau d’accès contrôle ce qu’un utilisateur peut faire.
1. (Facultatif) Dans le champ **Groupes**, sélectionnez les groupes auxquels le collaborateur sera associé.

   >[!NOTE]
   >
   >Si vous êtes un administrateur de groupes, ce champ affiche uniquement les groupes pour lesquels vous êtes un administrateur. Les administrateurs et administratrices de groupe doivent sélectionner au moins un groupe.

1. Dans la zone **Triggers**, vérifiez quand le collaborateur commence les tâches ou événements qui lui sont affectés. Par défaut, le collaborateur commence lorsqu&#39;il est affecté et que le travail est prêt à commencer. Pour modifier ce paramètre, cliquez sur l’icône **Modifier** et sélectionnez un déclencheur. Pour plus d&#39;informations, cliquez sur **Fonctionnement de ces déclencheurs**.
1. Cliquer sur **Enregistrer**.

   >[!NOTE]
   >
   >Vous n’avez pas besoin de fournir d’informations d’identification de plateforme externe pour le réviseur de la demande. Une fois que vous l’avez activé, l’approvisionnement prend environ 30 secondes. Une double flèche s&#39;affiche jusqu&#39;à ce que le collaborateur soit prêt.

Pour plus d&#39;informations sur la page Ajouter un collaborateur et les autres types de collaborateurs, consultez [Configuration d&#39;un collaborateur dans l&#39;environnement de prévisualisation](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Utiliser le réviseur de demandes

Pour que le réviseur de demande vérifie une demande :

1. Accédez à la demande que vous souhaitez examiner.
1. Affectez le réviseur de demande à la demande. Pour plus d&#39;informations sur l&#39;affectation d&#39;un collaborateur, voir [Utiliser des agents de travail](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

   Le réviseur de la demande publie ses résultats dans la zone **Mises à jour** de la demande. Les informations de la liste des résultats sont manquantes ou ne correspondent pas.
1. (Facultatif) Répondez au message du réviseur de la demande dans la zone **Mises à jour**.

   Le réviseur de la demande met à jour la demande en fonction de votre réponse.
