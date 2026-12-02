---
name: revue-pitchdeck
description: À utiliser pour auditer un pitchdeck slide par slide et le réécrire — grille de format basculée selon deck présenté à l'oral ou deck envoyé, test des trois minutes, cohérence des chiffres inter-slides, recommandations priorisées. Ne pas utiliser pour un scoring façon comité d'investisseurs → voir evaluation-deck-ba.
license: CC-BY-4.0
metadata:
  id: "playbook.evaluating-a-pitchdeck"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Évaluer un pitchdeck

Audite un deck sur la grille correspondant à son usage réel, puis propose une version améliorée slide par slide. Les normes du deck envoyé et du deck présenté sont opposées : appliquer l'une à l'autre produit des recommandations fausses.

## Quand l'utiliser

- Un deck existe et doit être retravaillé dans sa forme et son déroulé.
- Il faut savoir quelles slides coupent, fusionnent ou remontent.
- Il faut une version améliorée, slide par slide.

## Quand ne pas l'utiliser

- Il s'agit de savoir si le dossier passerait un comité : c'est un exercice de notation sur le fond, pas d'audit de support.
- Aucun deck n'est fourni : demande-le, ne l'invente pas.

## Contexte à lire d'abord

Lis le brief projet et le deck. **Une question est déterminante avant tout audit** : le deck est-il **ENVOYÉ** (lu seul) ou **PRÉSENTÉ à l'oral** ? Pose-la si elle n'est pas déductible. Puis, si nécessaire et une par une : durée de présentation, audience, stade du projet, objectif.

## Protocole

**1. Choisir la grille de format.** Elle découle entièrement de l'usage.

| Critère | Deck **PRÉSENTÉ** | Deck **ENVOYÉ** |
|---|---|---|
| Volume | 10-12 slides | ~15-20 pages |
| Densité | ≤ 15 mots par slide | ~50 mots par slide |
| Taille de police | ≥ 30 pt | lisible à l'écran |
| Auto-suffisance | non — l'oral porte le récit | **oui** — il se lit sans commentaire |
| Table des matières | non | non |

N'audite jamais un deck oral avec la grille de l'envoyé, ni l'inverse. Annonce la grille retenue.

**2. Test des trois minutes.** Simule la lecture d'un analyste pressé : c'est l'ordre de grandeur réel du temps accordé à un deck. En trois minutes, que comprend-on de la raison d'être, de la traction et de l'équipe ? Ces sections sont les plus lues — vérifie qu'elles sont trouvables et solides avant tout le reste.

**3. Audit de structure.** Vérifie :

- une **raison d'être en une phrase déclarative** dès la première slide — la mission, pas la fonctionnalité du moment ;
- la présence des sections non négociables : problème, solution et produit, marché, modèle économique, concurrence, équipe, traction et jalons, demande ;
- le **positionnement précoce** du produit, du « pourquoi maintenant » et de la traction quand elle existe ;
- l'absence de table des matières ;
- **un message par slide** ; sur l'ensemble du deck, viser 5 à 7 idées mémorisables — pas plus. On ne retient pas dix concepts d'une réunion.

**4. Test de cohérence des chiffres — avant tout jugement de forme.** Cherche activement les contradictions entre slides :

- le panier moyen ou prix affiché est-il le même partout, et réconciliable avec l'offre réelle ?
- le chiffre d'affaires projeté se vérifie-t-il par volume × prix ?
- le dimensionnement de marché utilise-t-il le même panier que le modèle économique ?
- les effectifs, dates et jalons sont-ils constants d'une slide à l'autre ?

Une incohérence non expliquée est un **risque de crédibilité majeur**, à remonter en tête des risques — pas un détail de forme. Un défaut graphique se corrige ; un chiffre non réconciliable détruit la confiance dans tout le dossier.

**5. Audit slide par slide.** Pour chaque slide : message principal, ce qui fonctionne, ce qui nuit, verdict (garder / réécrire / fusionner / déplacer / couper).

**6. Évaluation.** Score sur 10 pour la qualité du support, forces, faiblesses, risques majeurs.

> **Avertissement obligatoire en pied** : ce score mesure la qualité du support, **pas la probabilité de lever**. La décision dépend largement de facteurs hors deck — introduction, timing, critères propres de l'investisseur, biais d'évaluateur. Aucun score de deck ne prédit une levée.

**7. Recommandations priorisées.** Classées par effort et impact : gains rapides, améliorations structurantes, changements lourds. Pour chacune : le problème, l'action concrète, l'effet attendu.

**8. Version améliorée.** Slide par slide, dans la grille de format retenue.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : navigation slide par slide avec verdict, avant / après côte à côte, filtre des recommandations par effort et par impact ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] L'usage du deck (envoyé ou présenté) est établi et la grille correspondante est annoncée.
- [ ] Aucun seuil de l'autre grille n'a été appliqué.
- [ ] Le test des trois minutes est effectué et ses conclusions sont explicites.
- [ ] La présence d'une raison d'être en une phrase en slide 1 est vérifiée.
- [ ] Le test de cohérence des chiffres a été exécuté **avant** le score.
- [ ] Toute incohérence figure dans les risques majeurs, pas dans les remarques de forme.
- [ ] Chaque slide porte un verdict actionnable.
- [ ] Le nombre d'idées mémorisables sur l'ensemble du deck est évalué.
- [ ] L'avertissement sur la portée du score est présent.
- [ ] Les recommandations sont classées par effort et impact.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Grille unique** | Le même barème de densité est appliqué quel que soit l'usage | Basculer la grille selon envoyé ou présenté. C'est l'erreur d'audit la plus fréquente |
| **Mur de texte** | Police sous 30 pt à l'oral ; le présentateur lit ses slides et l'audience le devance | Un message par slide ; le détail passe dans le discours ou en annexe |
| **Trop de concepts** | Plus de dix idées à retenir, table des matières, sections secondaires dans le corps | 5 à 7 idées mémorisables ; annexer le reste |
| **Traction noyée ou cosmétique** | Traction en fin de deck ; « 10 000 inscrits » sans activation ; logos d'« intérêt » sans statut | Remonter la traction ; n'afficher que des preuves datées et qualifiées — client payant, lettre d'intention signée, rétention |
| **Demande floue ou absente** | Ni montant, ni allocation, ni jalons financés | Slide finale : montant, répartition, jalons atteints avec cet argent |
| **Chiffres incohérents entre slides** | Le prix du modèle diffère du panier du calcul de marché | Test de cohérence avant le score ; remonter en risque majeur |
| **Matrice concurrentielle tout favorable** | L'offre coche toutes les cases, les concurrents sont caricaturés | Inclure les alternatives non logicielles — statu quo, tableur, équipe interne — et au moins un axe où un concurrent domine |
| **Esthétique contre lisibilité** | Deck très designé, messages illisibles | La compréhension finance, pas le style. Lisible, simple, évident |

## Discipline de preuve

**Fait** = présent dans le deck, vérifiable slide à l'appui. **Hypothèse** = ta lecture d'intention. **Absent** = ce que le deck ne dit pas — à lister comme information manquante, jamais à combler par de la vraisemblance. Les données de comportement de lecture citées viennent d'échantillons propriétaires non revus par les pairs : ce sont les meilleures observations disponibles, pas des résultats académiques, et **corrélation n'est pas causalité** — un deck n'est pas lu plus longtemps parce qu'il est long, mais parce qu'il intéresse. Allonger un deck ne le fera pas lire davantage. Termine par les trois manques les plus coûteux et la façon la moins chère de les combler.

## Calibrage par stade

- **Idée** — l'audit porte sur la clarté du problème et la crédibilité de l'équipe. L'absence de traction n'est pas un défaut de deck : la masquer, si.
- **MVP** — vérifie que le produit et les premiers usages apparaissent tôt, et que les preuves sont qualifiées plutôt que gonflées.
- **Traction** — les chiffres deviennent le cœur ; le test de cohérence inter-slides devient l'audit le plus rentable.

Grilles de format, données de lecture, ordre des sections et biais documentés : `references/deck-format-canon.md`.
