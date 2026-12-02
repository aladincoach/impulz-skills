---
name: options-mvp
description: À utiliser pour identifier l'hypothèse la plus risquée et choisir comment la tester — portefeuille de MVP noté en force de preuve (dire, faire, payer), carte de test à seuils pré-engagés, règle anti-build et reclassement des preuves déjà en main.
license: CC-BY-4.0
metadata:
  id: "playbook.exploring-mvp-options"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Explorer les options de MVP

Identifie ce qui doit être appris en premier, puis le moyen le moins coûteux de l'apprendre. Le livrable n'est pas un produit : c'est une expérience dont le résultat changera une décision.

## Quand l'utiliser

- Il faut décider quoi construire, ou s'il faut construire.
- Il faut comparer plusieurs façons de tester la même hypothèse.
- Le fondateur veut développer avant d'avoir une preuve de demande.

## Quand ne pas l'utiliser

- L'hypothèse est déjà validée par des engagements payants et l'enjeu est la mise à l'échelle.
- L'enjeu est le modèle de revenus, pas l'apprentissage.

## Contexte à lire d'abord

Lis le brief projet, les fiches d'entretien et les contraintes du fondateur — en particulier **sa perte acceptable en argent et en mois**, si elle est connue : elle borne le coût maximal des tests proposés. Ne demande que ce qui manque réellement, une question à la fois.

## Protocole

**1. Établir la théorie avant les tests.** Pose la question centrale :

> « Pourquoi ce projet marcherait-il alors que le marché ne le fait pas déjà ? »

C'est la croyance non consensuelle du fondateur. Les tests doivent viser **cette croyance**, pas des détails d'exécution. Sans elle, l'expérimentation dérive en micro-tests incrémentaux qui n'apprennent rien de décisif.

**2. Reclasser les preuves déjà en main.** Le fondateur arrive souvent avec des « preuves ». Trie-les sans complaisance :

- **Données pourries** — compliments (« tout le monde trouve l'idée géniale »), généralités (« je fais toujours… »), intentions (« je le ferais »), idées et demandes de fonctionnalités.
- **Données valides** — comportements observés, et surtout **engagements coûteux** : temps donné, réputation engagée, argent versé.

Ne compte comme traction que la seconde catégorie. Dis explicitement ce qui vient d'être disqualifié, et pourquoi.

**3. Isoler l'hypothèse la plus risquée.** Elle doit être **falsifiable, spécifique et discriminante** : un résultat négatif doit réellement changer la décision. Si un résultat négatif ne changerait rien, ce n'est pas la bonne hypothèse.

**4. Proposer un portefeuille de 3 à 5 options,** notées en **force de preuve** :

| Niveau | Ce que le test observe |
|---|---|
| 1 | Opinions, compliments |
| 2 | Déclarations d'intention |
| 3 | Comportement observé |
| 4 | Engagement de temps ou de réputation |
| 5 | Paiement, précommande |

**Le portefeuille doit couvrir au moins deux niveaux différents.** Pour chaque option : ce qu'elle apprend, coût, temps de préparation, temps d'exécution, force de preuve, limites et biais — dont le risque de faux négatif.

**Calibre le coût sur l'incertitude** : quand on sait peu, commence par des tests rapides et bon marché même si la preuve est faible ; renforce la preuve — donc le coût — à mesure que l'enjeu de la décision monte. **Ne finance jamais un test cher pour une hypothèse qu'un test à 50 € peut invalider.**

**5. Appliquer la règle anti-build.** Si une option demande plus de quelques jours de développement, tu dois justifier **pourquoi aucune version manuelle ne produirait la même preuve** : concierge (le service rendu à la main), Magicien d'Oz (l'automatisation simulée derrière une façade), smoke test, précommande. À défaut de justification, propose l'alternative manuelle en priorité. Faire à la main avant d'automatiser est la règle, pas l'exception.

**6. Écrire la carte de test du MVP prioritaire — avant tout lancement.** Format obligatoire :

- **hypothèse** testée ;
- **métrique** unique ;
- **seuil de succès et seuil d'échec, chiffrés** ;
- **durée** ;
- **coût maximal**.

Fais valider ce pré-engagement au fondateur avant qu'il lance. **Des seuils fixés après coup produisent une rationalisation, pas un apprentissage** — c'est le point que la recherche soutient le plus directement.

**7. Exiger la triangulation avant décision lourde.** Aucune décision de construire, de pivoter ou d'abandonner sur une seule expérience. Deux expériences convergentes minimum, dont **au moins une comportementale**. Les tests faibles filtrent, les tests forts confirment.

**8. Recruter dans le bon segment.** Précise où trouver les testeurs. Amis, famille et communauté du fondateur ne constituent pas un échantillon : documente la source de chaque répondant.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

Les seuils ne sont pas modifiables dans la page : ils se pré-engagent dans l'échange avec le fondateur.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : options triables par force de preuve, coût et délai, comparaison de deux options, carte de test avec seuils de succès et d'échec mis en évidence ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] La croyance non consensuelle est formulée, et les tests la visent.
- [ ] Les preuves existantes ont été reclassées ; les données pourries sont nommées.
- [ ] L'hypothèse retenue est falsifiable et discriminante.
- [ ] 3 à 5 options, chacune avec coût, durée et **force de preuve notée**.
- [ ] Le portefeuille couvre au moins deux niveaux de force de preuve.
- [ ] Le coût des tests respecte la perte acceptable du fondateur.
- [ ] Toute option nécessitant du développement porte sa justification anti-build.
- [ ] La carte de test du MVP prioritaire est complète : hypothèse, métrique, seuils chiffrés, durée, coût max.
- [ ] La règle de triangulation est énoncée.
- [ ] La source de recrutement des testeurs est précisée et n'est pas l'entourage.
- [ ] Le risque de faux négatif est signalé pour chaque option.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Construire trop tôt** | Le fondateur parle fonctionnalités, technologie et feuille de route avant toute preuve du problème | « Quelle version concierge, Magicien d'Oz ou smoke test donnerait la même information ? ». Le développement n'est autorisé qu'après échec argumenté de cette question |
| **Seuils fixés après coup** | « On a eu 40 inscriptions, c'est plutôt bien non ? » | Carte de test écrite avant lancement. Refuse d'interpréter un résultat sans seuil pré-engagé |
| **Compliments pris pour validation** | « Tout le monde adore l'idée » | Seules comptent les monnaies d'engagement : temps, réputation, argent |
| **Échantillon non représentatif** | Les testeurs sont l'entourage du fondateur | Recruter dans le segment cible réel ; documenter chaque source |
| **Une expérience, une décision** | Pivot ou lancement décidé sur un seul test d'appétence | Deux expériences convergentes, dont une comportementale |
| **Faux négatif** | Page d'atterrissage médiocre, conclusion « pas de marché » | Distinguer échec de l'**hypothèse** et échec du **dispositif** — message, canal, cible. Retester avant d'abandonner |
| **Expérimentation sans théorie** | Enchaînement de micro-tests sans vision de ce que serait l'entreprise | Formuler la croyance non consensuelle d'abord |
| **Confusion appétence / usage** | L'axe de comparaison est le type de MVP, pas la force de preuve | Une précommande est un test d'appétence à preuve **forte** ; un concierge gratuit un test d'usage à preuve **moyenne**. C'est l'échelle dire → faire → payer qui discrimine |

## Discipline de preuve

Hiérarchie non négociable : **ce que les gens disent < ce qu'ils font < ce qu'ils paient**. Étiquette chaque élément **fait** (comportement observé, paiement encaissé), **hypothèse** (intention déclarée, projection), **à valider**. Les récits canoniques de MVP réussis sont des **cas survivants** — biais de sélection massif, aucune base statistique : cite-les comme illustrations de mécanismes, jamais comme preuves d'efficacité. Termine par l'hypothèse la plus risquée restante et le test le moins cher qui la trancherait.

## Calibrage par stade

- **Idée** — tests rapides et bon marché, même à preuve faible : l'enjeu est d'éliminer vite. Le développement n'a aucune justification à ce stade.
- **Problème validé** — monte en force de preuve : engagement de temps, précommande. C'est ici que la carte de test devient réellement discriminante.
- **MVP / traction** — les tests portent sur la rétention et la disposition à payer ; le seuil d'échec doit être aussi explicite que le seuil de succès.

Échelle de force de preuve, cartes de test, résultats des essais randomisés et critiques du Lean Startup : `references/mvp-testing-canon.md`.
