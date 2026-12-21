---
name: slack-doc-request
description: Gérez une demande de documentation qui arrive comme n’importe quel thread ou message Slack - résumez le thread, puis (si l’utilisateur le souhaite) mettez à jour les articles d’aide appropriés sur une branche nommée « writer » et créez un problème dans le projet Workfront de demandes de documentation affecté au writer qui a exécuté cela. À utiliser lorsque l’utilisateur partage un lien Slack ou un thread collé et dit quelque chose comme « créer un problème pour ceci » ou « mettre à jour la documentation et créer un problème ».
source-git-commit: 2de31b51c8f4221f6ddfb2df776c8517ddd3a786
workflow-type: tm+mt
source-wordcount: '1505'
ht-degree: 0%
---

# Demande de documentation Slack

Il s&#39;agit d&#39;une commande (`.claude/commands/slack-doc-request.md`), et non d&#39;une compétence. Lorsque l’utilisateur pointe dessus, lisez ce fichier et suivez-le directement.

Gère une demande de documentation provenant d’un thread ou d’un message Slack (pas seulement un modèle de demande fixe). Résumez la demande, mettez éventuellement à jour la documentation, puis soulevez un problème de tracking dans Workfront.

Cette commande ne crée pas de notes de mise à jour et ne crée pas de tâche sur un formulaire personnalisé. Cela crée un problème simple avec un résumé et le lien Slack dans la description.

## Étape 1 : identifier le rédacteur

Les rédacteurs sont **Courtney**, **Alina**, **Lisa** et **Becky**. Déterminez qui exécute cette commande ; ne supposez pas.

1. Appelez `insights_get_current_user` et faites correspondre le nom renvoyé à l&#39;un des quatre auteurs. Utilisez le prénom de l&#39;auteur à partir de maintenant.
2. Si cela est ambigu ou échoue, effectuez une vérification croisée avec l’utilisateur Slack (profil de l’utilisateur Slack connecté).
3. Si l’utilisateur ne peut toujours pas être associé à l’un des quatre, demandez qui exécute ceci. Ne devine pas.

Conservez le prénom du rédacteur (`{Writer}`) et l’ID utilisateur Workfront. Ils sont utilisés pour :

* le nom de la branche (étape 4)
* le texte de l&#39;indicateur `CHECK ME` (étape 5)
* la personne désignée pour l’événement (étape 6)

## Étape 2 : obtenir les détails de la requête

Si un lien Slack vous est fourni, analysez les propriétés `channel_id` et `message_ts` de l’URL et récupérez le thread (`slack_read_thread`, ou `slack_get_thread_replies` s’il s’agit de l’outil connecté - essayez les deux si l’un d’eux échoue). Conservez le lien permanent du thread : il figure dans la description du problème.

Les connexions Slack dans cet environnement sont fragiles. Si une récupération échoue :

* Réessayez une fois.
* Si l’opération échoue toujours, indiquez clairement à l’utilisateur ou à l’utilisatrice que la récupération a échoué et demandez-lui de coller directement le contenu du thread. Ne devinez pas le contenu et n&#39;abandonnez pas en silence.

Comme le thread n&#39;a pas de modèle fixe, lisez l&#39;ensemble du thread (y compris les réponses) et écrivez un court résumé :

* **Ce qui est demandé** - la fonctionnalité, la modification ou le problème, en une ou deux phrases.
* **Détails clés** : libellés exacts de l’interface utilisateur, noms des champs, étapes, comportement et points spécifiques que le demandeur souhaite aborder. Incluez uniquement ce que le thread dit réellement.
* **Timing** - Toute version ou date d&#39;échéance mentionnée. Si ce n&#39;est pas le cas, disons qu&#39;il n&#39;y en a pas eu.
* **Questions ouvertes** - tout ce qui n&#39;est pas clair ou est en conflit dans le thread.

Si le thread renvoie à une spécification du wiki Confluence, récupérez-la (`get_wiki_content`) avant d&#39;écrire quoi que ce soit, et préférez-la au texte Slack pour les détails techniques. Si le connecteur wiki n’est pas disponible (401), dites-le et continuez à partir du contenu Slack. N&#39;inventez pas de détails pour combler le vide.

Affichez le résumé à l’utilisateur ou à l’utilisatrice avant de continuer, en quelques lignes, afin qu’il ou elle puisse le corriger.

## Étape 3 : Demander ce que veut l’utilisateur

Demandez à l’utilisateur ce qu’il souhaite. Utilisez l’outil de question s’il est disponible :

* **Modifications de la documentation plus un problème** - mettez à jour les articles d’aide sur une nouvelle branche, puis créez le problème.
* **Uniquement le problème** - ne touchez pas au référentiel. Passez à l’étape 6.

Ne présume pas. Demandez à chaque fois, même si le thread semble avoir besoin de mises à jour de documents.

S’ils choisissent de modifier la documentation, posez une deuxième question sur la manière dont ils souhaitent réviser les modifications :

* **Approuver chaque modification** - Affichez l&#39;ancien et le nouveau texte proposé pour chaque fichier et attendez l&#39;approbation avant de le modifier.
* **Apportez les modifications et ajoutez des commentaires CHECK ME** - apportez les modifications directement, et ajoutez un commentaire `CHECK ME` (voir Étape 5) là où quelque chose nécessite une révision ou une confirmation du rédacteur.

Mémorisez la réponse et utilisez-la à l’étape 5.

## Étape 4 : créer une branche (modifications de la documentation uniquement)

Avant de toucher des fichiers, créez une branche Git et extrayez-la. Branche de la branche par défaut actuelle (`main`), et non de la branche qui est extraite.

Si l’utilisateur a déjà créé et nommé une branche, utilisez-la à la place.

Nommez la branche `{writer}-{short-kebab-case-description}`, où `{writer}` est le prénom en minuscules de l’étape 1 et la description est dérivée de la requête (par exemple `courtney-share-automations`, `alina-webhook-update`). Soyez bref - quelques mots.

Si l’arborescence de travail n’est pas propre avec des modifications non validées provenant d’un travail non lié, arrêtez-vous et informez l’utilisateur ou l’utilisatrice plutôt que de la survoler. Sous Windows, les différences de fin de ligne peuvent donner l&#39;impression que presque tous les fichiers sont modifiés. Consultez `git diff --ignore-cr-at-eol --stat` avant de décider que l&#39;arborescence n&#39;est pas propre.

Cette commande ne valide, ne transmet ni n’ouvre une demande d’extraction. L&#39;utilisateur examine et fait tout cela.

## Étape 5 : mise à jour de la documentation (modifications de la documentation uniquement)

Suivez les règles permanentes de ce référentiel (`CLAUDE.md` / `AGENTS.md`) :

* **Rechercher d&#39;abord les articles candidats.** Recherchez `help/` pour les articles existants dont le contenu peut tenir et affichez une liste courte avec un motif d&#39;une ligne chacun. Demandez à l&#39;utilisateur où il doit se trouver avant de rédiger. Ne suggérez un nouvel article que s’il n’est pas adapté.
* **Mode de révision.** Utilisez la réponse de l’étape 3 :
  * **Approuver chaque modification :** Pour chaque fichier d&#39;aide `.md`, afficher l&#39;ancien et le nouveau texte et ce que vous prévoyez de modifier, puis attendre l&#39;approbation explicite avant de modifier.
  * **Apportez les modifications et ajoutez des commentaires CHECK ME :** l&#39;utilisateur a renoncé à la proposition avant modification pour cette exécution. Effectuez les modifications directement, un article à la fois, et ajoutez un commentaire `CHECK ME` (format ci-dessous) à côté de tout ce qui nécessite l&#39;examen du rédacteur : des détails non confirmés, un jugement sur la formulation ou l&#39;emplacement, et tout ce que vous avez déduit plutôt que de lire dans la source. Résumez ensuite chaque modification dans votre réponse afin que l’utilisateur puisse examiner la différence.
* Appliquez les normes de qualité d&#39;écriture du référentiel à tout ce que vous écrivez, et faites correspondre la structure de l&#39;article environnant, les niveaux de titre et la terminologie.

Règles supplémentaires pour cette commande :

* N’inventez pas de détails techniques (noms de champ exacts, portées d’autorisation, étapes) qui ne figurent pas dans le thread Slack ou la spécification liée. Si un élément n’est pas confirmé, signalez-le avec un commentaire HTML qui utilise le nom du rédacteur **en cours d’exécution en majuscules** : `<!-- COURTNEY CHECK ME: confirm the exact permission scope before publishing -->`, `<!-- ALINA CHECK ME: ... -->`, `<!-- LISA CHECK ME: ... -->`, `<!-- BECKY CHECK ME: ... -->`. N&#39;utilisez jamais le nom d&#39;un autre auteur et n&#39;utilisez jamais de légende visible. Il ne doit pas s’afficher sur la page publiée.
* **Indicateurs et tableaux :** les commentaires HTML ne fonctionnent pas dans un tableau. Si un indicateur appartient à une ligne ou à une cellule de tableau, placez le commentaire sur sa propre ligne immédiatement **après le tableau** et nommez la ligne ou la cellule à laquelle il fait référence, par exemple `<!-- BECKY CHECK ME: "Scopes" row - confirm the default value -->`.
* Pour créer un tout nouveau fichier d&#39;article, suivez les conventions de ce référentiel : aucun `exl-id`/`TQID` fabriqué dans frontMATTER, et convertissez le fichier en CRLF/sans nomenclature après l&#39;avoir créé (l&#39;outil `Write` est défini par défaut sur LF).
* Connectez toute nouvelle page dans chaque fichier de navigation applicable, et pas seulement un : le gabarit `TOC.md` de la zone de produit (qui génère la navigation publiée) et tout index ou page de destination intégré au contenu qui renvoie à des articles de ce type. Confirmez que l’entrée se trouve au même niveau d’imbrication que ses articles frères les plus proches dans chacun.
* Les articles existants utilisent les terminaisons de ligne CRLF. L’outil `Edit` peut échouer lors de correspondances multilignes dans des fichiers CRLF. Par conséquent, effectuez des modifications multilignes avec un script qui lit et écrit des octets et convertit `\n` en `\r\n`, puis confirmez avec `git diff --ignore-cr-at-eol --stat` que seules les lignes prévues ont été modifiées.
* Si l’utilisateur partage une capture d’écran, utilisez-la pour confirmer les libellés exacts et résoudre les indicateurs `CHECK ME` ouverts. Il s’agit uniquement de documents de référence qui ne sont pas intégrés à l’article, sauf si l’utilisateur le dit.
* Laissez toutes les modifications non validées. Ne jamais exécuter `git commit` ou `git add`, même s&#39;il est demandé à la mi-tâche de « terminer ».

## Étape 6 : création du problème Workfront

Projet : `https://experience.adobe.com/#/@adobeinternalworkfront/so:hub-Hub/workfront/project/556dcacc004cf72bceea638467cdc2e0/tasks`, ID `556dcacc004cf72bceea638467cdc2e0`. Confirmez qu’il est résolu (par exemple avec `insights_summarize_object` ou `insights_find_workfront_data`) avant de créer le problème. Si ce n’est pas le cas, arrêtez-vous et informez l’utilisateur ou l’utilisatrice.

Créez un **événement** (objectType `issue`), et non une tâche. Avant l’appel de création, appelez `read_workflow_docs` avec `workfront://tools/create-any-object` et `workfront://knowledge/issue/create`.

| Champ | Valeur |
|---|---|
| `name` | `{Writer} - {short request title}` |
| `projectID` | `556dcacc004cf72bceea638467cdc2e0` |
| `assignedToID` | l’identifiant utilisateur du rédacteur de l’étape 1 (la personne qui a exécuté cette commande) ; |
| `description` | voir ci-dessous |

Il n’existe aucun formulaire personnalisé de documentation du produit. Par conséquent, ne définissez pas `categoryID`, de dates d’aperçu, de contraintes, de notes de mise à jour ou de champs `DE:`. Ne définissez pas de parent.

Le `description` contient :

1. Résumé de l’étape 2 (ce qui est demandé, détails clés, calendrier, questions ouvertes).
2. Un lien vers le thread Slack.
3. Uniquement si des modifications de document ont été apportées : le nom de la branche et le chemin relatif au référentiel de chaque article créé ou modifié (un par ligne, avec `(new)` après les nouveaux articles et les fichiers de table des matières ou d’index inclus). Dites clairement que les changements ne sont pas engagés.

Conservez la description sous 4 000 caractères. Si le résumé est trop long, raccourcissez-le et indiquez dans la description que la requête complète se trouve dans le thread Slack.

## Étape 7 : confirmer à l’utilisateur ou à l’utilisatrice

Signalez simplement :

* Qui vous avez identifié comme rédacteur et comment il l’a fait (utilisateur de Workfront, vérification Slack ou ce que l’utilisateur vous a dit).
* Le nom du problème, l’URL et les champs que vous avez définis, y compris la personne désignée.
* Si des modifications de document ont été apportées : le nom de la branche, les fichiers que vous avez modifiés et ceux que vous avez ajoutés, et le fait que rien n’est validé, transmis ou ouvert en tant que demande d’extraction.
* Si seulement le problème était demandé : qu’aucune modification de branche ou de document n’ait été apportée.
* Tout ce dont vous n&#39;étiez pas entièrement sûr : Slack ou le wiki inatteignable, un article cible ambigu, une correspondance de rédacteur floue, ou tout détail signalé au lieu d&#39;être deviné.
