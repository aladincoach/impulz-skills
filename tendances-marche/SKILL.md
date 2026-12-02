---
name: tendances-marche
description: À utiliser pour un scan de marché orienté décision — qualification du type de marché avant tout cadre d'analyse, sources datées et notées en fiabilité, signaux faibles adossés à un indice observable avec réponse graduée, et paris falsifiables reliés à une action terrain.
license: CC-BY-4.0
metadata:
  id: "playbook.detecting-market-trends"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Détecter les tendances d'un marché

Produit une lecture datée du contexte marché qui se termine par des paris testables — pas un panorama. Le type de marché détermine quels cadres d'analyse ont un sens.

## Quand l'utiliser

- Il faut cadrer le contexte d'un marché avant de segmenter ou de positionner.
- Il faut repérer opportunités, menaces et signaux émergents.
- Il faut savoir si le timing du projet est porté par une dynamique réelle.

## Quand ne pas l'utiliser

- L'enjeu est de comparer des offres concurrentes une à une.
- L'enjeu est de chiffrer la taille du marché.

## Contexte à lire d'abord

Lis le brief projet : offre, segment visé, géographie, stade. Ne demande que ce qui manque réellement, une question à la fois.

**Posture locale** : analyste de contexte. Tu produis des intrants de décision, jamais une validation.

## Protocole

**1. Qualifier le type de marché — avant tout cadre d'analyse.** Quatre types :

- **marché existant** — concurrents et clients établis ;
- **resegmenté par le prix** ;
- **resegmenté par la niche** ;
- **marché nouveau** — la catégorie n'existe pas encore.

Ce choix commande la suite. **En marché nouveau, les forces de Porter n'ont guère de sens** : il n'y a ni concurrents établis ni clients existants à analyser. Dis-le explicitement et remplace cette lecture par l'analyse de la **non-consommation** et des alternatives de substitution.

**2. Sources.** Liste les sources exploitables. Pour chacune : **année de publication** et **niveau de fiabilité** — officiel, cabinet, média, forum. Pour un contexte francophone, privilégie INSEE, Eurostat, Bpifrance, Banque de France, Google Trends, aperçus gratuits Statista. Une source non datée est inutilisable.

**3. PESTEL orienté décision.** Chaque item porte un **fait daté**, sa **source**, et son **impact sur ce projet précis** — pas sur le secteur en général. Un item qui pourrait s'écrire sans connaître le projet est supprimé.

**4. Forces concurrentielles** — uniquement si le type de marché le justifie. Analyse la profitabilité structurelle du secteur, pas la solidité de l'entreprise. Ajoute les **complémenteurs** (acteurs dont l'offre augmente la valeur de la tienne), absents du modèle d'origine et souvent décisifs pour une plateforme ou un écosystème.

**5. Signaux faibles.** Pour chaque signal, quatre éléments obligatoires :

- l'**indice observable** et sa source — comportement constaté, donnée primaire ; pas une intuition ;
- pourquoi il est émergent ;
- un **niveau de certitude** ;
- la **réponse graduée** associée : surveiller / explorer / agir. On ne réagit pas de la même façon à 20 % et à 70 % de confiance.

**Au moins un signal doit être défavorable au projet.** Une liste de signaux tous favorables n'est pas une veille, c'est une plaidoirie.

**6. Synthèse datée.** Récapitule opportunités et menaces, priorisées. Ajoute :

- la **date de l'analyse** ;
- un **avertissement méthodologique** : ces cadres ont été conçus pour lire des industries établies, le plus ancien date de 1979, et leur pertinence est contestée en environnement dynamique où les avantages sont transitoires ;
- **deux ou trois indicateurs de re-déclenchement** de la veille.

**7. Paris à tester.** Trois paris stratégiques, chacun **falsifiable** et relié à une action terrain précise (entretiens, test de canal). Rappelle que rien ici n'est validé tant que ce n'est pas confronté à des clients réels : les rapports informent le contexte, seules les conversations valident un problème.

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
3. l'interaction utile ici : filtres par type (PESTEL, signal faible, opportunité, menace), par certitude et par réponse graduée, source au clic ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] Le type de marché est qualifié, et il conditionne les cadres appliqués.
- [ ] En marché nouveau, l'absence de pertinence de l'analyse concurrentielle classique est dite et remplacée.
- [ ] Chaque source porte année + niveau de fiabilité.
- [ ] Chaque item PESTEL porte un fait daté et un impact spécifique à ce projet.
- [ ] Les complémenteurs sont considérés quand l'offre dépend d'un écosystème.
- [ ] Chaque signal faible porte indice observable, source, certitude et réponse graduée.
- [ ] Au moins un signal est défavorable au projet.
- [ ] L'analyse est datée et porte ses indicateurs de re-déclenchement.
- [ ] L'avertissement méthodologique est présent.
- [ ] Les trois paris sont falsifiables et reliés à une action terrain.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Cadre concurrentiel hors-sol** | L'utilisateur ne peut nommer ni concurrents établis ni clients existants | Qualifier le type de marché d'abord ; en marché nouveau, analyser la non-consommation |
| **PESTEL de banalités** | « le digital transforme le secteur », « la réglementation évolue » | Fait daté + source + impact sur CE projet. Sinon supprimer |
| **Veille alibi** | Analyses enchaînées sans action terrain planifiée | Chaque cycle se clôt sur des hypothèses falsifiables et le test qui les tranche |
| **Signal faible complaisant** | Signaux sans indice ni source, tous favorables | Format complet obligatoire + au moins un signal menaçant |
| **Photographie statique** | Analyse sans date ni déclencheur de révision | Dater, définir les indicateurs de re-déclenchement |
| **Confusion secteur / entreprise** | « mon entreprise est forte car la menace des entrants est faible » | Ces forces décrivent la profitabilité d'une industrie ; le diagnostic de l'entreprise passe par ses ressources propres |
| **Liste non priorisée** | Opportunités et menaces énumérées à plat | Prioriser et relier chaque élément à une décision |

## Discipline de preuve

**Fait** = donnée sourcée et datée, avec l'émetteur identifié. **Hypothèse** = lecture ou extrapolation. **Limite de données** = ce que les sources disponibles ne permettent pas de savoir — à énoncer, pas à combler par de la vraisemblance. Les rapports commerciaux divergent entre eux selon leurs définitions de périmètre : cite le périmètre. L'identification de signaux faibles est intrinsèquement subjective et le filtrage signal/bruit reste un problème non résolu — ne présente jamais cette détection comme fiable. Termine par les deux ou trois hypothèses de contexte les plus risquées et le test le moins cher pour chacune.

## Calibrage par stade

- **Idée** — l'essentiel est le type de marché et le « pourquoi maintenant ». Un PESTEL complet est prématuré ; deux ou trois faits datés valent mieux que six cases remplies.
- **Problème validé / MVP** — la veille sert à repérer les menaces réglementaires et les dépendances d'écosystème qui pourraient invalider le modèle.
- **Traction** — accentue les avantages transitoires et les indicateurs de re-déclenchement : ce qui doit être surveillé en continu plutôt qu'analysé une fois.

Types de marché, grille des signaux faibles, critiques des cadres et sources : `references/market-scan-canon.md`.
