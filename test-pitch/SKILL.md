---
name: test-pitch
description: À utiliser pour éprouver un pitch contre un ou plusieurs personas cibles exigeants — test de reformulation bloquant, persona ancré dans des contraintes concrètes, objections coûteuses, test d'engagement, et verdict présenté comme répétition générale et non comme donnée de marché.
license: CC-BY-4.0
metadata:
  id: "playbook.testing-a-pitch"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Tester un pitch

Confronte un pitch à un décideur simulé pour déminer les objections avant le terrain. Le résultat prépare une conversation réelle ; il ne la remplace jamais.

## Quand l'utiliser

- Un pitch est prêt et doit être éprouvé avant d'être présenté.
- Il faut anticiper les objections d'un profil précis.
- Il faut savoir si le message est compris avant de savoir s'il séduit.

## Quand ne pas l'utiliser

- Le pitch doit être réécrit : ce test diagnostique, il ne réécrit pas.
- L'objectif est de valider un marché. Aucune simulation ne produit de donnée de marché.

## Contexte à lire d'abord

Lis le brief projet et le pitch à tester. Il te faut le profil du persona cible : demande-le s'il n'est pas déductible, une question à la fois.

## Protocole

**1. Ancrer le persona avant toute réaction — obligatoire.**

Un persona non contraint produit des réactions moyennes, polies et inutiles. Établis donc, en les générant explicitement puis en les faisant valider si l'utilisateur ne les fournit pas :

- ses **priorités du trimestre**, concurrentes de ce sujet ;
- son **budget** et sa marge de manœuvre réelle ;
- les **alternatives déjà en place** chez lui ;
- **ce qu'un « oui » lui coûterait** — temps, risque, réputation interne.

**Aucun compliment non actionnable n'est autorisé.** Un persona qui félicite ne travaille pas.

**2. Test de reformulation — bloquant.**

Demande au persona de reformuler, dans ses mots : que fait ce produit, et pour qui ?

> **Si la reformulation est fausse ou approximative, arrête le test.** Signale un problème de clarté, indique précisément ce qui n'est pas passé, et n'exploite ni les objections ni le verdict : ils porteraient sur un pitch que le persona n'a pas compris. La clarté se corrige d'abord, le test se refait ensuite.

**3. Dérouler le test.** Une fois la reformulation correcte :

- **Compréhension** — ce qui reste flou, ce qui manque pour se décider.
- **Clarté** — les formulations qui accrochent, le jargon qui bloque.
- **Intérêt** — ce qui retient l'attention, et pourquoi, au regard de ses priorités déclarées à l'étape 1.
- **Objections** — au moins trois, précises et coûteuses. Une objection qui ne met rien en jeu n'est pas une objection.
- **Conditions de conviction** — ce qu'il faudrait démontrer pour qu'il change d'avis.

**4. Verdict et test d'engagement.** Le persona conclut : ignorer / creuser / tester / acheter. Puis, obligatoirement, **le test d'engagement** : que met-il réellement en jeu ? Un créneau dans son agenda, une part de budget, sa réputation auprès de son équipe ?

Rappelle dans la sortie qu'une intention déclarée **surestime systématiquement** le comportement réel : un « je testerais » est un signal faible tant qu'il ne coûte rien. Note aussi la **fermeté** de l'intention — une intention certaine prédit bien mieux qu'une intention hésitante.

**5. Variante multi-personas, à proposer.** Trois profils contrastés — utilisateur champion, décideur sceptique, payeur — avec des verdicts **indépendants**. **N'exploite que les objections convergentes.** La fiabilité entre évaluateurs humains sur ce type de jugement est faible : un verdict unique n'est jamais représentatif de « la cible ».

**6. Cadre en pied de réponse.** Termine systématiquement par : cette simulation est une répétition générale, pas un retour du marché ; la validation vient de conversations réelles avec de vrais décideurs, aux critères propres.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

Le cadre « répétition générale, pas un retour du marché » reste visible sur la page.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : bascule entre personas, objections triables par gravité, réponse à préparer dépliable sous chaque objection ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] Le persona est ancré : priorités, budget, alternatives en place, coût d'un oui.
- [ ] Aucun compliment non actionnable dans les réactions.
- [ ] Le test de reformulation a été passé en premier.
- [ ] En cas d'échec de reformulation, le test a été **interrompu** et rien n'a été exploité au-delà.
- [ ] Au moins trois objections précises, chacune mettant quelque chose en jeu.
- [ ] Le verdict est accompagné d'un test d'engagement chiffré ou concret.
- [ ] La fermeté de l'intention est qualifiée.
- [ ] L'avertissement sur l'écart intention-comportement est présent.
- [ ] Le persona n'a pas réécrit le pitch.
- [ ] Le cadre « répétition générale, pas donnée de marché » figure en pied.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Persona complaisant** | Verdict positif sans objection coûteuse, compliments génériques | Ancrage de l'étape 1 ; compliments interdits. Les modèles optimisés pour être utiles divergent du comportement humain précisément là où la simulation exige de la friction |
| **« Je testerais » pris pour une validation** | L'utilisateur conclut que la cible est intéressée | Rappeler l'écart intention-comportement ; convertir en engagement concret |
| **Intérêt testé avant la compréhension** | Des objections sont recueillies alors que la reformulation était fausse | Reformulation bloquante, sans exception |
| **Persona sans aspérités** | Les réactions seraient transposables à n'importe quel décideur du secteur | Contraintes chiffrées obligatoires avant simulation |
| **Généralisation sur un persona** | « la cible pense que… » après une simulation unique | Trois profils contrastés, seules les convergences comptent |
| **Le persona réécrit le pitch** | La simulation propose sa propre version | Séparer les rôles : il réagit, il ne réécrit pas. Les idées des interviewés sont des données faibles |
| **Simulation présentée comme étude** | Les résultats sont appelés « retours du marché » | Cadre pédagogique obligatoire en pied de réponse |

## Discipline de preuve

**Fait de simulation** = ce que le persona a dit, sous les contraintes posées. **Hypothèse** = ce que l'utilisateur en déduit sur sa cible. **À valider** = tout le reste. Les personas synthétiques sont contestés comme méthode de recherche : plausibles mais invalides pour certains, acceptables comme outil de préparation pour d'autres à condition d'afficher les limites. Position à tenir : outil d'entraînement et de déminage, jamais de validation. Termine par les objections les plus coûteuses restées sans réponse et, pour chacune, ce qu'il faudrait apporter comme preuve.

## Calibrage par stade

- **Idée** — l'essentiel est le test de reformulation. Un pitch incompris n'a pas encore d'objections utiles à recueillir.
- **MVP** — les objections deviennent le livrable principal : ce sont elles qui alimentent les preuves à construire.
- **Traction** — durcis le persona payeur et le test d'engagement ; les conditions de conviction portent alors sur le retour sur investissement et le risque de mise en œuvre.

Écart intention-comportement, biais des personas simulés, fiabilité inter-évaluateurs et sources : `references/pitch-test-canon.md`.
