---
content-type: api
navigation-topic: general-api
title: Bonnes pratiques en matière d’abonnement aux événements
description: Bonnes pratiques en matière d’abonnement aux événements
author: Becky
feature: Workfront API
role: Developer
exl-id: 2c6e3567-d5eb-4528-a393-dbf235958ed2
TQID: 'https://experienceleague.adobe.com/uT7erlnJR5-h-KKGQiuztzZKBtwtEvWQ8U-EUgN4TG4'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: 682536a8-4872-5ee6-a8a6-8012d713482c
    internal-label: Workfront API
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 715971cb207849034d77b26fabf3253283ae659f
workflow-type: tm+mt
source-wordcount: '412'
ht-degree: 74%
---
# Bonnes pratiques en matière d’abonnement aux événements

Les messages d’abonnement à un événement Adobe Workfront sont automatiquement envoyés depuis Workfront une fois que vous avez correctement configuré votre service et créé un abonnement à un événement pour déclencher ces diffusions de messages. Pour en savoir plus sur la bonne configuration des abonnements à un événement, consultez [Exigences en matière de diffusion d’abonnements aux événements](../../wf-api/general/setup-event-sub-endpoint.md).


Vous trouverez ci-dessous quelques bonnes pratiques pour vous aider à créer efficacement des abonnements à un événement.

## Fournir tous les champs obligatoire du corps de la requête

Assurez-vous que tous les champs du corps de requête obligatoires sont fournis à l’API. Pour plus d’informations sur tous les attributs de requête obligatoires, consultez [API d’abonnement aux événements](../../wf-api/general/event-subs-api.md).

## Éviter d’inclure des champs de corps supplémentaires

N’incluez pas de champs de corps supplémentaires dans la requête, car cela entraînera l’échec de l’API lors de la création de l’abonnement.

## Éviter de surcharger les abonnements aux événements

Le service des abonnements aux événements est conçu pour assurer une diffusion fiable des événements à tous les utilisateurs et utilisatrices. Pour ce faire, des mesures de protection ont été mises en place pour éviter une production excessive d’événements par une seule personne, qui pourrait entraîner des problèmes de qualité de service pour tout le monde. Par conséquent, un utilisateur ou une utilisatrice qui produit trop d’événements à un taux élevé sur une courte période peut faire l’objet de mise en sandbox et de retards de diffusion d’événements.

## Terminer le test dans le délai de grâce

Essayez d’effectuer tous les tests d’abonnement pendant le délai de grâce de 100 messages. Pour en savoir plus sur ce délai de grâce, consultez [Questions fréquentes - Abonnements aux événements](../../wf-api/general/event-subs-faq.md).

## Respecter les exigences de diffusion des messages d’abonnement à un événement standard

Assurez-vous que votre point d’entrée pour l’abonnement est conforme aux exigences de diffusion des messages d’abonnement à un événement standard. Pour en savoir plus sur ces exigences, consultez [Exigences en matière de diffusion d’abonnements aux événements](../../wf-api/general/setup-event-sub-endpoint.md).

## Liste autorisée d’adresses IP par région globale

Pour que votre pare-feu ne bloque pas les payloads d’abonnement aux événements, vous devez ajouter les adresses IP à la liste autorisée par région globale. Pour en savoir plus, consultez [API d’abonnement aux événements](../../wf-api/general/event-subs-api.md).

## Disposer du niveau d’accès et de l’authentification appropriés

Pour créer, interroger ou supprimer un abonnement à un événement, votre utilisateur ou utilisatrice Workfront a besoin des éléments suivants :

* Un niveau d&#39;accès de **Administrateur système**

  Les administrateurs système sont créés dans le Adobe Admin Console.
  Pour en savoir plus, consultez la section [Créer des administrateurs système dans Workfront avec le Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md#create-system-administrators-in-workfront-with-the-adobe-admin-console). dans l’article Gestion des utilisateurs dans le Adobe Admin Console. ou [Accorder aux utilisateurs un accès administratif à certaines zones](../../administration-and-setup/add-users/configure-and-grant-access/grant-users-admin-access-certain-areas.md).

* Si votre organisation utilise Adobe IMS (système Identity Management), incluez un jeton d’utilisateur IMS transmis dans l’en-tête `X-User-Token`.
