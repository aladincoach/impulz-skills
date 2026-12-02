---
name: segmentation-marche
description: À utiliser pour identifier, filtrer et prioriser des segments de lancement — définition par situation déclencheur et job plutôt que par démographie, test d'homogénéité bloquant, urgence d'achat au scoring, wedge et logique d'expansion.
license: CC-BY-4.0
metadata:
  id: "playbook.segmenting-a-market"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Segmenter un marché

Fait émerger des segments réellement exploitables, en élimine les agrégats statistiques, et recommande un segment de lancement qui ouvre les suivants.

## Quand l'utiliser

- Il faut choisir par où entrer sur le marché.
- Il faut comparer plusieurs segments candidats sur des critères explicites.
- Il faut une séquence d'entrée puis d'expansion, pas un seul segment isolé.

## Quand ne pas l'utiliser

- Le segment est déjà arrêté et l'enjeu est de le mesurer.
- L'enjeu est de comprendre qui influence l'achat à l'intérieur d'un segment.

## Contexte à lire d'abord

Lis le brief projet : offre, atouts différenciants, lacunes, contraintes (budget, temps, géographie, réglementaire), cibles déjà accessibles, horizon. Lis les fiches d'entretien : elles seules transforment un score d'hypothèse en score de fait. Ne demande que ce qui manque réellement, une question à la fois.

## Protocole

**1. Identifier les segments candidats.** Pour chacun : qui, **situation déclencheur**, job-to-be-done, cohérence avec les atouts, accessibilité concrète (canaux, réseau, cycle de vente), potentiel (revenu, fréquence, valeur vie), intensité concurrentielle, leviers d'entrée, risques. Cherche aussi des segments non évidents liés aux atouts de l'équipe.

> **Rejet immédiat** : tout segment défini uniquement par des attributs — « les femmes de 25-40 ans urbaines », « les PME de 10 à 50 salariés » — sans situation déclencheur identifiable. Avoir un âge ou une taille d'entreprise ne cause pas l'achat : c'est corrélé, pas causal. Redéfinis-le par (qui) × (déclencheur) × (job), ou élimine-le.

**2. Test d'homogénéité — filtre bloquant avant tout scoring.** Pour chaque segment, les trois conditions :

- les clients y achètent tous un produit similaire ;
- ils ont un cycle de vente similaire et attendent la valeur de la même façon ;
- **ils se parlent entre eux** — le bouche-à-oreille circule à l'intérieur du segment.

Un segment qui échoue à l'une des trois n'est pas un segment exploitable : c'est un agrégat statistique. Découpe-le en sous-segments jusqu'à homogénéité, ou élimine-le. **Aucun segment non homogène n'entre au scoring.**

**3. Scoring comparatif.** Sur les segments survivants :

- **Urgence d'achat** (×2) — intensité du problème, raison impérieuse d'acheter maintenant.
- **Accessibilité** (×2) — canaux réels, réseau existant, longueur du cycle.
- **Fit avec les atouts** (×2).
- **Potentiel** (×2).
- **Intensité concurrentielle** (×-1).

L'urgence d'achat pèse autant que le potentiel : un segment au problème tiède ne doit jamais gagner. Ce qui compte n'est pas la taille de la première quille mais la valeur économique du problème qu'elle règle.

**4. Test de calibrage de taille.** Pour les deux ou trois premiers : « à 100 % de part de ce segment, quel revenu annuel ? ». Un résultat dérisoire signale un segment trop petit ; un résultat énorme signale un segment encore trop large — donc pas homogène.

**5. Cadran.** Axes accessibilité × potentiel. Repère sweet spots, pièges (fort potentiel, inatteignable) et quick wins (accessible, potentiel limité).

**6. Recommandation — wedge et expansion.** Le segment de lancement doit être **assez gros pour compter, assez petit pour être dominé**, et aligné avec les atouts. Puis réponds explicitement : **quelles références, quels canaux et quelles briques produit gagnés ici s'exportent vers le segment suivant ?** Sans mécanisme de transfert nommé, la séquence n'est pas une stratégie.

Précise le stade d'adoption du segment retenu et tiens-t'y : mélanger les recettes des premiers adoptants et celles du marché installé dessert les deux.

**7. Trancher.** Recommande un segment et engage-toi. Le choix est réversible et corrigeable par le terrain ; l'hésitation prolongée ne l'est pas.

**8. Validation terrain.** Clos par les entretiens à mener pour convertir les scores d'hypothèse en scores de fait.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

Les coefficients du scoring sont fixes. Un segment éliminé par le test d'homogénéité n'entre jamais dans le classement.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : notes des critères réglables avec classement et cadran recalculés, détail d'un segment au clic, segments éliminés affichables avec leur motif ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Une valeur changée par le lecteur s'affiche comme « scénario du lecteur », à côté de la valeur d'origine, avec un bouton pour la rétablir. Le bouton de copie donne les valeurs d'origine, puis le scénario s'il existe.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; exécute son script (avec Node ou un navigateur) dans l'état d'origine et pour chaque scénario ou réglage proposé, et compare chaque nombre affiché à la version Markdown ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] Chaque segment est défini par une situation déclencheur et un job, jamais par la seule démographie.
- [ ] Le test d'homogénéité a été appliqué avant le scoring, et ses échecs ont été découpés ou éliminés.
- [ ] Le critère d'urgence d'achat est présent et pondéré au moins comme le potentiel.
- [ ] Le test « 100 % de ce segment » est effectué sur les finalistes.
- [ ] Chaque score porte son statut : fait (entretien, donnée) ou hypothèse.
- [ ] Le segment recommandé est assez petit pour être dominé.
- [ ] Le mécanisme de transfert vers le segment d'expansion est nommé.
- [ ] Le stade d'adoption du segment retenu est explicite.
- [ ] Une recommandation unique est formulée, pas un éventail d'options.
- [ ] Les limites du scoring sont dites.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Segment démographique** | Défini par des attributs, sans déclencheur | Redéfinir par (qui) × (déclencheur) × (job), ou rejeter. La segmentation démographique est une cause documentée d'échecs de lancement |
| **Agrégat non homogène** | Le segment passe le scoring mais ses clients ne se parlent pas | Test d'homogénéité **avant** le scoring ; découper jusqu'à homogénéité |
| **Segment flatteur** | Le potentiel domine, l'accessibilité est passée sous silence | Pondérer accessibilité et fit atouts au moins autant ; appliquer « assez petit pour être dominé » |
| **Wedge trop large** | Le premier produit couvre plusieurs jobs ou segments | Réduire à ce que l'équipe actuelle peut construire ; pour une équipe pre-seed, viser un premier produit livrable en 1 à 3 mois |
| **Segment inventé en chambre** | Aucune donnée primaire derrière les scores | Marquer chaque score comme hypothèse et clore par un plan de validation |
| **Playbooks mélangés** | Canal et discours incohérents avec la maturité du segment | Expliciter le stade d'adoption et s'y tenir |
| **Paralysie d'analyse** | Comparaison indéfinie, aucune recommandation | Trancher : le choix se corrige par le terrain |
| **Fausse objectivité du scoring** | Les poids sont présentés comme neutres | Les poids sont arbitraires : le scoring structure la discussion, il ne décide pas |

## Discipline de preuve

**Fait** = attesté par un entretien, un deal, une donnée sourcée. **Hypothèse** = score posé par raisonnement — le statut par défaut de tout scoring généré. **À valider** = ce qui changerait le classement s'il était faux. Un scoring dont tous les scores sont des hypothèses ne départage rien : dis-le plutôt que de produire un classement rassurant. Termine par les trois hypothèses les plus risquées du segment recommandé et, pour chacune, le test le moins cher — le plus souvent cinq entretiens ciblés.

## Calibrage par stade

- **Idée** — priorité à l'accessibilité et au déclencheur. Sans accès à un segment, son potentiel est théorique. Peu de segments, comparés grossièrement, choix rapide.
- **Problème validé** — les entretiens permettent de scorer l'urgence d'achat sur des faits. C'est le moment du test d'homogénéité sérieux, souvent révélateur de deux segments là où on en voyait un.
- **MVP / traction** — le scoring se nourrit des motifs réels de gain et de perte ; la question devient le mécanisme de transfert vers le segment d'expansion.

Conditions d'un beachhead, critères de sélection, controverse Christensen/Ulwick, chiffres et leur statut : `references/segmentation-canon.md`.
