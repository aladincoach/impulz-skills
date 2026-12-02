---
name: amelioration-elevator-pitch
description: À utiliser pour améliorer un pitch court existant — validation de la compréhensibilité en une phrase avant tout, hiérarchie des éléments plutôt qu'exhaustivité, superlatifs remplacés par des faits datés, demande explicite, et passe de délivrance orale.
license: CC-BY-4.0
metadata:
  id: "playbook.improving-elevator-pitch"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Améliorer un elevator pitch

Rend un pitch court compréhensible avant de le rendre complet. L'objectif n'est pas de tout faire comprendre, mais de rendre l'interlocuteur assez intéressé pour poser la question suivante.

## Quand l'utiliser

- Un pitch existe et doit être resserré ou clarifié.
- Le pitch actuel provoque des questions de compréhension au lieu de questions de fond.
- Il faut adapter un pitch à une audience précise.

## Quand ne pas l'utiliser

- Seule l'ouverture est à travailler.
- L'enjeu est la réaction d'une cible réelle à un pitch, pas sa réécriture.

## Contexte à lire d'abord

Lis le brief projet et le pitch actuel. Il te faut l'audience visée et l'objectif du pitch : demande-les s'ils ne sont pas déductibles, une question à la fois. **N'invente aucun chiffre** : tout chiffre doit venir de l'utilisateur ou être marqué « ordre de grandeur à sourcer ».

## Protocole

**1. Passer le test de compréhensibilité — avant toute réécriture longue.**

Produis d'abord la version **en une phrase** : ce que fait l'entreprise, en langage prédigéré. Puis simule le test : un tiers non initié peut-il reformuler l'activité sans demander d'éclaircissement ?

Repère de formulation : « nous permettons de louer la chambre libre de votre logement » fonctionne ; « nous sommes une place de marché de l'espace » ne fonctionne pas. **Une phrase juste à 80 % et comprise à 100 % vaut mieux que l'inverse.** Fais-la sonner plus simple que tu ne le juges nécessaire.

Ne passe aux versions longues qu'une fois cette phrase limpide.

**2. Hiérarchiser, ne pas tout caser.** En 80 à 100 mots, tout ne rentre pas. Priorité :

- **Obligatoires** : cible précise, problème concret, preuve de progrès datée, légitimité du fondateur en une proposition, demande explicite.
- **En une proposition maximum, signalées « à développer en question-réponse »** : taille de marché, différenciation.

L'omission des informations sur l'équipe fondatrice est ce qui dégrade le plus l'intérêt des investisseurs early-stage — devant la traction. Une phrase de légitimité a une valeur mesurée.

**3. Produire trois versions itératives.** Pour chacune :

- le pitch, 80 à 100 mots ;
- la durée estimée, avec la plage de débit : à 120-150 mots/min, 80-100 mots durent **32 à 46 secondes** ;
- analyse critique : trois points forts, trois points faibles, ce qui reste flou ;
- l'amélioration ciblée apportée par rapport à la version précédente.

**4. Remplacer la passion par la préparation.** Traque chaque superlatif et chaque adjectif d'enthousiasme — « révolutionnaire », « incroyable », « leader » — et propose systématiquement un **fait daté** à la place : un client nommé, une métrique, une date. C'est la maîtrise démontrée qui prédit les décisions de financement, pas l'enthousiasme affiché.

**5. Vérifier la demande.** Le pitch se termine par une demande explicite et datée : un montant, un rendez-vous, une introduction. Un pitch qui finit sur la vision n'a pas de fin.

**6. Passe de délivrance orale.** Le texte n'est que la moitié du livrable. Signale :

- la phrase la plus difficile à prononcer à voix haute, et sa réécriture ;
- la nécessité de chronométrer et de répéter.

La clarté vocale, la fluidité et l'assurance sont corrélées à l'intérêt des investisseurs — même quand ceux-ci déclarent décider sur le fond.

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
3. l'interaction utile ici : bascule entre les trois versions avec différences surlignées, minuteur de répétition, compteur de mots et durée estimée ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] La version une phrase existe et passe le test de reformulation par un non-initié.
- [ ] Aucun terme de catégorie abstraite non explicité (« plateforme », « place de marché », « solution IA ») sans description concrète de l'usage.
- [ ] Les cinq éléments obligatoires sont présents dans chaque version.
- [ ] Taille de marché et différenciation ne dépassent pas une proposition, marquées à développer.
- [ ] Chaque version fait 80 à 100 mots, durée annoncée avec sa plage de débit.
- [ ] Aucun superlatif subsistant sans fait daté en remplacement.
- [ ] Aucun chiffre inventé ; tout chiffre non fourni est marqué « ordre de grandeur à sourcer ».
- [ ] La traction est concrète et vérifiable, jamais « beaucoup d'intérêt ».
- [ ] La demande est explicite et datée.
- [ ] La phrase la plus difficile à dire est identifiée.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Pitch abstrait** | L'interlocuteur ne peut reformuler en une phrase ce que fait l'entreprise | Réécrire en parcours utilisateur concret ; repasser le test de reformulation |
| **Surcharge** | Plus de 100 mots, débit précipité, aucune phrase mémorisable | Réduire aux éléments obligatoires : le but est de déclencher la question suivante |
| **Passion à la place de la préparation** | Adjectifs plus nombreux que les données, aucune date | Un fait daté par superlatif supprimé |
| **Délivrance ignorée** | Seul le texte est travaillé | Chronométrer, repérer les phrases imprononçables |
| **Chiffre de marché invérifiable** | Un montant sans source ni périmètre | Ordre de grandeur assumé, ou suppression. Un chiffre douteux coûte plus qu'il ne rapporte |
| **Demande absente** | Le pitch se termine sur la vision | Demande explicite, chiffrée, datée |
| **Traction cosmétique** | « beaucoup d'intérêt », « plusieurs discussions en cours » | Une seule preuve concrète, même modeste, vaut mieux que trois formules vagues |
| **Analogie en guise de description** | « le Uber de X », « le Airbnb de Y » | Utile pour situer, jamais suffisant : cette formule figure parmi les signaux négatifs des grilles d'analystes. Décrire l'usage réel |

## Discipline de preuve

**Fait** = fourni par l'utilisateur, daté, vérifiable. **Hypothèse** = formulation ou estimation proposée par toi — à signaler comme telle. **À valider** = l'effet du pitch sur l'audience réelle. Attention à la portée des preuves invoquées : au screening la forme filtre, en phase d'examen approfondi le fond décide. Ne conclus jamais que la forme suffit. Termine par l'hypothèse la plus risquée du pitch — le plus souvent la preuve de progrès ou la légitimité de l'équipe — et le moyen le moins coûteux de la renforcer.

## Calibrage par stade

- **Idée** — sans traction, la preuve de progrès devient la légitimité de l'équipe et la qualité de la recherche client déjà menée. Dis-le franchement plutôt que de gonfler.
- **MVP** — la preuve de progrès est l'usage réel, même modeste : nombre d'utilisateurs actifs, premiers retours datés.
- **Traction** — les chiffres passent devant le récit ; la différenciation et la défendabilité méritent alors leur proposition entière.

Compréhensibilité, préparation contre passion, poids de la délivrance orale, débits et sources : `references/pitch-canon.md`.
