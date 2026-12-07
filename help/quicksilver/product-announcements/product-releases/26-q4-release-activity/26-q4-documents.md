---
title: Améliorations des documents du quatrième trimestre de 2026
description: Améliorations des documents du quatrième trimestre de 2026
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: a29813d3-f0cc-4b60-9396-13b558370803
    internal-label: Product announcements
source-git-commit: 419333f9f33ff06ed2ef4a8450f058ab74198587
workflow-type: tm+mt
source-wordcount: '1721'
ht-degree: 3%
---
# Améliorations des documents du quatrième trimestre de 2026

Cette page décrit les améliorations apportées aux documents avec la version du quatrième trimestre 2026 dans l’environnement de Prévisualisation. Ces améliorations seront rendues disponibles comme indiqué, dans l’environnement de production.

Pour obtenir la liste de toutes les modifications disponibles à ce stade du cycle de publication du quatrième trimestre 2026, consultez la [Présentation de la version du quatrième trimestre 2026](/help/quicksilver/product-announcements/product-releases/26-q4-release-activity/26-q4-release-overview.md).

## Accès aux projets Workfront à partir d’applications Creative Cloud

>[!NOTE]
>  
>Aperçu : S.O.\
>Version rapide de production : 1er octobre 2026\
>Production pour tous : 1er octobre 2026

Vous pouvez désormais accéder à vos projets Workfront directement depuis Adobe Photoshop, Illustrator et InDesign. Les projets Workfront qui utilisent l’espace de stockage Adobe dans le cloud s’affichent dans le panneau Projets sur le côté gauche de la fenêtre de l’application, à côté de vos autres projets Creative Cloud.

Vous pouvez ouvrir un document à partir d’un dossier de projet, le modifier et l’enregistrer. Vos modifications sont réenregistrées dans Workfront. Vous pouvez également enregistrer de nouveaux fichiers directement dans un projet Workfront.

Lorsque vous enregistrez un document comportant un workflow d’approbation, Workfront crée une version et conserve l’historique d’approbation. Lorsque vous enregistrez un document qui ne comporte pas de workflow d’approbation, Workfront met à jour la dernière version.

Pour utiliser cette intégration :

* Votre organisation doit utiliser une version de Workfront prenant en charge l’espace de stockage dans le cloud Adobe.
* Workfront et Photoshop, Illustrator ou InDesign doivent être autorisés dans la même organisation Adobe Identity Management System (IMS).

Pour plus d’informations, voir :

* [Présentation des projets Adobe Creative Cloud](/help/quicksilver/documents/adobe-creative-cloud-projects/adobe-creative-cloud-projects-overview.md)
* [Utilisation de documents Workfront dans les applications Creative Cloud](/help/quicksilver/documents/adobe-creative-cloud-projects/use-wf-documents-in-cc-apps.md)

<!--

## Delegate unified document approvals

>[!NOTE]
>
>Preview: October 8, 2026
>Production fast release: October 22, 2026
>Production for everyone: October 22, 2026
>[!BADGE Off schedule]{type=Neutral}

You can now delegate your unified document approvals to another user, who can approve, reject, or mark reviews complete on your behalf during the delegation period. Delegated decisions show both names in the approval workflow, so it's clear who made each decision.

Legacy document and proof approvals remain unsupported.

For more information, see [Delegate approval request](/help/quicksilver/review-and-approve-work/manage-approvals/delegate-approval-requests.md).

-->

## Regrouper plusieurs documents en un seul workflow d’approbation

>[!NOTE]
>
>Aperçu : cette fonctionnalité n’est pas disponible dans l’environnement de sandbox de prévisualisation, car l’intégration Frame.io n’y est pas disponible.
>Version rapide de production : 22 octobre 2026
>Production pour tous : 22 octobre 2026

Vous pouvez désormais regrouper plusieurs documents sous un seul workflow d’approbation, afin qu’ils passent par les mêmes étapes.

Les validations groupées prennent en charge les modes De base et Avancé, plusieurs étapes et des chemins d’accès parallèles.

Les approbations groupées sont disponibles uniquement dans la zone Nouveaux documents, qui s’affiche lorsque votre organisation utilise une version de Workfront qui prend en charge l’espace de stockage dans le cloud Adobe.

Pour plus d&#39;informations, voir [Créer une approbation groupée](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/create-a-grouped-approval.md).

## Ajouter un lien web en tant que document

>[!NOTE]
>
>Aperçu : cette fonctionnalité n’est pas disponible dans l’environnement de sandbox de prévisualisation, car l’intégration Frame.io n’y est pas disponible.
>Version rapide de production : 15 octobre 2026
>Production pour tous : 15 octobre 2026
>[!BADGE Hors planning]{type=Neutral}

Vous pouvez désormais ajouter un site web à Adobe Workfront sous la forme d’un lien web dans la zone des nouveaux documents. Après l’avoir ajouté, vous pouvez demander une approbation sur la page web active de la même manière que vous demandez une approbation sur un fichier chargé.

Pour plus d&#39;informations, voir <!-- [Add a web link as a document](/help/quicksilver/documents/adding-documents-to-workfront/add-live-url.md) and  -->[Créer un workflow d&#39;approbation de document](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/create-a-document-approval.md).

## Contrôler qui peut consulter et utiliser les modèles d&#39;approbation

>[!NOTE]
>
>Aperçu : 30 juillet 2026
>Version rapide de production : 13 août 2026
>Production pour tous : 22 octobre 2026

Les modèles d’approbation sont désormais privés par défaut. Auparavant, chaque demandeur d’approbation pouvait voir chaque modèle du système, ce qui rendait les listes de modèles longues et difficiles à parcourir. Désormais, un modèle n’est visible que par l’utilisateur qui l’a créé, sauf si le créateur ou la créatrice le partage.

Les créateurs et créatrices de modèles peuvent partager un modèle avec des utilisateurs et utilisatrices spécifiques ou avec toutes et tous les membres de leur organisation à partir de la liste Modèles d’approbation dans la Configuration de Workfront. Lors de la demande d’approbation, les utilisateurs voient uniquement les modèles qu’ils ont créés ou qui ont été partagés avec eux.

Cette modification s’applique aux modèles nouveaux et existants, et l’accès est appliqué de manière cohérente, quelle que soit la manière dont un modèle est demandé.

Pour plus d’informations, voir :

* [Partager un modèle](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/create-approval-template.md#share-a-template) dans Créer un modèle de workflow d’approbation pour les documents
* [Créer un workflow d’approbation de document](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/create-a-document-approval.md)

## Accès complet des administrateurs système aux modèles d&#39;approbation

>[!NOTE]
>
>Aperçu : 8 septembre 2026
>Mise à jour rapide de la production : 8 septembre 2026
>Production pour tous : 8 septembre 2026
>[!BADGE Hors planning]{type=Neutral}

Les administrateurs et administratrices système peuvent désormais afficher, modifier, supprimer et supprimer en bloc chaque modèle d’approbation du compte, quelle que soit la personne qui l’a créé ou partagé. Auparavant, les administrateurs système étaient soumis aux mêmes règles de partage que les autres utilisateurs et ne pouvaient afficher ou gérer que les modèles qu’ils créaient ou qui étaient partagés avec eux.

Pour plus d&#39;informations, voir [Gérer les modèles d&#39;approbation](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/manage-approval-templates.md).

## Visibilité des commentaires Frame.io dans Workfront

>[!NOTE]
>
>Aperçu : S.O.
>Mise à jour rapide de la production : 17 septembre 2026
>Production pour tous : 22 octobre 2026

Lorsqu’un processus d’approbation est créé pour un document, les utilisateurs peuvent laisser des commentaires et ajouter des annotations dans la visionneuse Frame.io. Ces commentaires ne s&#39;affichent pas dans le panneau Commentaires de Workfront, mais vous pouvez les afficher dans la visionneuse Frame.io.

Désormais, le panneau Commentaires de Workfront affiche un message vous informant lorsque de nouveaux commentaires sont disponibles dans Frame.io.

Pour plus d’informations, voir [Ajouter une mise à jour à un document](/help/quicksilver/documents/managing-documents/add-update-documents.md).

## Accès direct aux épreuves à partir des liens des e-mails de validation

>[!NOTE]
>
>Aperçu : S.O.
>Mise à jour rapide de la production : 17 septembre 2026
>Production pour tous : 22 octobre 2026

Lorsqu’un BAT est joint à un document, le lien « Accéder à la révision » dans les e-mails d’approbation ouvre désormais directement la visionneuse d’épreuves, afin que les réviseurs et les approbateurs puissent commencer leur révision immédiatement. Si un document ne comporte pas d’épreuve, le lien continue d’ouvrir la section Validations du document, comme auparavant.

## Ajouter des équipes aux approbations d’objets à l’aide de l’espace de stockage dans le cloud Adobe

>[!NOTE]
>
>Aperçu : 3 septembre 2026
>Mise à jour rapide de la production : 17 septembre 2026
>Production pour tous : 22 octobre 2026

Vous pouvez désormais ajouter une équipe Workfront en tant qu’approbateur ou réviseur sur un modèle d’approbation ou d’approbation de document, au lieu d’ajouter chaque personne individuellement :

* Objets sur l’espace de stockage Adobe dans le cloud : Workfront ajoute chaque membre actif de l’équipe individuellement, de sorte que la liste des approbateurs reflète toujours les personnes qui font actuellement partie de l’équipe.
* Objets utilisant le stockage Workfront hérité : l’équipe est ajoutée par défaut en tant que participant unique, mais vous pouvez désormais choisir d’ajouter chaque membre de l’équipe en tant que participant individuel.
* Dans les modèles d’approbation, Workfront stocke une référence à l’équipe et la développe en membres actifs lorsque vous appliquez le modèle à un document, et non lorsque vous enregistrez le modèle.

Pour plus d’informations, voir :

* [Créer un workflow d’approbation dans la zone Nouveaux documents](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/create-a-document-approval.md#create-an-approval-workflow-in-the-new-documents-area)
* [Créer un workflow d’approbation dans la zone des documents hérités](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/create-a-document-approval.md#create-an-approval-workflow-in-the-legacy-documents-area)
* [Créer un modèle de workflow d’approbation pour les documents](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/create-approval-template.md)

## Définir un espace de travail Frame.io sur des modèles de projet

>[!NOTE]
>
>Aperçu : 3 septembre 2026
>Mise à jour rapide de la production : 17 septembre 2026
>Production pour tous : 22 octobre 2026

Si votre entreprise utilise l’espace de stockage cloud Adobe et que vous disposez d’une licence Enterprise Frame.io, vous pouvez désormais choisir un espace de travail Frame.io dans la section Détails du projet sur un modèle de projet. Les projets créés à partir du modèle utilisent automatiquement l&#39;espace de travail défini sur le modèle, de sorte que les projets sont acheminés vers l&#39;espace de travail Frame.io souhaité sans aucune action supplémentaire nécessaire lors de la création du projet.

Le nouveau champ répertorie les espaces de travail Frame.io auxquels vous êtes autorisé à affecter des projets. Le champ reste modifiable sur le modèle à tout moment ; les modifications ne s’appliquent qu’aux projets créés après la mise à jour, de sorte que les projets existants conservent leur espace de travail d’origine.

Une fois qu’un projet est créé à partir du modèle, son champ d’espace de travail Frame.io est en lecture seule et contient des liens vers l’espace de travail dans Frame.io.

Si vous ne disposez pas d’une licence d’entreprise Frame.io, les projets continuent d’accéder à l’espace de travail par défaut pour Workfront.

Pour plus d&#39;informations, voir [Modifier les modèles de projet](/help/quicksilver/manage-work/projects/create-and-manage-templates/edit-templates.md) et [Gérer les informations dans la zone Aperçu du projet](/help/quicksilver/manage-work/projects/manage-projects/understand-project-overview-area.md).

<!--

## Consistent review and approval buttons across documents

>[!NOTE]
>
>Preview: September 3, 2026
>Production fast release: September 17, 2026
>Production for everyone: October 22, 2026

Review and approval buttons now look and work the same everywhere you review documents: My approvals widget in Home, Document summary panel, the Document Details page, and the document preview page.

In addition to a new look and feel, some buttons have new names:

| Previous name | New name |
| --- | --- |
| Open proof | Open viewer |
| Review and approve | Make decision |
| Complete my review | Complete review |
| Open in Frame.io | Open viewer |

For more information, see [Review and approve documents](/help/quicksilver/documents/review-and-approve-documents.md).

-->

## Message personnalisé dans l’objet de l’e-mail

>[!NOTE]
>
>Aperçu : S.O.
>Production pour tous : 22 octobre 2026
>Cette fonctionnalité n’a pas été publiée dans la version rapide Production le 17 septembre 2026, comme prévu initialement. Il sera désormais disponible en production pour tous le 22 octobre 2026.

Lorsque vous définissez un message personnalisé lors de l’approbation d’un document, ce message apparaît désormais également dans l’objet de l’e-mail de demande d’approbation, avec en tête la date d’échéance à laquelle le message est défini. Cela permet aux réviseurs et aux réviseuses de voir ce qui nécessite une attention et à quel moment directement depuis leur boîte de réception, sans ouvrir l’e-mail.

Pour plus d&#39;informations, voir [Créer un workflow d&#39;approbation de document](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/create-a-document-approval.md).

## Panneau Versions repensées dans la zone des nouveaux documents

>[!NOTE]
>
>Aperçu : 3 septembre 2026
>Mise à jour rapide de la production : 17 septembre 2026
>Production pour tous : 22 octobre 2026

Si votre entreprise utilise l’espace de stockage dans le cloud d’Adobe, le panneau Versions dans la nouvelle zone Documents présente une nouvelle conception :

* Les versions sont libellées V1, V2, etc. afin d’assurer la cohérence avec Frame.io.
* Chaque version affiche son statut d’approbation, tel que « Approuvé » ou « Retiré », directement dans la liste.
* Le panneau ne répertorie désormais que l’historique des versions ; il n’y a plus d’entrée « dernier fichier » distincte en haut.

Auparavant, les versions étaient horodatées au lieu d’être numérotées.

Pour plus d’informations, consultez [Gérer les versions des documents](/help/quicksilver/documents/managing-documents/manage-document-versions.md).

## Panneau Approbations repensées dans la zone des nouveaux documents

>[!NOTE]
>
>Aperçu : 3 septembre 2026
>Mise à jour rapide de la production : 17 septembre 2026
>Production pour tous : 22 octobre 2026

Si votre entreprise utilise l’espace de stockage Adobe dans le cloud, le panneau Approbations de la zone des nouveaux documents affiche désormais l’historique des validations pour toutes les versions :

* Le panneau répertorie le workflow d’approbation pour chaque version qui en comporte une, et pas seulement la version actuelle.
* Les workflows retirés restent dans la liste, de sorte que vous pouvez toujours consulter leurs décisions antérieures.
* Développez une version pour afficher ses étapes, les décisions des approbateurs, les règles de décision et les dates d’échéance sans quitter le panneau.

Auparavant, le panneau Approbations affichait uniquement le workflow de la version actuelle.

Pour plus d&#39;informations, voir [Créer un workflow d&#39;approbation de document](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/create-a-document-approval.md).

## Joindre des images aux commentaires sur les objets d’espace de stockage dans le cloud Adobe

>[!NOTE]
>
>Aperçu : 30 juillet 2026
>Version rapide de production : 30 juillet 2026
>Production pour tous : 30 juillet 2026
>[!BADGE Hors planning]{type=Neutral}

Les entreprises qui utilisent le stockage dans le cloud Adobe dans le cadre de la révision et de l’approbation unifiées peuvent désormais joindre des fichiers image directement aux commentaires, ce qui permet de conserver les commentaires, le contexte et les visuels d’assistance dans un seul fil de commentaires traçable. Cela comble une lacune précédente où seules les organisations disposant d’un stockage Workfront hérité pouvaient joindre des images aux commentaires.

Tous les formats d’image de type média sont désormais pris en charge pour les organisations de stockage dans le cloud Adobe. (Les commentaires d’objet hérités continuent à prendre en charge les fichiers .jpg, .gif et .png uniquement.) Les fichiers autres que les images ne sont pas pris en charge dans les commentaires pour les objets de stockage cloud hérités ou Adobe.

Pour plus d’informations, voir [Mettre à jour le travail](/help/quicksilver/workfront-basics/updating-work-items-and-viewing-updates/update-work.md).

## Liaison de ressources de Experience Manager Assets à l’espace de stockage dans le cloud Adobe

>[!NOTE]
>
>Aperçu : 30 juillet 2026
>Version rapide de production : 13 août 2026
>Production pour tous : 22 octobre 2026

Si votre entreprise utilise l’espace de stockage Adobe, vous pouvez lier des ressources individuelles de Experience Manager Assets à n’importe quel objet Workfront prenant en charge les documents. Le contenu lié reste automatiquement synchronisé : les modifications apportées dans Experience Manager Assets apparaissent dans Workfront et vous pouvez extraire de nouvelles versions de ressources sans quitter Workfront.

La liaison est optimisée par le gestionnaire d’accès. Vous obtenez ainsi également des Recherche optimisée par l&#39;IA, des suggestions intelligentes, une analyse de résumés de campagne, etc. lors de la sélection de contenu.

Pour plus d&#39;informations, voir [Lier du contenu de Experience Manager Assets avec l&#39;espace de stockage Adobe](/help/quicksilver/review-and-approve-work/native-integrations/frame-io/use-aem-with-frame.md#link-content-from-experience-manager-assets).

<!--

## Approval workflow templates are private by default

>[!NOTE]
>
>Preview: July 30, 2026
>Production fast release: August 13, 2026
>Production for everyone: October 22, 2026

Approval templates are now private by default. Previously, every approval requester could see every template in the system, which made template lists long and hard to navigate. Now, a template is visible only to the user who created it, unless the creator shares it.

For more information, see:

* [Share a template](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/manage-approval-templates.md#share-a-template) in Manage approval templates
* [Create a document approval workflow](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/create-a-document-approval.md)

-->

