---
product-area: workfront-navigation
navigation-topic: workfront-navigation
title: Expérience unifiée Adobe pour [!DNL Workfront]
description: L’accès à [!DNL Workfront] via Adobe CX Enterprise vous offre une expérience transparente et unifiée pour gérer toutes vos applications Adobe.
author: Courtney
feature: Get Started with Workfront
exl-id: 458631a2-d77d-46d6-8d6b-7008237e5154
TQID: 'https://experienceleague.adobe.com/4fgMPIn0x6PWLmdi-iP9lt7skFKPiGMLOGGYYfCrhC8'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4c642a8ef31f3b9a03288f2d74e704be6ee86c55
workflow-type: tm+mt
source-wordcount: '698'
ht-degree: 56%
---
# [!DNL Adobe Unified Experience] pour [!DNL Workfront]

<!--Audited: 10/2024-->

Avec l’accès à [!DNL Workfront] grâce à [!DNL Adobe CX Enterprise], vous bénéficiez d’une expérience transparente et unifiée pour gérer l’ensemble de vos applications [!DNL Adobe]. La gestion des identités unique vous permet de vous connecter à un seul emplacement, sans avoir à utiliser plusieurs URL ou identifiants de connexion.

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article. 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader"><strong>Package Adobe Workfront</strong></td> 
   <td> <p>Tous</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><strong>Licence Adobe Workfront</strong></td> 
   <td> <p>Contributeur ou supérieur</p> 
   <p>Requête ou supérieure</p> </td> 
  </tr> 
 </tbody> 
</table>

Pour plus d’informations, consultez la section [Conditions d’accès dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Conditions préalables

L’instance de votre organisation de [!DNL Workfront] doit être intégrée à [!DNL Adobe Business Platform] ou à [!DNL Adobe Admin Console].

Si vous avez des questions sur l’intégration [!DNL Adobe Admin Console], voir les [[!DNL Adobe Unified Experience] Questions fréquentes](/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/unified-experience-faq.md).

## Adobe Identity Management System (IMS)

Dans le cadre de la migration vers l’expérience unifiée Adobe, votre entreprise utilise désormais le système Identity Management d’Adobe pour authentifier les utilisateurs. Cela signifie que vous vous connectez à Workfront via Adobe, au lieu de vous connecter directement à Workfront. Adobe IMS exige également que les administrateurs Workfront gèrent la gestion des utilisateurs dans Adobe Admin Console, plutôt que dans Workfront.

Pour plus d’informations sur la connexion à Workfront dans l’expérience unifiée Adobe, consultez [Connexion à Adobe CX Enterprise](#log-in-to-adobe-cx-enterprise) dans cet article.

Pour plus d’informations sur la gestion des utilisateurs dans Adobe Admin Console, consultez l’article [Gérer les utilisateurs dans Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).

## Se connecter à [!DNL Adobe CX Enterprise]

1. Ouvrez une fenêtre de navigateur et accédez à <https://experience.adobe.com>.
1. Sur l’écran [!UICONTROL **Se connecter**], saisissez votre adresse e-mail, puis cliquez sur **[!UICONTROL Continuer]**.

   ![Connexion à [!DNL Adobe CX Enterprise]](assets/aec-login-page.png)

>[!NOTE]
>
>Si une session de l’onglet du navigateur expire dans une page sur laquelle Workfront est ouvert et que vous disposez d’une session Workfront active dans un autre onglet du navigateur, vous pouvez recharger l’onglet expiré pour rouvrir la page Workfront.

## Accéder à [!DNL Workfront]

Après la connexion à [!DNL Adobe CX Enterprise], vous pouvez afficher l’ensemble des organisations et environnements [!DNL Workfront] auxquels vous avez accès en cliquant sur le sélecteur d’organisation dans la zone de navigation supérieure. Sélectionnez l’organisation ou environnement [!DNL Workfront] où vous souhaitez travailler. Les environnements peuvent inclure celui de [!UICONTROL prévisualisation] et de [!UICONTROL sandbox] si votre organisation les utilise.

![Affichage des organisations et environnements [!DNL Workfront]](assets/wf-org-instance-switcher-2026.png)

>[!NOTE]
>
>La première fois que vous vous connectez à [!DNL Adobe CX Enterprise], l’organisation par défaut est la première de la liste alphabétique. La prochaine fois que vous vous connecterez, l’organisation par défaut sera la dernière que vous avez visitée.

[!DNL Workfront] apparaît dans la liste des produits [!DNL Adobe CX Enterprise] auxquels vous avez accès. Vous pouvez choisir [!DNL Workfront] dans le menu d’accès rapide de la page d’accueil [!DNL CX Enterprise] ou utiliser le sélecteur de produits ![Sélecteur de produits](assets/main-menu-icon.png) pour changer d’application à tout moment.

![Sélection de [!DNL Workfront] pour accéder à l’application](assets/cx-enterprise-home-2026.png)

## Parcourir [!DNL Workfront]

Utilisez l’icône [!UICONTROL Menu principal] ![icône de menu principal](assets/main-menu-icon-left-nav.png) sur la gauche de la barre de navigation [!DNL Workfront] pour accéder à toutes les pages auxquelles vous avez accès. Les options disponibles dans le [!UICONTROL Menu principal] dépendent des éléments suivants :

* **Configurations des modèles de mise en page** : pour savoir comment une équipe d’administration [!DNL Workfront] peut modifier le [!UICONTROL Menu principal] à partir d’un modèle de mise en page, voir [Personnaliser le [!UICONTROL Menu principal] à l’aide d’un modèle de mise en page](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-main-menu.md).
* **Type de licence** : pour connaître les configurations par défaut des différents types de licence, voir [Comprendre la navigation pour un utilisateur de licence [!UICONTROL light]](/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/reviewer-global-navigation-bar.md) ou [Comprendre la navigation pour un utilisateur de licence [!UICONTROL professionnelle]](/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/worker-global-navigation-bar.md).

![Menu principal](assets/main-menu-options-2026.png)

## Accéder à votre profil et à vos préférences

Vous pouvez accéder à vos options de profil et de préférences en cliquant sur le menu de compte Adobe (votre image de profil) dans la zone de navigation supérieure.

![Menu Profil](assets/unified-shell-profile-menu-2026.png)

Ce menu vous permet d’effectuer les opérations suivantes :

* Choisissez le formatage **[!UICONTROL mode sombre]** pour [!DNL Adobe CX Enterprise].
* Définissez les **[!UICONTROL préférences]** pour [!DNL Adobe CX Enterprise], y compris les préférences de langue principale et secondaire.

  >[!NOTE]
  >
  >Vos paramètres de date sont basés sur vos paramètres de langue principale. Par exemple, si vous sélectionnez **Anglais (États-Unis)**, les dates apparaissent au format MM/JJ/AAAA, tandis que si vous sélectionnez **Anglais (Royaume-Uni)**, les dates apparaissent au format JJ/MM/AAAA.

* Accédez à votre profil **[!UICONTROL [!DNL Workfront]]**. Une fois que vous êtes sur le profil, cliquez sur le menu **[!UICONTROL Plus]** ![Plus](assets/more-icon.png) et sélectionnez **[!UICONTROL Modifier]**. Pour plus d’informations sur le profil, voir [Configurer mes paramètres](/help/quicksilver/workfront-basics/manage-your-account-and-profile/configuring-your-user-profile/configure-my-settings.md).
* **[!UICONTROL Se déconnecter]** de [!DNL Adobe CX Enterprise].

## Gérer votre mot de passe

>[!NOTE]
>
>La modification de votre mot de passe s’applique à toutes vos applications [!DNL Adobe CX Enterprise].

Votre mot de passe n’est pas géré dans [!DNL Workfront].

Si votre organisation utilise une application distincte pour gérer les mots de passe, changez votre mot de passe par l’intermédiaire de ce fournisseur.

Si votre mot de passe est géré par [!DNL Adobe], vous pouvez modifier le mot de passe de votre compte Adobe.

[Consultez cet article pour modifier votre mot de passe Adobe.](https://helpx.adobe.com/fr/account/individual/sign-in-and-security/security-and-recovery/reset-adobe-password.html){target="_blank"}

Pour plus d’informations sur la modification de votre mot de passe, contactez votre administrateur ou administratrice.
