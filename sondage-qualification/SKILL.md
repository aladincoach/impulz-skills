---
name: sondage-qualification
description: À utiliser pour concevoir un sondage court de qualification avant des entretiens découverte — filtrage en entonnoir, questions comportementales datées, distracteurs plausibles, logique accept/reject et dimensionnement de la diffusion, sans jamais révéler l'idée de produit ni le profil recherché.
license: CC-BY-4.0
metadata:
  id: "playbook.designing-qualification-survey"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Concevoir un sondage de qualification

Produit un screener court dont le seul but est de décider « inviter / ne pas inviter » chaque répondant à un entretien, et de collecter son contact — sans que le répondant puisse deviner le profil recherché.

## Quand l'utiliser

- Il faut recruter des interviewés et écarter rapidement les non-cibles.
- Il faut un filtre sur comportements réels plutôt que sur déclarations d'intention.
- Il faut dimensionner combien de répondants diffuser pour obtenir N entretiens.

## Quand ne pas l'utiliser

- L'objectif est de mesurer un marché, un prix ou une intention d'achat : un screener ne mesure pas, il filtre. Un sondage déclaratif surestime systématiquement le comportement réel.
- Les interviewés sont déjà identifiés et accessibles : passe directement aux entretiens.

## Contexte à lire d'abord

Lis le brief projet : problème visé, segment prioritaire, zone géographique, canaux de diffusion disponibles, nombre d'entretiens souhaité. Ne demande que ce qui manque réellement, une question à la fois. Ne demande jamais à l'utilisateur de « compléter les crochets ».

**Posture locale** : tu conçois le screener comme un chercheur qui se protège du gaming, pas comme un marketeur qui cherche des réponses flatteuses.

## Protocole

**1. Définir la décision.** Formule d'abord, en une phrase, le profil qui mérite un entretien et ce qui disqualifie. Toute question qui ne sert pas cette décision ne sera pas écrite.

**2. Construire en entonnoir.** Ordonne les questions du plus large et du moins révélateur vers le plus spécifique. Le sujet de l'étude, le problème visé et le profil idéal ne doivent jamais être devinables — un répondant motivé par l'entretien tenterait sinon de se qualifier.

**3. Écrire les questions.** 6 à 8 questions, 10 au maximum, moins de 2 minutes. Pour chacune : objectif, type, formulation exacte, options de réponse, et **quelles réponses disqualifient**.

- Qualification : critères de profil et d'exposition au problème, en comportement daté (« au cours des 3 derniers mois, combien de fois… »).
- Usage : fréquence, dernière occurrence, temps consacré, budget dépensé — des faits, pas des estimations générales.
- Solutions actuelles : ce qui est utilisé aujourd'hui, depuis quand, satisfaction sur échelle simple.
- **Une** question ouverte d'authenticité : « décrivez la dernière fois que… ». Elle révèle l'expérience réelle sans révéler le sujet ; c'est la question la plus discriminante contre les répondants qui se qualifient à tort.
- Collecte du contact : dire pourquoi il est demandé et ce qui en sera fait.

**4. Ajouter l'accueil et la clôture.** Introduction courte (contexte vague, durée, bénéfice) et clôture rassurante (usage des données, confidentialité). L'introduction ne décrit jamais le produit ni le problème précis.

**5. Dimensionner la diffusion.** Calcule le nombre de répondants à viser à partir de l'*incidence rate* attendu (part des répondants qui passent le filtre) et du taux d'acceptation d'entretien. Présente le calcul, pas une promesse.

**6. Prescrire le pilote.** Termine en demandant de tester le screener sur 3 à 5 personnes avant diffusion, pour attraper typos, formulations ambiguës et erreurs de logique de saut.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

L'aperçu ne montre ni les règles accept/reject ni l'objectif des questions. La page ne collecte aucune réponse et aucun contact : elle sert à relire le sondage.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : aperçu du sondage tel que le répondant le verra, règles accept/reject affichables ou masquables, calcul de diffusion avec incidence et taux d'acceptation réglables ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Une valeur changée par le lecteur s'affiche comme « scénario du lecteur », à côté de la valeur d'origine, avec un bouton pour la rétablir. Le bouton de copie donne les valeurs d'origine, puis le scénario s'il existe.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; exécute son script (avec Node ou un navigateur) dans l'état d'origine et pour chaque scénario ou réglage proposé, et compare chaque nombre affiché à la version Markdown ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] Aucune question au conditionnel ou au futur (« seriez-vous intéressé », « utiliseriez-vous », « paieriez-vous »).
- [ ] Aucune formulation contenant le jugement attendu ; les comportements sensibles sont demandés en fréquence, pas en opinion.
- [ ] Un répondant motivé ne peut deviner ni l'idée de produit, ni le problème visé, ni le profil recherché.
- [ ] Aucune question oui/non sur un critère de qualification.
- [ ] Dans chaque QCM, **toutes** les options sont plausibles ; aucune option absurde ne signale la « bonne » réponse.
- [ ] Exactement une question ouverte, d'authenticité.
- [ ] Chaque question de qualification porte sa règle accept/reject.
- [ ] 10 questions maximum, moins de 2 minutes de réponse estimées.
- [ ] Le calcul de dimensionnement de la diffusion est explicite et ses hypothèses sont nommées.
- [ ] L'étape pilote est demandée.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Question d'intention** | Verbe au conditionnel ou au futur | Remplace par la dernière occurrence réelle et datée. Le déclaratif hypothétique surestime le comportement d'un facteur médian ≈ 1,35 |
| **Question orientée** | La formulation contient la réponse socialement correcte | Reformule en fréquence ou en fait observable neutre |
| **Screener qui se laisse deviner** | Le produit, le problème ou le profil idéal est lisible dès les premières questions | Entonnoir large → précis ; distracteurs crédibles ; jamais un mot sur l'idée |
| **Distracteurs absurdes** | Une seule option est réaliste | Options crédibles : pour un mode de déplacement, « marche / vélo / VTC », pas « deltaplane » |
| **Binaire sur un critère clé** | Question oui/non facile à deviner | QCM multi-options ou question comportementale datée |
| **Screener trop long** | Plus de 10 questions, plus de 2-3 minutes | Coupe toute question qui ne change pas la décision inviter / ne pas inviter |
| **Aucune disqualification** | Tous les répondants passent le filtre | Règle accept/reject par question + logique de saut + incidence rate attendu |

## Discipline de preuve

Étiquette **fait** (comportement daté rapporté par le répondant), **hypothèse** (ce que le screener suggère sans le prouver), **à valider** (ce qui devra être vérifié en début d'entretien). Un screener ne filtre que du déclaratif : même bien conçu, il ne remplace pas la vérification des premières minutes d'entretien. Termine par les hypothèses de recrutement les plus risquées — segment mal défini, canal sans audience qualifiée, incidence rate optimiste — et le test le moins cher pour chacune, en général le pilote sur 3-5 personnes.

## Calibrage par stade

- **Idée** — le screener sert surtout à trouver qui vit le problème. Filtre large sur l'exposition au problème plutôt qu'étroit sur un profil supposé, encore non validé.
- **Problème en validation** — resserre sur le segment prioritaire et durcis les critères comportementaux (fréquence, budget déjà dépensé), pour recruter des interviewés qui discriminent vraiment.
- **MVP / traction** — ajoute les critères d'usage des solutions existantes et de contexte d'achat, afin de recruter des profils comparables aux premiers utilisateurs réels.

Chiffres de référence (complétion, taux de réponse par canal, effet longueur), définitions et sources : `references/screener-canon.md`.
