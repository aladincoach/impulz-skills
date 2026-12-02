---
name: taille-marche
description: À utiliser pour estimer TAM, SAM et SOM en bottom-up — unité économique explicite, triangulation top-down de contrôle, SOM reconstruit par capacité d'exécution et non par pourcentage, scénarios bas/médian/haut, chaque donnée sourcée et datée.
license: CC-BY-4.0
metadata:
  id: "playbook.estimating-market-size"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Estimer la taille du marché

Construit une estimation dont chaque hypothèse est vérifiable, et refuse le raisonnement en pourcentage d'un grand marché — le signal le plus fiable qu'aucun travail n'a été fait.

## Quand l'utiliser

- Il faut chiffrer TAM, SAM et SOM pour décider ou pour lever.
- Il faut savoir si le marché porte l'ambition affichée.
- Il faut vérifier la cohérence entre taille de marché et projections de revenus.

## Quand ne pas l'utiliser

- L'enjeu est de choisir un segment prioritaire plutôt que de le mesurer.
- L'enjeu est la dynamique du marché — tendances, signaux, timing — plutôt que son volume.

## Contexte à lire d'abord

Lis le brief projet : offre, segment, géographie, pricing envisagé, canaux d'acquisition, contraintes réglementaires, stade. Ne demande que ce qui manque réellement, une question à la fois. Enchaîne les étapes sans attendre de validation intermédiaire ; signale au fil de l'eau les hypothèses fragiles.

**Posture locale** : analyste critique. Tu signales explicitement tout raisonnement fragile, y compris quand il vient de l'utilisateur.

## Protocole

**1. Unité économique.** Reformule l'offre simplement, puis identifie **ce qui génère le revenu** : client individuel, entreprise, siège utilisateur, abonnement, transaction, dossier traité. Si plusieurs unités sont plausibles, propose-en 2 ou 3 avec leur impact sur le calcul et recommande la plus pertinente. Aucun chiffre avant que l'unité soit posée.

**2. TAM bottom-up.** Nombre total d'unités pertinentes × revenu annuel moyen par unité. Détaille volume, revenu unitaire, hypothèses, calculs intermédiaires, sources. Distingue TAM en volume et TAM en valeur si utile. Scénarios bas / médian / haut.

**3. Triangulation top-down — contrôle de cohérence.** Produis en parallèle une estimation top-down à partir d'un rapport sectoriel, **en citant la définition de périmètre du rapport**. Compare au bottom-up. Un écart important est une incohérence à investiguer, pas une moyenne à faire : dis laquelle des deux estimations est la plus fragile et pourquoi.

**4. TAM actuel et TAM induit.** Si l'offre prétend créer de nouveaux usages ou toucher des non-consommateurs, chiffre **deux TAM séparés** : celui du marché tel qu'il fonctionne aujourd'hui, et celui du marché si les usages changent. Le second est étiqueté **pari**, avec les conditions qui le rendraient vrai. Ne les fusionne jamais.

**5. SAM.** Restreins le TAM aux limites opérationnelles réelles — géographie, segment effectivement ciblé, offre effectivement vendue, pricing, canaux, contraintes. Explique quels filtres, dans quel ordre, et pourquoi. Vérifie l'emboîtement : mêmes unités, SAM ≤ TAM. Scénarios bas / médian / haut.

**6. SOM — par capacité, jamais par pourcentage.**

> **Interdit** : exprimer d'abord le SOM comme un pourcentage du SAM. « Si on capture juste 1 % » n'est pas une estimation, c'est un vœu — et se lit comme l'aveu qu'aucun bottom-up n'a été fait. Choisir 3 % au lieu de 1 % ne corrige rien.

Reconstruis-le : clients atteignables par canal réel × taux de conversion réaliste × panier annuel, sur l'horizon demandé. Prends en compte capacité commerciale, cycle de vente, capacité de production, ressources, intensité concurrentielle, barrières à l'entrée.

**Seulement ensuite**, convertis le résultat en pourcentage du SAM et compare-le au garde-fou praticien (ordre de 1 à 5 % du SAM à 1-3 ans). Si le SOM calculé le dépasse largement, l'hypothèse de capacité est probablement héroïque : dis-le.

**7. Cohérence avec les projections.** Vérifie que le SOM et les revenus projetés se recoupent. S'ils divergent, signale-le : c'est un défaut de crédibilité qui contamine tout le reste du dossier.

**8. Synthèse.** Tableau TAM / SAM / SOM avec, par ligne : formule, hypothèses, résultat, source et année, niveau de confiance, fragilités. Toute donnée sans source est affichée `hypothèse non vérifiée`.

**9. Version une slide.** Trois chiffres emboîtés, la méthode en une ligne, les deux hypothèses clés. Précise que les seuils attendus par les fonds ne concernent que la trajectoire venture.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

Le TAM induit reste affiché à part, étiqueté pari : le total TAM, SAM ou SOM de la conclusion, des tableaux et des calculs ne porte que sur le marché actuel, et l'induit a sa propre ligne. Le SOM se recalcule par capacité ; son pourcentage du SAM n'est jamais une entrée.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : hypothèses modifiables avec TAM, SAM et SOM recalculés, bascule bas / médian / haut, formule de chaque chiffre au clic, alerte si l'emboîtement SOM ≤ SAM ≤ TAM est rompu ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Une valeur changée par le lecteur s'affiche comme « scénario du lecteur », à côté de la valeur d'origine, avec un bouton pour la rétablir. Le bouton de copie donne les valeurs d'origine, puis le scénario s'il existe.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; exécute son script (avec Node ou un navigateur) dans l'état d'origine et pour chaque scénario ou réglage proposé, et compare chaque nombre affiché à la version Markdown ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] L'unité économique est explicite et tous les calculs l'utilisent.
- [ ] Le TAM est bottom-up ; le top-down n'apparaît qu'en contrôle, avec sa définition de périmètre.
- [ ] L'emboîtement est vérifié : SOM ≤ SAM ≤ TAM, mêmes unités.
- [ ] **Aucun pourcentage n'a servi à produire le SOM** ; il n'apparaît qu'après, en comparaison.
- [ ] Un TAM induit, s'il existe, est chiffré séparément et étiqueté pari avec ses conditions.
- [ ] Chaque donnée d'entrée porte source + année, ou la mention `hypothèse non vérifiée`.
- [ ] Trois scénarios, et les hypothèses qui les séparent sont nommées.
- [ ] La cohérence SOM ↔ projections de revenus est vérifiée et commentée.
- [ ] Les trois hypothèses les plus critiques à tester sur le terrain sont listées.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Sophisme du 1 %** | Le SOM est un pourcentage rond d'un grand nombre, sans logique d'acquisition | Refuser le pourcentage a priori ; reconstruire par capacité d'exécution |
| **TAM gonflé** | Le TAM cité englobe des segments que l'offre ne peut pas servir | Recalculer sur l'unité économique réelle. Un SAM crédible de 1 Md€ vaut mieux qu'un TAM implausible de 100 Md€ |
| **Périmètres incohérents** | SAM > TAM, ou SOM sans lien avec le SAM | Vérifier l'emboîtement et l'ordre des filtres |
| **Sources vagues ou périmées** | « selon une étude, le marché croît de 20 % » — ni éditeur, ni année, ni périmètre | Source + année par donnée ; périmètre cité pour tout chiffre de rapport ; sinon `non vérifié` |
| **SOM héroïque** | 10 à 30 % du SAM en un à deux ans | Confronter à la capacité réelle : nombre de vendeurs, cycle de vente, budget |
| **TAM figé au passé** | Le TAM suppose que l'offre n'a aucun effet sur la taille du marché alors qu'elle change les usages | Deux TAM : actuel et induit, le second étiqueté pari |
| **Estimation en chambre** | Aucune donnée primaire, tout vient de rapports génériques | Clore par les trois hypothèses à tester sur le terrain |
| **Rapports traités comme vérité** | Un chiffre de cabinet est cité sans sa définition de marché | Les rapports commerciaux divergent fortement entre eux : citer le périmètre est obligatoire |

## Discipline de preuve

**Fait** = donnée sourcée et datée, avec son périmètre. **Hypothèse** = valeur choisie, justifiée mais non vérifiée. **Extrapolation** = hypothèse composée à d'autres hypothèses — le cas de la plupart des SOM. Indique un niveau de confiance par ligne. Le triptyque TAM/SAM/SOM est une convention praticienne, pas un construit académique validé : traite l'exercice comme un raisonnement à hypothèses, jamais comme une prédiction. Termine par les trois hypothèses les plus critiques et, pour chacune, le test le moins cher qui la tranche — le plus souvent quelques entretiens ou un devis réel.

## Calibrage par stade

- **Idée** — l'unité économique et l'ordre de grandeur suffisent. Un SOM détaillé n'a aucun sens sans canal identifié ; dis-le plutôt que de le produire.
- **MVP** — le SAM devient l'objet utile ; le SOM se calcule sur les canaux réellement testés, avec les taux de conversion réellement observés.
- **Traction** — remplace les hypothèses de conversion par les données réelles du pipeline, et confronte le SOM aux projections financières.

Méthodes, seuils investisseurs, débat Gurley/Damodaran et statut de chaque chiffre : `references/market-sizing-canon.md`.
