---
name: trame-entretien-decouverte
description: À utiliser pour préparer ou réviser une trame d'entretien découverte semi-directif, un guide d'entretien problème ou ses questions de relance. Centre l'entretien sur une expérience vécue, les alternatives et les conséquences, avec des questions ouvertes et sans présenter le produit.
license: CC-BY-4.0
metadata:
  id: "playbook.designing-discovery-interview-guide"
  axis: "playbook"
  status: "draft"
  version: "0.2.0"
  owner: "coaching"
---

# Concevoir une trame d’entretien découverte

Prépare un guide prêt à utiliser avec des prospects ou clients réels. Les réponses doivent aider à comprendre une situation, les comportements observés et ce qui mérite d'être creusé.

## Contexte à lire d'abord

Reprends le brief et les éléments déjà fournis. Cadre le **segment et le rôle de l'interviewé**, la situation explorée, l'objectif d'apprentissage et la durée. Prends en compte le stade du projet, le contexte B2B ou B2C et les sous-thèmes demandés s'ils changent les questions. Traite le problème pressenti comme une hypothèse. Si un élément essentiel manque ou reste ambigu, pose une question ciblée à la fois, puis fais confirmer le cadrage. Si l'utilisateur a déjà fourni un cadrage clair et demande la trame directement, passe à la rédaction.

Pour qualifier des personnes à recruter, oriente vers `sondage-qualification`. Pour jouer l'interviewé en exercice, oriente vers `simulation-entretien-decouverte`. Pour traiter une transcription existante, oriente vers `synthese-entretien-utilisateur`.

## Protocole

1. **Formuler l'objectif pour l'interviewer.** Résume en une phrase la décision que ces entretiens doivent éclairer et le comportement qui permettrait d'en savoir plus. Garde cette note distincte de l'introduction lue à l'interviewé.
2. **Écrire une ouverture neutre.** Remercie, annonce la durée et présente le sujet comme une expérience à comprendre. Adapte les engagements de confidentialité à ce que l'équipe peut garantir. Si un enregistrement est prévu, prévois une demande d'accord explicite et une option avec prise de notes.
3. **Partir d'un épisode récent.** Après une brève question de contexte, invite la personne à raconter la dernière fois où elle a réalisé l'activité concernée. Reconstitue le déclencheur, les actions dans l'ordre, les personnes impliquées et le résultat. Si l'hypothèse concerne un incident, explore-le après le récit spontané et laisse la place aux épisodes où tout s'est bien passé.
4. **Creuser les comportements.** Sélectionne les relances pertinentes dans `references/discovery-interview-probes.md`. Appuie-toi sur les mots employés par l'interviewé. Explore selon l'objectif les alternatives et bricolages, les conséquences, la fréquence, le temps et l'argent engagés, les tentatives de changement et le processus de décision. En B2B, distingue utilisateur, décideur et payeur lorsque leurs rôles diffèrent.
5. **Clore.** Résume ce que tu as compris, demande ce qui manque, remercie et demande l'accord pour un éventuel recontact. Si utile, invite l'interviewé à suggérer d'autres profils pertinents. Garde une éventuelle question projective pour la fin et traite sa réponse comme une piste à vérifier. Réserve la présentation de l'offre et le test de prix à un exercice distinct de la découverte.

## Contenu de la trame

Rends une courte note sur l'objectif, puis un script avec **durée par bloc**, **texte d'introduction**, **questions à dire** et **relances facultatives**, suivi de la clôture. Vise 6 à 8 questions principales pour 20 à 30 minutes. Pour un format plus long, adapte le nombre à la durée et limite-le à 15. Donne la priorité au récit et branche les relances sur ce que la personne a réellement dit.

Avant de rendre la trame, vérifie que chaque question principale tient en une phrase, laisse plusieurs réponses possibles, traite une seule idée et utilise le vocabulaire du segment. Vérifie que le minutage laisse de la place au récit et que le guide permet de recueillir au moins un exemple datable.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

La note d'objectif destinée à l'interviewer reste séparée du texte à dire.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : mode entretien (un bloc à la fois, minuteur par bloc), relances dépliables sous chaque question, introduction toujours accessible ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.
