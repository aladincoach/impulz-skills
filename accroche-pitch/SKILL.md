---
name: accroche-pitch
description: À utiliser pour produire plusieurs accroches d'ouverture de pitch — par les chiffres, le récit, la question, le futur désirable ou indésirable — chacune couplée à sa phrase de clarté métier, avec chiffres sourcés et récits dotés d'un personnage et d'une tension.
license: CC-BY-4.0
metadata:
  id: "playbook.crafting-pitch-hook"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Construire une accroche de pitch

Produit plusieurs ouvertures possibles, chacune indissociable de la phrase qui dit ce que fait l'entreprise. Une accroche qui capte l'attention en laissant le métier opaque détruit plus de valeur qu'elle n'en crée.

## Quand l'utiliser

- Il faut ouvrir un pitch, une prise de parole ou une page d'accueil.
- Il faut plusieurs angles pour choisir selon l'audience.
- L'ouverture actuelle est plate, générique ou trop technique.

## Quand ne pas l'utiliser

- C'est le pitch entier qui doit être retravaillé, pas seulement son ouverture.
- L'enjeu est de mesurer la réaction d'une cible à un pitch existant.

## Contexte à lire d'abord

Lis le brief projet : problème, cible, offre, traction disponible, audience visée pour ce pitch. Ne demande que ce qui manque réellement, une question à la fois.

## Protocole

**1. Poser la phrase de clarté.** Avant toute accroche, écris la phrase qui dit ce que fait l'entreprise, dans les termes de l'audience. C'est la référence à laquelle chaque accroche sera adossée.

**2. Produire cinq accroches, une par registre.** Chacune est un **couple** : accroche + phrase de clarté qui la suit immédiatement.

- **Chiffre** — un fait qui surprend. Source et année obligatoires. Sans source, marque explicitement « ordre de grandeur », ou change de registre.
- **Récit** — micro-histoire de deux phrases maximum, avec les trois ingrédients obligatoires : **un personnage identifiable** (nommé ou typé précisément), **une situation concrète et visualisable** (un lieu, un moment), **une tension**. La résolution, c'est l'entreprise. Un récit sans acteur ne transporte personne.
- **Question** — elle doit ouvrir un **écart d'information précis et borné** : fait surprenant laissé incomplet, paradoxe chiffré. Une question dont la réponse est évidente (« et si on pouvait simplifier X ? ») ne crée aucune curiosité.
- **Futur désirable** — l'état du monde une fois le problème résolu, avec un acteur concret qui en bénéficie.
- **Futur indésirable** — la trajectoire si rien ne change. **Ancrage factuel obligatoire** : une tendance sourcée ou un cas réel. Une menace qui paraît exagérée déclenche exactement le réflexe critique que le récit devait désarmer.

**3. Vérifier chaque couple.** Test unique et décisif : **après ces deux phrases, un tiers peut-il dire ce que vend l'entreprise ?** Si non, le couple est éliminé ou réécrit.

**4. Recommander selon l'audience.**

- **Investisseurs** — privilégie les registres chiffre et « pourquoi maintenant » : ils signalent la préparation, qui pèse plus que l'affect chez les professionnels.
- **Clients et utilisateurs** — privilégie récit et futur désirable, qui produisent l'identification.
- **Grand public, média** — le chiffre surprenant et la question ouvrent mieux.

**5. Clore sur le test.** Désigne les deux meilleures accroches et rappelle qu'elles doivent être éprouvées auprès de personnes réelles de l'audience visée. Une accroche jugée bonne sur le papier ne l'est pas indépendamment de qui la prononce et devant qui.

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
3. l'interaction utile ici : sélecteur d'audience qui met en avant les accroches recommandées, comparaison de deux accroches côte à côte, copie d'une accroche avec sa phrase de clarté ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] La phrase de clarté est posée avant les accroches.
- [ ] Chaque accroche est livrée en couple avec sa phrase de clarté.
- [ ] Chaque couple passe le test « un tiers peut dire ce que vend l'entreprise ».
- [ ] Chaque chiffre porte source + année, ou la mention « ordre de grandeur ».
- [ ] Chaque récit a un personnage identifiable, une situation visualisable et une tension.
- [ ] Aucun récit ne dépasse deux phrases.
- [ ] Chaque question ouvre un écart d'information précis, jamais une réponse évidente.
- [ ] Le futur indésirable est ancré sur une tendance sourcée ou un cas réel.
- [ ] Chaque accroche est reliée au problème que le pitch traite réellement.
- [ ] Une recommandation par audience est formulée.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **« Imaginez un monde… » générique** | Projection sans acteur ni situation ; transposable à n'importe quelle entreprise | Imposer personnage, lieu, moment, tension |
| **Question rhétorique fermée** | La réponse attendue est évidente | Reformuler en fait surprenant incomplet ou paradoxe chiffré |
| **Accroche brillante, métier opaque** | Après l'accroche, un tiers ne sait pas ce qui est vendu | Coupler à la phrase de clarté ; tester le couple, jamais l'accroche seule |
| **Chiffre-choc invérifiable** | Statistique sans source, périmètre flou | Source + année, sinon ordre de grandeur assumé, sinon autre registre |
| **Récit qui mange le pitch** | L'histoire dépasse deux phrases dans une ouverture de 30 à 40 secondes | Un personnage, une tension, une conséquence |
| **Catastrophisme** | Menace grandiloquente sans lien démontré avec la cible | Ancrer dans une donnée ou un cas ; la peur non crédible provoque le rejet |
| **Accroche hors sujet** | Elle capte l'attention sur un thème que le pitch n'adresse pas | Chaque accroche reliée au problème traité : un récit ne persuade que de ce qu'il raconte |
| **Récit trop beau** | L'histoire est parfaite, sans friction ni preuve | La plausibilité porte l'effet ; un récit non étayé se lit comme du déclaratif |
| **« L'attention humaine dure 8 secondes »** | Ce chiffre apparaît dans l'accroche ou le raisonnement | **Ne jamais l'utiliser** : aucune source primaire solide, mythe régulièrement démonté |

## Discipline de preuve

**Fait** = chiffre sourcé et daté, ou cas réel vérifiable. **Hypothèse** = projection, tendance extrapolée. **À valider** = l'effet réel de l'accroche sur l'audience visée. La recherche sur le pouvoir du récit porte sur des formats longs lus ou visionnés : son extrapolation à une ouverture de quinze secondes devant des investisseurs professionnels est raisonnable mais non testée directement. Termine par l'hypothèse la plus risquée — en général « cette accroche parle vraiment à cette audience » — et le test le moins cher : la prononcer devant cinq personnes du segment.

## Calibrage par stade

- **Idée** — sans traction ni chiffre propre, les registres récit et question sont les plus honnêtes. Évite le chiffre de marché emprunté à un rapport : il sonne creux et se retourne vite.
- **MVP** — les premiers usages fournissent des micro-récits vrais, bien plus solides que n'importe quelle projection.
- **Traction** — le chiffre propre devient la meilleure accroche possible. Un chiffre de croissance réel bat tous les registres narratifs.

Mécanismes de persuasion narrative, information gap, tension avec la clarté d'abord et sources : `references/hook-canon.md`.
