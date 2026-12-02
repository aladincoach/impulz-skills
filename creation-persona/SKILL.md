---
name: creation-persona
description: À utiliser pour construire un persona de travail — type déclaré (proto ou qualitatif), chaque attribut tracé observé ou supposé, Job-to-be-Done comme colonne vertébrale, comportement plutôt que démographie, et critères d'invalidation. Ne pas utiliser pour synthétiser un entretien isolé → voir synthese-entretien-utilisateur.
license: CC-BY-4.0
metadata:
  id: "playbook.generating-persona"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Générer un persona

Produit un persona dont chaque attribut porte son statut épistémique, et qui se termine par ce qui l'invaliderait — un instrument de discovery, pas un poster.

## Quand l'utiliser

- Il faut formaliser une cible pour décider (priorisation produit, messaging, canal).
- Des fiches d'entretien existent et doivent être agrégées en archétype.
- Il faut expliciter et rendre testables les hypothèses de l'équipe sur sa cible.

## Quand ne pas l'utiliser

- Une seule transcription d'entretien est à traiter : c'est une synthèse d'entretien, pas un persona. Un entretien est un échantillon de 1.
- L'objectif est de décrire le parcours vécu étape par étape plutôt que la personne.

## Contexte à lire d'abord

Lis le brief projet et **toutes les fiches d'entretien disponibles sur le segment**. Compte-les : ce nombre détermine le type de persona que tu as le droit de produire. Ne demande que ce qui manque réellement, une question à la fois. Module la profondeur selon ce que l'utilisateur demande, jamais la rigueur.

## Protocole

**1. Déclarer le type — première ligne de la sortie, obligatoire.**

- **Aucune fiche d'entretien** → titre `Proto-persona (hypothèses à valider)`. Ajoute que les proto-personas sont souvent une représentation inexacte des utilisateurs et qu'ils risquent de renforcer les croyances existantes de l'équipe. C'est un point de départ, jamais une base de décision.
- **≥ 5 fiches sur le même segment** → titre `Persona qualitatif`, et cite les fiches sources.
- **≥ 100 répondants d'enquête en plus du qualitatif** → `Persona statistique`. Rare et rarement nécessaire.

Ne franchis jamais un palier que les données ne portent pas.

**2. Ancrer sur le Job-to-be-Done.** Écris d'abord la situation, la motivation et le résultat attendu — le « job » pour lequel cette personne embaucherait une solution. Tout le reste du persona doit rester cohérent avec ce job.

**3. Construire le cœur comportemental.** Ces sections sont obligatoires : comportement actuel et contournements ; alternatives envisagées et critères de choix ; ressources réellement engagées (budget, temps) ; top 3 des douleurs avec exemples concrets ; freins et craintes à l'adoption.

**4. Réduire la démographie au strict utile.** Prénom, âge, localisation, CSP : à inclure **uniquement** si l'attribut change une décision produit, tarifaire ou de canal. Un attribut décoratif est retiré.

**5. Tracer chaque attribut.** Marque chaque élément `[Observé : fiche #X]` ou `[Hypothèse]`. Pas de signalement global en fin de fiche : le marquage est par attribut, sinon la distinction ne survit pas à la lecture.

**6. Vérifier la cohérence interne.** Aucune combinaison invraisemblable — budget contraint et comportement premium, faible maturité et outillage expert. Un persona incohérent ne décrit personne.

**7. Verbatims illustratifs.** 3 à 5 phrases à la première personne, sous un intitulé `Verbatims illustratifs — fictifs, non issus d'entretiens`. Chaque ligne préfixée `(fictif)`. Quand des fiches réelles existent, préfère des verbatims réels cités mot à mot avec leur source.

**8. Clore par « Validation et péremption ».** Trois questions d'entretien qui testeraient les hypothèses les plus risquées, ce qui invaliderait le persona, et une date de révision.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

Le type de persona reste la première ligne du livrable, avant la conclusion. Les verbatims fictifs gardent leur intitulé et leur préfixe `(fictif)` ; aucune photo.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : filtre observé / hypothèse sur chaque attribut, fiche source au clic, questions d'entretien copiables ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] Le type de persona est déclaré en première ligne et correspond au nombre réel de fiches disponibles.
- [ ] Chaque attribut porte `[Observé : source]` ou `[Hypothèse]`.
- [ ] Le Job-to-be-Done est explicite et tout le persona est cohérent avec lui.
- [ ] Le cœur comportemental est complet ; aucun attribut démographique décoratif ne subsiste.
- [ ] Aucun lien attribut → comportement affirmé sans preuve (ni CSP, ni genre, ni origine).
- [ ] Les verbatims inventés sont marqués `(fictif)` sous un intitulé qui l'annonce.
- [ ] Aucune incohérence budget / comportement / maturité.
- [ ] Le bloc « Validation et péremption » contient 3 questions, les critères d'invalidation et une date de révision.
- [ ] Si un second persona est produit, il diffère du premier par le **comportement**, pas par la démographie.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Fiction présentée comme donnée** | Ton assertif, aucune source citée | Titre `Proto-persona (hypothèses à valider)` + plan de validation. Un persona non falsifiable n'a aucune validité démontrable |
| **Démographie décorative** | Prénom, âge, hobbies détaillés sans lien avec le problème | Ne garde que ce qui change une décision |
| **Sur-spécification** | Longue liste d'attributs très précis | Chaque attribut ajouté agit comme un filtre d'intersection : plus la description cumule d'attributs, moins elle correspond à des personnes réelles. Élague |
| **Chambre d'écho** | Le persona ressemble trait pour trait aux intuitions du fondateur | Confronte à ≥ 5 entretiens réels avant toute décision fondée dessus |
| **Stéréotype** | Un attribut social est corrélé sans preuve à un comportement | Vérifie chaque lien ; supprime s'il n'est pas sourcé. Risque spécifique et documenté des personas générés |
| **Verbatim fabriqué non marqué** | Citations à la première personne indiscernables de données d'entretien | Préfixe `(fictif)`. Une citation inventée qui entre dans le corpus le contamine définitivement |
| **Persona figé** | Aucune date, jamais révisé | Date de création, date de révision, critères d'invalidation |
| **Trop de personas** | Un persona par segment marketing imaginable | Fusionne tout couple sans différence comportementale actionnable |

## Discipline de preuve

**Observé** = présent dans une fiche d'entretien ou une donnée citable, avec sa source. **Hypothèse** = plausible mais non constaté. **À valider** = ce que le persona suppose et qui déciderait de sa justesse. Un persona généré est un générateur d'hypothèses, jamais une source de connaissance : aucune preuve à ce jour qu'un persona entièrement produit par un modèle vaille un persona issu d'entretiens. Termine par les trois hypothèses les plus risquées et, pour chacune, la question d'entretien la moins coûteuse qui la tranche.

## Calibrage par stade

- **Idée** — proto-persona assumé, court, tourné vers le recrutement d'interviewés : ce qui compte est de rendre les hypothèses testables, pas de décrire finement une personne.
- **Problème en validation** — bascule en persona qualitatif dès 5 fiches sur le segment. Chaque attribut passe de `[Hypothèse]` à `[Observé]` ou disparaît.
- **MVP / traction** — accentue critères de choix, freins à l'adoption et ressources engagées ; c'est ce qui pilote pricing et messaging. Compare le persona aux utilisateurs réels et révise-le.

Typologie NN/g, seuils de données, critique académique et sources : `references/persona-canon.md`.
