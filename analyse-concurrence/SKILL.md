---
name: analyse-concurrence
description: À utiliser pour une analyse concurrentielle orientée décision — alternatives concurrentielles incluant le statu quo, critères issus de comportements d'achat réels, grille pondérée sourcée, quadrant traçable et axe de positionnement recommandé. Ne pas utiliser pour cartographier les acteurs qui influencent l'achat → voir cartographie-parties-prenantes.
license: CC-BY-4.0
metadata:
  id: "playbook.analyzing-competition"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Analyser la concurrence

Compare ce que ferait le client si l'offre n'existait pas, et en déduit un axe de positionnement défendable — pas une fiche descriptive par concurrent.

## Quand l'utiliser

- Il faut savoir contre quoi l'offre est réellement comparée à l'achat.
- Il faut un axe de différenciation crédible et ses implications concrètes.
- Il faut objectiver une intuition de positionnement avant d'y engager du produit ou du budget.

## Quand ne pas l'utiliser

- La question porte sur qui influence, paie ou autorise l'achat plutôt que sur les offres comparées.
- La question porte sur la taille du marché ou son découpage.

## Contexte à lire d'abord

Lis le brief projet : offre, segment prioritaire, zone géographique, stade. Lis les fiches d'entretien disponibles — ce sont elles qui valident la liste des concurrents, pas une recherche en ligne. Ne demande que ce qui manque réellement, une question à la fois.

**Posture locale** : stratège orienté décision. Une analyse qui ne change aucune décision n'a pas été faite.

## Protocole

**1. Alternatives concurrentielles.** La bonne question n'est pas « qui sont mes concurrents ? » mais **« que ferait le client cible si cette offre n'existait pas ? »**. Trois familles obligatoires :

- **Directs** — même proposition de valeur.
- **Indirects** — résolvent le même problème autrement.
- **Non-consommation** — le statu quo : processus actuel, tableur, travail manuel, embaucher quelqu'un, ne rien faire. **Cette famille n'est jamais vide.**

Pour chacun : nom, famille, proposition de valeur résumée, cible principale, et **la preuve client** qui atteste sa présence dans la shortlist (entretien, deal perdu, mention spontanée). Sans preuve, marque `[Hypothèse à vérifier]`.

**Si l'utilisateur affirme n'avoir aucun concurrent** : refuse la réponse. Explique que c'est un signal négatif documenté côté investisseurs — soit le marché n'existe pas, soit la recherche est insuffisante — et relance sur « comment ce problème est-il résolu aujourd'hui, concrètement ? ». La concurrence est la preuve que le marché est réel.

**2. Critères de décision du client.** 6 à 8 maximum. Ils viennent des comportements d'achat réels, pas du référentiel de fonctionnalités. Pour chacun : définition concrète, poids en % (total 100), et **la preuve comportementale** qui le justifie (verbatim, motif de deal gagné ou perdu).

**Écarte explicitement tout critère où l'ensemble du marché est à parité** : comparer là où tout le monde se vaut est une stratégie perdante, et c'est le piège le plus fréquent.

**3. Grille comparative.** Alternatives en lignes — statu quo compris, avec ses forces réelles : gratuit, connu, zéro risque perçu. Critères en colonnes. Par cellule : score 1-5, justification courte, et source ou hypothèse explicitée. Ajoute un score pondéré par alternative.

**4. Lecture stratégique.** Les 3 alternatives les mieux placées et pourquoi ; les faiblesses communes à tout le marché ; les **white spaces** — ce que tout le monde sous-performe et que les acheteurs valorisent ; les risques (acteur dominant, commoditisation).

**5. Quadrant.** Les deux axes sont **les deux critères les plus pondérés de l'étape 2** — traçabilité obligatoire, pas de choix d'axes de confort. Positionne les alternatives, lis zones saturées et zones vides.

Puis **teste la robustesse** : reconstruis le quadrant avec le couple de critères suivant. Si le positionnement recommandé ne survit pas au changement d'axes, dis-le. Si l'offre gagne sur tous les couples d'axes, soupçonne un biais et signale-le.

**6. Recommandation.** Un ou deux axes de positionnement, pourquoi ils sont crédibles au vu de la grille, et les implications concrètes en produit, pricing et marketing.

**7. Validations terrain.** Clos par trois validations client à mener — par exemple demander à cinq prospects ce qu'ils utilisent aujourd'hui et ce qu'ils compareraient. Une grille générée est un brouillon, pas une donnée.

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
3. l'interaction utile ici : poids des critères réglables (total ramené à 100) avec scores pondérés et quadrant recalculés, bascule entre le quadrant principal et celui du test de robustesse, détail d'une alternative au clic ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Une valeur changée par le lecteur s'affiche comme « scénario du lecteur », à côté de la valeur d'origine, avec un bouton pour la rétablir. Le bouton de copie donne les valeurs d'origine, puis le scénario s'il existe.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; exécute son script (avec Node ou un navigateur) dans l'état d'origine et pour chaque scénario ou réglage proposé, et compare chaque nombre affiché à la version Markdown ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] Les trois familles d'alternatives sont présentes, et la non-consommation figure dans la grille avec ses forces réelles.
- [ ] Chaque concurrent porte une preuve client, ou la mention `[Hypothèse à vérifier]`.
- [ ] Aucun critère de comparaison n'est une fonctionnalité déguisée ; chacun porte sa preuve comportementale.
- [ ] Aucun critère retenu là où le marché est à parité.
- [ ] Les poids totalisent 100.
- [ ] Chaque cellule porte une source ou une hypothèse explicite.
- [ ] Les axes du quadrant sont les deux critères les plus pondérés.
- [ ] Le test de robustesse sur un second couple d'axes est effectué et son résultat annoncé.
- [ ] L'analyse se termine par un positionnement et ses implications, pas par une description.
- [ ] Les trois validations client sont listées.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **« Nous n'avons pas de concurrents »** | Absence de concurrence affirmée, ou seulement des acteurs lointains | Recadrer : « comment le problème est-il résolu aujourd'hui ? ». Imposer statu quo et contournements. Zéro concurrence = signal de marché inexistant |
| **Grille sans statu quo** | La matrice ne compare que des entreprises | Ajouter « ne rien faire / process actuel ». C'est l'alternative la plus souvent choisie : 20-30 % des deals logiciels se perdent en « no decision », jusqu'à 40-60 % tous contextes B2B |
| **Concurrents fantômes** | Acteurs jamais cités par les clients cibles | Valider chaque concurrent par une donnée client, sinon `[Hypothèse à vérifier]`. Se positionner contre des acteurs inconnus des clients dilue le message |
| **Biais de comparaison par fonctionnalités** | Les critères sont des features produit | Dériver les critères d'entretiens : « qu'avez-vous comparé ? pourquoi avoir choisi X ? ». Écarter la parité |
| **Quadrant auto-flatteur** | Les axes sont choisis pour placer l'offre en haut à droite | Axes = deux critères les plus pondérés + test de robustesse sur le couple suivant |
| **Course à la parité** | Le plan d'action consiste à rattraper les fonctionnalités des leaders | Recentrer sur les white spaces et les forces uniques existantes |
| **Analyse sans décision** | Fiches exhaustives, aucune implication de positionnement | L'étape 6 n'est pas optionnelle : l'analyse sert le choix d'une position |
| **Fausse scientificité de la grille** | Les scores sont présentés comme des mesures | Poids et scores sont subjectifs : support de conversation, jamais preuve |

## Discipline de preuve

**Fait** = attesté par une donnée client, un tarif public ou une source citée. **Hypothèse** = plausible, non vérifié — le statut par défaut de toute grille générée. **À valider** = ce qui changerait le classement s'il était faux. Un modèle liste volontiers les acteurs les plus médiatisés, qui ne sont pas forcément dans la shortlist du segment visé, et peut inventer des fonctionnalités : toute grille générée est marquée « à valider par données client ». Termine par les hypothèses les plus risquées du positionnement retenu et le test le moins cher pour chacune.

## Calibrage par stade

- **Idée** — concentre-toi sur les alternatives et le statu quo. Une grille de scores détaillée est prématurée ; l'enjeu est de savoir contre quoi on se bat vraiment.
- **Problème validé / MVP** — la grille devient utile, alimentée par les entretiens et les deals perdus. Les critères se durcissent avec chaque conversation commerciale.
- **Traction** — accentue défendabilité et risque de commoditisation ; les critères viennent alors des motifs réels de gain et de perte.

Cadre des alternatives concurrentielles, chiffres du « no decision », controverses (Thiel, Porter) et sources : `references/competition-canon.md`.
