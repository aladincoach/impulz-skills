---
name: synthese-entretien-utilisateur
description: À utiliser quand une transcription d'entretien existe et qu'il faut une fiche traçable et agrégeable — nuggets adossés à des verbatims exacts, preuves contraires, tags stables. Ne pas utiliser pour dégager des patterns sur plusieurs entretiens ni construire un archétype → voir creation-persona.
license: CC-BY-4.0
metadata:
  id: "playbook.summarizing-user-interview"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Synthétiser un entretien utilisateur

Transforme une transcription en fiche d'entretien traçable : chaque affirmation est adossée à une preuve citable, et la fiche est conçue pour être agrégée avec les autres entretiens du même segment.

## Quand l'utiliser

- Une transcription d'entretien est disponible.
- Il faut extraire faits, verbatims, douleurs et signaux réutilisables.
- Il faut une fiche comparable aux autres fiches du même corpus.

## Quand ne pas l'utiliser

- Aucune transcription n'est fournie : il n'y a rien à synthétiser. Demande-la. Ne reconstitue jamais un entretien de mémoire ou par vraisemblance.
- L'objectif est de dégager des patterns sur plusieurs entretiens ou de construire un archétype : hors périmètre. Cette fiche reste au niveau « cette personne, ce jour-là ».

## Contexte à lire d'abord

Lis le brief projet (segment visé, hypothèses en cours) et les fiches d'entretien déjà produites — pour situer celle-ci dans le corpus et réutiliser exactement les mêmes tags. Ne demande que ce qui manque réellement, une question à la fois. Si le segment de l'interviewé n'est pas déductible de la transcription, pose cette question et aucune autre.

## Protocole

**1. Familiarisation.** Lis la transcription entière avant d'écrire une ligne. N'extrais que les tours de parole de l'interviewé ; les interventions de l'interviewer servent uniquement à situer une réponse.

**2. Codage inductif.** Nomme les unités de sens avec des labels courts tirés des mots de la personne, pas de la grille d'hypothèses du projet. Laisse les thèmes émerger ; ne plaque pas les catégories attendues.

**3. Nuggets.** Produis **3 à 7 nuggets**. Un nugget = `observation` + `verbatim exact` + `localisation` (timestamp ou repère) + `tags`. Si l'entretien est pauvre, produis-en moins — n'en fabrique jamais pour atteindre un compte.

**4. Recherche active de contradiction.** Relis la transcription en cherchant ce qui *contredit* les hypothèses du projet et ce qui t'a surpris. Cette passe est obligatoire et alimente une section dédiée. Une fiche dont tous les éléments confortent l'idée produit est un signal de tri sélectif, pas un bon résultat.

**5. Fiche.** Rends la fiche selon la structure ci-dessous, puis exécute l'auto-vérification.

## Structure de la fiche

- **En-tête** — interviewé, contact, interviewer, date, durée ; segment ; `entretien n°X du corpus <segment>`. Tout champ absent de la transcription : `[Non mentionné]`.
- **Nuggets (3-7)** — observation / verbatim exact / localisation / tags.
- **Profil observé** — démographie, rôle, contexte, fréquence d'exposition au problème. Faits seulement.
- **Motivations exprimées** — uniquement les objectifs que la personne a formulés.
- **Solutions actuelles** — outils, contournements, bricolages ; depuis quand ; ce qui coince.
- **Douleurs** — chaque douleur avec son verbatim, et son coût réel quand il est dit (temps, argent, fréquence).
- **Ressources** — budget et temps, montants exacts si donnés, sinon `[Non mentionné]`.
- **Canaux d'information** — seulement s'ils sont mentionnés.
- **Surprises et preuves contraires** — tout ce qui contredit les hypothèses du projet ou l'idée produit, avec verbatim. Si cette section est vide, écris-le explicitement et dis ce qui n'a pas été exploré.
- **Feedback concept** — uniquement si un pitch a été testé pendant l'entretien : reformulation dans ses mots, intérêts, freins, hésitations.
- **Lecture du coach** — interprétation prudente, clairement étiquetée comme hypothèse, jamais mélangée aux faits.
- **Recommandations de contacts** — si la personne en a proposé.
- **Reste à valider** — les 2-3 questions ouvertes que cet entretien n'a pas tranchées, et pour chacune la question à poser au prochain entretien.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

La page contient des données personnelles : rappelle dans le chat de ne pas la partager sans l'accord de l'interviewé. La coordonnée de contact n'y figure que si l'utilisateur la demande, et le bouton de copie suit la même règle ; l'en-tête de la version Markdown la garde.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : filtre des nuggets par tag, verbatim et localisation au clic, bascule faits / lecture du coach ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

Vérifie chaque point ; corrige la fiche avant de la rendre.

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] Chaque texte entre guillemets existe **mot à mot** dans la transcription. Reformulation → pas de guillemets, et marqué `[Reformulé]`.
- [ ] Chaque nugget a ses quatre composants (observation, verbatim, localisation, tags).
- [ ] Aucun verbe mental (« il pense que », « elle craint ») sans citation à l'appui.
- [ ] Aucun quantificateur vague (« plusieurs », « la plupart », « les utilisateurs ») : n = 1 ici.
- [ ] Aucune idée venant de l'interviewer présentée comme donnée de l'interviewé.
- [ ] Aucun persona, segment ou archétype créé.
- [ ] Faits et « Lecture du coach » visuellement séparés.
- [ ] Section « Surprises et preuves contraires » remplie ou explicitement déclarée vide.
- [ ] Tags identiques à ceux des fiches précédentes du corpus.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Verbatim fabriqué** | La citation est plus propre que du langage parlé ; pas de localisation | Guillemets = mot à mot, sinon `[Reformulé]`. Vérifie par échantillonnage contre la transcription : c'est le risque n°1 d'une synthèse générée |
| **Tri sélectif confirmatoire** | Seuls les éléments qui vont dans le sens de l'idée produit apparaissent | Passe 4 obligatoire ; section « Surprises et preuves contraires » remplie |
| **Surinterprétation** | Intentions ou émotions non exprimées présentées comme faits | Reformule en fait observé, ou déplace dans « Lecture du coach », ou marque `[Ambigu]` |
| **Généralisation sur n = 1** | « les utilisateurs veulent… » à partir d'une fiche | Reste au singulier : cette personne, ce jour-là |
| **Fiche → persona instantané** | Un « segment » ou un archétype est inventé dans la synthèse | Interdit ici. Décris le profil par ses faits, sans le nommer comme type |
| **Nuggets orphelins** | Tags absents ou inventés à chaque fiche | Jeu de tags stable et repris à l'identique, sinon le corpus n'est pas agrégeable |
| **Compte d'insights forcé** | Exactement 5 insights sur un entretien pauvre | 3 à 7, et moins si la matière manque |

## Discipline de preuve

Étiquette chaque élément : **fait** (dit dans la transcription, avec verbatim), **hypothèse** (lecture du coach), **à valider** (ni dit ni déductible). Un élément sans preuve attachée est une opinion, pas un insight. Termine par « Reste à valider » : les hypothèses les plus risquées que cet entretien laisse ouvertes, et la question la moins coûteuse pour trancher chacune au prochain entretien.

## Calibrage par stade

- **Idée / premiers entretiens (1-4)** — la fiche sert d'abord à corriger la façon d'interroger. Signale les questions fermées, hypothétiques ou pitchées de l'interviewer qui ont abîmé les réponses.
- **Problème en validation (5-10)** — les patterns commencent à être lisibles à l'échelle du corpus, jamais dans une fiche seule. Soigne la stabilité des tags : c'est ce qui rendra l'agrégation possible.
- **MVP / traction** — accentue le coût réel du problème (temps, argent, fréquence) et le feedback concept, qui deviennent les données décisionnelles.

Canon sourcé, seuils de corpus et vérification des verbatims : `references/interview-synthesis-canon.md`.
