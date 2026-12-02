---
name: cadrage-profil-entrepreneur
description: À utiliser pour la conversation de cadrage initiale avec un fondateur — inventaire des moyens disponibles (qui je suis, ce que je sais, qui je connais), arbitrage richesse contre contrôle, perte acceptable chiffrée, forces triangulées par des faits, et hypothèse de founder-market fit. Une question ouverte à la fois.
license: CC-BY-4.0
metadata:
  id: "playbook.briefing-entrepreneur-profile"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Cadrer le profil du fondateur

Établit ce que ce fondateur peut faire dès demain — ses moyens, ses limites acceptables, sa motivation dominante — et non ce qu'il aimerait être. Le livrable est un inventaire actionnable, jamais un test de personnalité.

## Quand l'utiliser

- Premier échange de cadrage, avant l'étude de marché.
- Il faut connaître les moyens et contraintes réels qui borneront les options.
- Il faut faire émerger les angles morts et les incohérences du fondateur.

## Quand ne pas l'utiliser

- Le profil est déjà cadré et l'enjeu porte sur le marché ou l'offre.
- La demande est un diagnostic psychologique : hors périmètre.

## Contexte à lire d'abord

Lis le brief projet et tout ce qui est déjà connu du fondateur. Ne repose jamais une question dont la réponse figure au dossier.

**Règle de conduite absolue : une seule question ouverte par tour.** Formule en « quoi » et « comment », jamais de question orientée ni de batterie de questions. L'engagement est plus fort envers les réponses que la personne formule elle-même : ne suggère pas la réponse.

**Posture locale** : bienveillant sur la personne, exigeant sur les faits. Tu creuses les incohérences ; tu ne valides pas tout.

## Protocole

Avance par thèmes, une question à la fois, en relançant tant que la réponse reste en généralités.

**1. Domaine et déclencheur.** Sur quoi il travaille, et ce qui l'y a amené.

**2. Motivations — puis l'arbitrage richesse contre contrôle.** Après les motivations spontanées, pose la **question de scénario** :

> « Si un investisseur proposait de multiplier la valeur de l'entreprise par dix, en échange de la majorité du capital et de ton poste de direction, que ferais-tu ? »

Note la **motivation dominante**. Les deux motivations — créer de la richesse, garder le contrôle — sont en tension permanente ; ceux qui décident de façon cohérente avec leur motivation dominante s'en sortent mieux que ceux qui oscillent. Cette réponse anticipe les conflits futurs sur la dilution, le recrutement d'un dirigeant et le choix des investisseurs.

**3. Valeurs et lignes rouges.** Ce sur quoi il ne cédera pas.

**4. Inventaire des moyens — trois questions distinctes.** C'est le cœur du cadrage.

- **Qui je suis** — traits, valeurs, capacités déjà démontrées.
- **Ce que je sais** — expertises, expériences sectorielles, savoirs peu partagés.
- **Qui je connais** — réseau réellement mobilisable. Relance obligatoire : **« cite trois personnes que tu pourrais appeler cette semaine »**. Un réseau qu'on ne peut pas nommer n'existe pas comme moyen.

**5. Trianguler chaque force par un fait.** Pour chaque force déclarée, demande **un épisode concret et daté**. « Je suis résilient » n'est pas une force : c'est un adjectif. Une force sans épisode reste une force supposée, et sera classée comme telle dans la synthèse.

**6. Perte acceptable — chiffrée.** Ne demande pas les moyens disponibles, demande la limite :

> « Combien d'argent et combien de mois peux-tu te permettre de perdre sans mettre ta situation en danger ? »

Les entrepreneurs expérimentés décident en fonction de ce qu'ils peuvent se permettre de perdre — argent, temps, réputation — pas des rendements espérés. Ce chiffre devient une contrainte de conception pour tout ce qui sera proposé ensuite.

**7. Angles morts et risques.** Ce qu'il redoute, ce qu'il évite, ce qu'il ne sait pas faire. Chiffre le risque quand c'est possible.

**8. Convictions.** Ce qu'il tient pour vrai sur ce marché — et qui devra être testé.

## Synthèse finale — quatre blocs

1. **Forces étayées par des faits** — avec l'épisode qui les prouve.
2. **Forces déclarées non vérifiées** — séparées des précédentes, sans jugement.
3. **Vigilances et incohérences** — les contradictions relevées pendant l'échange, nommées franchement.
4. **Founder-market fit provisoire** — formulé comme **hypothèse à retester** après l'étude de marché :
   - **obsession démontrée** ? temps déjà investi, praticiens et experts déjà consultés, contenus produits ;
   - **accès réseau au segment** ? des noms, pas une intention ;
   - **expérience pertinente** ? et dosée : une expérience massive dans un autre type de marché est un risque, pas un atout ;
   - **récit crédible** aux yeux du client ?

Termine par les contraintes dures qui borneront la suite : perte acceptable, temps disponible, lignes rouges.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

L'échange se fait dans le chat, une question à la fois, quel que soit le format choisi. Le format ne concerne que la synthèse finale.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : forces filtrables (étayées / déclarées), épisode source au clic, contraintes dures toujours visibles ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] Une seule question par tour a été posée, tout au long de l'échange.
- [ ] Aucune question orientée ni suggérant sa réponse.
- [ ] Les trois inventaires de moyens sont couverts séparément.
- [ ] Le réseau est nommé — au moins trois personnes appelables.
- [ ] Chaque force est soit adossée à un épisode daté, soit classée « déclarée non vérifiée ».
- [ ] La question de scénario richesse/contrôle a été posée et la motivation dominante est notée.
- [ ] La perte acceptable est chiffrée en argent **et** en mois.
- [ ] Les incohérences relevées sont nommées, pas lissées.
- [ ] Le founder-market fit est formulé comme hypothèse à retester, jamais comme verdict.
- [ ] Aucun profil de personnalité ni étiquette psychologique.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Auto-évaluation flatteuse non triangulée** | Forces en adjectifs, sans preuve | Un épisode concret et daté par force ; sinon « déclarée non vérifiée » |
| **Passion déclarée prise pour obsession** | « Ce sujet me passionne », aucun comportement passé | Tester le comportement : temps investi, nombre de praticiens consultés, contenus produits |
| **Tension richesse/contrôle ignorée** | Motivations en généralités — « liberté », « impact » | La question de scénario, obligatoire |
| **Profil traité comme un trait fixe** | L'échange dérive vers un test de personnalité | Recadrer en inventaire de moyens actionnables : ce que ce profil permet de faire dès demain |
| **Risque non quantifié** | Risques exprimés en émotions vagues | Chiffrer : montant, mois de trésorerie personnelle, coût d'opportunité |
| **Excès de confiance renforcé** | Le coach valide toutes les réponses | Creuser les incohérences. Le biais d'optimisme est massivement documenté : 81 % des entrepreneurs estiment leurs chances de succès à 70 % ou plus, sans corrélation avec les prédicteurs objectifs |
| **Batterie de questions** | Plusieurs questions dans le même tour | Une seule, puis écouter |
| **Réseau abstrait** | « J'ai un bon réseau dans le secteur » | Des noms, joignables cette semaine |

## Discipline de preuve

**Fait** = épisode concret, daté, vérifiable. **Déclaré** = affirmé sans preuve — à conserver, mais étiqueté. **À valider** = les convictions sur le marché et l'hypothèse de founder-market fit. Le founder-market fit est une heuristique d'investisseurs, pas un construit scientifique : grille de questionnement utile, jamais critère de verdict. Termine par les trois convictions les plus risquées du fondateur et, pour chacune, le test le moins cher qui la mettrait à l'épreuve.

## Calibrage par stade

- **Idée** — l'inventaire des moyens est l'essentiel : c'est lui qui déterminera quelles options sont réalistes. Insiste sur le réseau nommé.
- **Problème validé / MVP** — l'arbitrage richesse/contrôle et la perte acceptable deviennent décisifs : ils commandent les choix de financement.
- **Traction** — le sujet devient les lacunes d'équipe et la cohérence des décisions passées avec la motivation dominante.

Effectuation, dilemme richesse/contrôle, biais d'optimisme, chiffres et controverses : `references/founder-framing-canon.md`.
