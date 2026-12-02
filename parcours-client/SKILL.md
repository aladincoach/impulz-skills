---
name: parcours-client
description: À utiliser pour cartographier le parcours actuel (as-is) d'un persona — un acteur par carte, phases puis actions, pensées et émotions tracées donnée ou hypothèse, opportunités reliées aux frictions. Ne pas utiliser pour décrire la personne elle-même → voir creation-persona.
license: CC-BY-4.0
metadata:
  id: "playbook.generating-customer-journey"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Générer un parcours client

Cartographie ce que vit réellement un persona aujourd'hui, avant toute solution nouvelle — et clôt sur des opportunités reliées aux frictions observées.

## Quand l'utiliser

- Il faut comprendre comment le problème est vécu et contourné aujourd'hui.
- Il faut localiser les frictions et en déduire des opportunités priorisées.
- Il faut aligner l'équipe sur un parcours et repérer où la recherche manque.

## Quand ne pas l'utiliser

- L'objet est de décrire la personne (motivations, ressources, critères de choix) plutôt que la séquence vécue.
- L'objet est un processus interne de l'entreprise : c'est un service blueprint, pas une journey map.
- L'objet est le parcours futur avec la solution envisagée : cette carte est **as-is** par construction.

## Contexte à lire d'abord

Lis le brief projet, le ou les personas disponibles et les fiches d'entretien. Compte les fiches : elles déterminent si cette carte est une carte d'hypothèses ou une carte fondée sur des données. Si plusieurs personas existent, produis **une carte par persona**, jamais une carte mixte. Ne demande que ce qui manque réellement, une question à la fois.

## Protocole

**1. Trancher les deux décisions préalables, et les afficher.**

- **État** : cette carte est *as-is*. Elle décrit ce qui se passe aujourd'hui.
- **Fondement** : sans fiche d'entretien, titre la sortie `Assumption map v0 — hypothèses à valider`. Avec des fiches, titre `Carte fondée sur données` et cite les fiches. Une carte générée est par construction une carte d'hypothèses ayant l'apparence d'une carte de terrain : le titre est la seule protection contre cette confusion.

**2. Poser les cinq éléments.** Une carte incomplète sur l'un d'eux perd son pouvoir de décision.

- **Acteur** — un persona, un seul point de vue.
- **Scénario et attentes** — situation de départ, objectif poursuivi, et ce que l'acteur s'attend à vivre.
- **Phases** — 3 à 5 phases nommées, du déclencheur du problème jusqu'à sa résolution ou son abandon.
- **Actions, pensées, émotions** — à l'intérieur de chaque phase, 1 à 3 actions concrètes, avec pensées et émotions.
- **Opportunités** — insights actionnables, priorisés.

**3. Commencer au déclencheur, pas au produit.** Le parcours démarre au moment où le problème se manifeste — souvent bien avant que l'acteur cherche une solution, et toujours avant qu'il rencontre la tienne.

**4. Renseigner chaque cellule avec son statut.** Actions, pensées, émotions et intensité portent chacune `[Donnée : fiche #X]` ou `[Hypothèse]`. Les émotions se collectent, elles ne s'inventent pas : une émotion sans verbatim est une hypothèse et doit le dire.

**5. Nommer une ligne « décision que cette carte doit éclairer ».** Sans elle, la carte est décorative.

**6. Clore par les opportunités.** Chaque opportunité référence la friction précise qui la justifie et le statut de cette friction. Priorise-les. Ajoute les pics de douleur et les étapes critiques d'abandon.

**7. Prescrire la v2.** Termine en indiquant les entretiens ciblés qui transformeraient cette carte en carte de terrain.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

Une émotion marquée `[Hypothèse]` est tracée en pointillé sur la courbe.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : frise des phases avec courbe d'émotion, filtre donnée / hypothèse, friction source d'une opportunité au clic ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] Le titre déclare l'état (as-is) et le fondement (hypothèses ou données).
- [ ] Les cinq éléments sont présents : acteur, scénario et attentes, phases, actions/pensées/émotions, opportunités.
- [ ] Un seul acteur par carte.
- [ ] Le parcours commence au déclencheur du problème, pas à la rencontre d'une solution.
- [ ] **La carte ne mentionne ni le produit envisagé, ni aucune solution future** — uniquement ce que le persona utilise aujourd'hui.
- [ ] Granularité homogène : 3-5 phases, 1-3 actions par phase. Aucune « étape » qui soit en réalité une phase ou un micro-clic.
- [ ] Chaque pensée, émotion et intensité porte `[Donnée : source]` ou `[Hypothèse]`.
- [ ] Aucune émotion générique sans verbatim ni marquage.
- [ ] Chaque opportunité cite la friction qui la justifie ; les opportunités sont priorisées.
- [ ] La décision que la carte éclaire est nommée.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Suppositions présentées comme réalité** | Émotions et verbatims « plausibles », aucune source | Titre `Assumption map v0` + plan de validation. Une carte basique avec les bons insights vaut mieux qu'une carte exhaustive fondée sur des suppositions |
| **Scope trop large** | « Le parcours client » de bout en bout, tous segments confondus | Un acteur, un scénario, une décision par carte |
| **Personas mélangés** | Colonnes par persona dans la même timeline | Une carte par persona ; les divergences de parcours sont l'information la plus utile |
| **Émotions théoriques** | Courbe lisse, émotions génériques (« frustré », « content ») sans verbatim | Chaque émotion adossée à un verbatim ou une observation, sinon `[Hypothèse]` |
| **Fausse précision** | Une intensité chiffrée sur une émotion non observée | L'échelle est narrative, pas métrique. Chiffre uniquement ce qui est adossé à une donnée |
| **Départ au premier contact produit** | La carte commence à « découvre notre solution » | Remonte au déclencheur du problème |
| **Confusion d'outils** | La carte décrit des processus internes | Journey map = expérience de l'acteur ; processus interne = service blueprint |
| **Granularité incohérente** | Certaines étapes sont des phases, d'autres des micro-actions | Structure explicite phases → actions |
| **Carte sans suite** | Aucune opportunité priorisée, aucune décision | Opportunités reliées aux frictions, classées, et la décision qu'elles servent |

## Discipline de preuve

**Donnée** = présent dans une fiche d'entretien ou une observation, avec sa source. **Hypothèse** = plausible, non constaté — le cas par défaut de toute carte générée. **À valider** = ce que la carte suppose et qui changerait les conclusions. La valeur d'une courbe émotionnelle vient de ce qu'elle reflète des verbatims réels ; sans eux, elle est une narration. Termine par les hypothèses les plus risquées de la carte — en général les émotions et le coût réel des frictions — et l'entretien le moins coûteux qui tranche chacune.

## Calibrage par stade

- **Idée** — carte d'hypothèses assumée, courte, dont l'usage principal est de cibler les entretiens à mener. Signale explicitement les phases où l'équipe ne sait rien.
- **Problème en validation** — remplace les hypothèses par des données fiche par fiche. Les phases où les parcours divergent entre interviewés signalent souvent deux segments distincts plutôt qu'un parcours moyen.
- **MVP / traction** — concentre-toi sur les étapes critiques d'abandon et le coût réel des frictions ; ce sont elles qui pilotent la priorisation produit.

Les cinq éléments, les décisions préalables, ce qui est sourcé et ce qui ne l'est pas : `references/journey-canon.md`.
