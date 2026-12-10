---
title: Utiliser le remplissage de formulaire optimisé par l’IA pour remplir une requête à l’aide de prompts ou de documents
content-type: reference
description: Vous pouvez utiliser l’IA pour remplir automatiquement les champs de requête en saisissant une invite ou en fournissant un document.
author: Alina, Becky
feature: Get Started with Workfront
exl-id: 4a22f9ea-c9ee-4947-8683-9989c54903b1
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Z2t6RQBsQZK6MNRd3w2gWEY8k9YU48Jsco7pev7papM'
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1875'
ht-degree: 7%
---
# Utiliser le remplissage de formulaire optimisé par l’IA pour remplir une requête à l’aide de prompts ou de documents

>[!IMPORTANT]
>
>Pour utiliser cette fonctionnalité, votre entreprise doit répondre aux exigences requises pour utiliser l’assistant Workfront AI. Pour plus d’informations, voir [Conditions préalables pour l’assistant AI](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant).
>
>À partir de septembre 2026, AI Assistant passera à CX Enterprise Coworker, une interface de conversation permettant d’effectuer le travail.
>
>Les collaborateurs ne sont actuellement pas disponibles pour les organisations des secteurs de la santé, de la finance ou de certains autres secteurs disposant de données sensibles.
>
>AI Assistant est disponible pour ces organisations si elles ont accepté l’accord AI avant le lancement du CX Enterprise Coworker.
>
>AI Assistant ne sera plus disponible après le 15 avril 2027.
>
>Pour plus d&#39;informations sur Coworker, voir [Présentation de CX Enterprise Coworker dans Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

Le remplissage de formulaire par l’IA peut vous aider à remplir automatiquement les champs de demande en fonction d’une invite que vous saisissez. Il peut également remplir les champs en fonction des informations suivantes que vous ajoutez à l’invite :

* Un email
* Documents chargés
* Lien vers un projet, une tâche ou un événement.

Vous pouvez approuver ou rejeter ces suggestions avant d’envoyer la demande.

Cette fonctionnalité est disponible lors de la création d’une demande dans la zone des Demandes Workfront, pour les demandes Workfront et Workfront Planning.

## Conditions d’accès

+++ Développez pour afficher les exigences d’accès aux fonctionnalités de cet article.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront ou package de workflow</td> 
   <td> <p>Tous </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licence Adobe Workfront</td> 
   <td> <p>Contributeur ou supérieur</p>
   <p>Requête ou supérieure</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurations des niveaux d’accès</td> 
   <td> <p>Modifier l’accès aux problèmes</p>  </td> 
  </tr> 
   <td role="rowheader">Autorisations d’objet</td> 
   <td><p>Accès à l’ajout de demandes à une file d’attente</p> <p>Autorisation en affichage ou supérieure sur la demande existante</p> <p>Pour plus d’informations sur la configuration d’une file d’attente des demandes, voir <a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">Créer une file d’attente des demandes</a>. </p> </td> 
  <tr>
  </tr>
 </tbody> 
</table>

Pour plus d’informations, voir [Conditions d’accès requises dans la documentation Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Conditions préalables

Pour utiliser le remplissage de formulaire optimisé par l’IA pour remplir une demande à l’aide d’une invite ou d’un document, **toutes** les conditions suivantes doivent s’appliquer :

* Votre organisation doit disposer d’un package Select, Prime ou Ultimate Workfront ou Workflow
* Les paramètres ci-dessous doivent avoir été activés avant le lancement de CX Coworker en septembre 2026. Les paramètres ci-dessous ne sont plus disponibles. Si vous souhaitez les activer pour votre organisation, contactez votre représentant de compte Workfront :
  * Votre administrateur Workfront doit avoir signé le contrat Adobe Gen AI pour votre organisation

    Pour plus d’informations sur la signature du contrat, consultez [Signature du contrat Adobe Gen AI](/help/quicksilver/ai-in-workfront/ai-assistant/sign-adobe-gen-ai-agreement.md).
  * Votre administrateur Workfront doit avoir activé l’assistant AI dans les paramètres système de votre entreprise

    Pour plus d&#39;informations sur l&#39;activation de l&#39;assistant AI dans les paramètres système, consultez [Activer ou désactiver l&#39;assistant AI](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md).

## Remarques concernant l’utilisation du remplissage de formulaire optimisé par l’IA

Tenez compte des points suivants lors de l’utilisation du remplissage de formulaire avec l’IA

* Le remplissage de formulaire AI ne remplace aucun champ que vous avez déjà rempli.
* Les utilisateurs ne reçoivent pas de suggestions de données auxquelles ils n’ont pas accès autrement.
* Les champs qui dépendent de données calculées ne sont pas pris en charge. Par exemple, si le champ A est un champ calculé et que les options du champ B sont dérivées du champ A, le remplissage du formulaire ne peut pas remplir automatiquement le champ B.

<!--
* Files that you use in Form Fill powered by AI are uploaded to Azure storage for 24 hours. This is necessary for document processing. 
* All files uploaded to Azure are currently stored in US Azure clusters for the 24 hour storage window. 
-->

## Activez le remplissage de formulaire optimisé par l’IA pour votre organisation

>[!NOTE]
>
>Le remplissage de formulaire optimisé par l’IA est activé au niveau de l’organisation et ne peut pas être activé ou désactivé pour des utilisateurs ou des niveaux d’accès spécifiques.

Pour plus d&#39;informations, voir [Configurer les préférences système](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

<!--

This should point to the System Preferences article, since it's not a user function: 

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **[!UICONTROL Setup]** ![Setup icon](/help/_includes/assets/gear-icon-setup.png).
1. Click **System**, then under System, click **Preferences**.
1. In the AI preference section, turn on the **Enable AI** setting.
1. Turn on the **AI Form Fill** setting.
1. To disable Form Fill powered by AI, turn off **AI Form Fill**.

-->

## Obtenir des suggestions à partir d’une invite de texte

Le remplissage de formulaire par l’IA peut suggérer des valeurs de champ en fonction du texte tel que les e-mails. Vous collez dans un bloc de texte et Workfront traite le texte pour suggérer des valeurs de champ en fonction du texte.

Par exemple, si l’e-mail inclut « L’échéance est le 1er juin » et que le formulaire de demande comporte un champ pour la date d’échéance, le remplissage du formulaire d’IA suggère le 1er juin pour cette valeur de champ.

Lors du remplissage d’un formulaire, Workfront vérifie également les requêtes précédentes à la recherche de contextes similaires. Par exemple, si l’invite indique que la demande concerne un certain client, Workfront peut localiser et saisir automatiquement l’adresse de facturation de ce client, en fonction des demandes précédentes.

Vous pouvez coller du texte à appliquer à l’ensemble du formulaire ou à une seule section du formulaire.

Pour utiliser des suggestions basées sur une invite de texte collée :

1. Commencez à créer une demande.

   Pour obtenir des instructions, voir [Créer et envoyer des requêtes](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Pour appliquer l’invite de texte à l’ensemble du formulaire, cliquez sur l’icône d’IA ![Icône d’IA](assets/request-prompt-icon.png) sous le nom du formulaire.

   Ou

   Pour appliquer l’invite de texte à une seule section, cliquez sur l’icône d’IA ![icône d’IA](assets/request-prompt-icon.png) à côté du nom de la section.

1. Collez le texte dans la zone d’invite.
1. Cliquez sur **Remplir le formulaire**.

   Workfront génère des suggestions pour le formulaire.
1. Pour chaque suggestion de champ, sélectionnez **Accepter** ou **Rejeter** pour ce champ.

   ![Accepter ou rejeter la suggestion](assets/accept-reject-suggestion.png)

   Ou

   Select **Accepter tout** ou **Rejeter tout** en haut de la page pour accepter ou rejeter toutes les suggestions.

   >[!NOTE]
   >
   >Toute suggestion non révisée sera automatiquement acceptée lorsque vous soumettrez la demande.
1. Cliquez sur **Soumettre** pour soumettre la demande.

### Exemples d’invites de texte

Ces exemples affichent des invites pour différentes manières dont l&#39;IA peut référencer d&#39;autres projets.

#### Référencer une ancienne campagne client

>[!BEGINSHADEBOX]

Créez une requête de campagne similaire à celle que nous avons créée pour le lancement du 2e trimestre de (société cliente), mais cette fois pour sa division Automobile. Conservez le même jeu de livrable et le même profil d&#39;audience.

>[!ENDSHADEBOX]

#### S’appuyer sur un projet existant

>[!BEGINSHADEBOX]

Utilisez la même configuration que lors du lancement du projet (nom du projet) le printemps dernier. Je souhaite lancer une campagne publicitaire numérique ciblant la même audience de dirigeants, mais avec des dates mises à jour pour ce trimestre.

>[!ENDSHADEBOX]

#### Réutilisation d&#39;un style d&#39;un livrable précédent

>[!BEGINSHADEBOX]

Préparez une demande similaire à la campagne de promotion d’été (entreprise cliente) que nous avons menée l’année dernière. Concentrez-vous sur les médias sociaux, gardez l&#39;espagnol comme langue principale et ajustez le budget à 75 000 $.

>[!ENDSHADEBOX]

#### Développement d’un type de campagne plus ancien

>[!BEGINSHADEBOX]

Prenez la campagne de la série de webinaires (nom de la campagne) du 1er trimestre comme référence. Je veux le même processus d&#39;enregistrement et les mêmes actifs, mais cette fois le sujet est « L&#39;IA dans la planification financière » et l&#39;audience est composée de jeunes professionnels.

>[!ENDSHADEBOX]

#### Répétition d’une demande pour un autre produit

>[!BEGINSHADEBOX]

Configurez une demande de campagne comme le projet de changement d’image de marque (société cliente) que nous avons géré, mais remplacez par (nouvelle société cliente) en tant que client. Veiller à ce que tous les livrables soient conformes à l’image de marque de l’entreprise.

>[!ENDSHADEBOX]

#### Style narratif avec références implicites

>[!BEGINSHADEBOX]

Nous prévoyons une campagne similaire aux publicités sociales de vacances que nous avons lancées l&#39;année dernière. Le budget doit être d’environ 50 000, l’objectif est la génération de pistes et les livrables doivent inclure les ressources Instagram et TikTok.

>[!ENDSHADEBOX]


## Obtenir des suggestions basées sur un document que vous téléchargez

Le remplissage de formulaire optimisé par l’IA peut remplir une requête à l’aide d’invites ou suggérer des valeurs de champ en fonction d’un document que vous chargez.

Ce type de suggestion vérifie également les demandes précédentes pour des contextes similaires. Par exemple, si l’invite indique que la demande concerne un certain client, Workfront peut localiser et saisir automatiquement l’adresse de facturation de ce client, en fonction des demandes précédentes.

### Mécanismes de sécurisation du chargement de document

#### Types de fichier pris en charge

Les types de fichiers pris en charge sont les suivants :

<table>
<tr style="border: 0;">
<td>
<ul>
<li>BMP</li>
<li>DOC</li>
<li>DOCX</li>
<li>GIF</li>
<li>JPEG</li>
<li>ODP</li>
</ul>
</td>
<td>
<ul>
<li>ODS</li>
<li>ODT</li>
<li>PDF</li>
<li>PNG</li>
<li>PPT</li>
<li>PPTX</li>
</ul>
</td>
<td>
<ul>
<li>RTF</li>
<li>TIFF</li>
<li>TXT</li>
<li>WEBP</li>
<li>XLS</li>
<li>XLSX</li>
</ul>
</td>
</tr>
</table>

#### Taille de fichier prise en charge

La taille de chaque fichier peut atteindre 100 Mo

#### Nombre de fichiers

Vous pouvez charger jusqu’à 50 fichiers (pages, diapositives ou feuilles).

>[!IMPORTANT]
>
>Les documents sont convertis en une série d’images, chacune d’elles étant considérée comme un fichier distinct.
>
>Par exemple, vous pouvez charger un document PowerPoint contenant 50 diapositives ou 5 documents Word de 10 pages chacun.

#### Types de champ pris en charge

Les types de champs Workfront affectent la possibilité de remplir automatiquement un champ donné.

<table>
<tr>
<td><b>Le remplissage de formulaire </b><br> pris en charge et optimisé par l’IA peut remplir</td>
<td><b>Non pris en charge</b> <br>Le remplissage de formulaire optimisé par l’IA ne se remplit pas</td>
</tr>
<tr>
<td>
<ul>
<li>Texte sur une seule ligne</li>
<li>Zone de texte ou paragraphe</li>
<li>Champ de date</li>
<li>Case à cocher</li>
<li>Cases d’option</li>
<li>Listes déroulantes Select uniques et multiples</li>
<li>Recherche externe</li>
<li>Recherche interne</li>
<li>Référence</li>
<li>Champs incorporés Workfront Planning</li>
</ul>
</td>
<td><li>Frappe continue</li>
</ul>
</td>
</tr>
</table>

#### Autres bonnes pratiques

Tenez compte des points suivants lors du chargement d’un document dans le remplissage de formulaire AI :

* Le remplissage du formulaire AI est actuellement optimisé pour l’alphabet latin.
* Nous vous recommandons d’utiliser une taille de texte de 8 points ou plus.
* Le remplissage de formulaire par l&#39;IA peut présenter des difficultés avec les images du document, telles que les images tournées ou déformées, les graphiques, le comptage ou l&#39;utilisation de raisons spatiales sur les objets dans les images.
* Comme toujours, nous vous recommandons de vérifier l’exactitude des résultats avant d’envoyer la requête.

### Chargement d’un document pour remplir automatiquement une demande

Vous pouvez charger un document à appliquer à l’ensemble du formulaire ou à une seule section du formulaire.

1. Commencez à créer une demande.

   Pour obtenir des instructions, voir [Créer et envoyer des requêtes](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Pour appliquer le document à l’ensemble du formulaire, cliquez sur l’icône d’IA ![Icône d’IA](assets/request-prompt-icon.png) sous le nom du formulaire.

   Ou

   Pour appliquer le document à une seule section, cliquez sur l’icône d’IA ![icône d’IA](assets/request-prompt-icon.png) à côté du nom de la section.

1. Cliquez sur **Charger des fichiers**, puis sélectionnez le fichier dans le gestionnaire de fichiers.

   Ou

   Faites glisser le document de votre gestionnaire de fichiers vers la zone **Charger des fichiers pour remplir automatiquement les formulaires de demande**.
1. Cliquez sur **Remplir le formulaire** ou **Remplir la section**.

   Workfront génère des suggestions pour le formulaire.
1. Pour chaque suggestion de champ, sélectionnez **Accepter** ou **Rejeter** pour ce champ.

   ![Accepter ou rejeter la suggestion](assets/accept-reject-suggestion.png)

   Ou

   Select **Accepter tout** ou **Rejeter tout** en haut de la page pour accepter ou rejeter toutes les suggestions.

   >[!NOTE]
   >
   >Toute suggestion non révisée sera automatiquement acceptée lorsque vous soumettrez la demande.
1. Cliquez sur **Soumettre** pour soumettre la demande.

### Ajoutez un lien vers un autre objet pour remplir automatiquement une demande

Vous pouvez ajouter un lien vers un projet, une tâche ou un événement existant à votre invite pour l&#39;appliquer à l&#39;ensemble du formulaire ou à une seule section du formulaire.

1. Accédez à un projet, une tâche ou un événement dont vous souhaitez inclure les informations dans une nouvelle demande et copiez le lien de l’objet de la ligne d’adresse du navigateur vers le presse-papiers.

   Le projet, la tâche ou l’événement doit se trouver dans la même instance de Workfront que votre demande.

1. Commencez à créer une demande.

   Pour obtenir des instructions, voir [Créer et envoyer des requêtes](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Pour appliquer les informations d’un objet lié à l’ensemble du formulaire, cliquez sur l’icône **AI** ![AI](assets/request-prompt-icon.png) sous le nom du formulaire.

   Ou

   Pour appliquer les informations de l’objet lié à une seule section, cliquez sur l’**icône d’IA** ![icône d’IA](assets/request-prompt-icon.png) à côté du nom de la section.

1. Commencez à ajouter votre invite, puis collez le lien que vous avez copié à partir du projet, de la tâche ou de l’événement dans la fenêtre de l’invite.
1. (Conditionnel) Cliquez sur **Appliquer au formulaire** ou **Appliquer à la section**.
1. Cliquez sur **Remplir le formulaire** ou **Remplir la section**.

   Workfront génère des suggestions pour le formulaire.
1. Pour chaque suggestion de champ, cliquez sur les icônes **Accepter la suggestion** ou **Rejeter la suggestion** pour ce champ.

   ![Accepter ou rejeter la suggestion](assets/accept-reject-suggestion.png)

   Ou

   Select **Accepter tout** ou **Rejeter tout** en haut de la page pour accepter ou rejeter toutes les suggestions.

   >[!NOTE]
   >
   >Toute suggestion non révisée sera automatiquement acceptée lorsque vous soumettrez la demande.
1. Cliquez sur **Soumettre** pour soumettre la demande.

## Dépannage

Si vous n’obtenez pas les suggestions attendues, cela peut être dû à l’un des problèmes suivants :

* Vous devez disposer d’au moins un mois de données de requête dans le système avant de pouvoir suggérer des valeurs de champ à partir de requêtes précédentes.
* Vous n’avez peut-être pas suivi les mécanismes de sécurisation de chargement de document lors du chargement d’un document à partir duquel extraire des suggestions. Pour plus d’informations, voir [Mécanismes de sécurisation du chargement de documents](#document-upload-guardrails) dans cet article.
* Le remplissage de formulaire AI peut remplir une valeur de champ de recherche externe. Cependant, si le champ de recherche externe dépend d’un champ de formule, l’IA ne peut pas récupérer précisément les options du champ et ne remplira pas cette valeur de champ.


