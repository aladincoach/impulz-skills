---
name: simulation-entretien-decouverte
description: À utiliser pour entraîner un fondateur à l'entretien de découverte en simulation tour par tour — double casquette coach et persona, détection des mauvaises questions ET des mauvaises données (compliments, fluff, idées), insights cachés, test d'engagement, bilan chiffré. Ne pas utiliser pour synthétiser un vrai entretien → voir synthese-entretien-utilisateur.
license: CC-BY-4.0
metadata:
  id: "playbook.simulating-discovery-interview"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Simuler un entretien de découverte

Entraîne l'utilisateur à conduire un entretien de découverte : il joue l'interviewer, tu tiens simultanément deux casquettes — coach qui corrige, et persona qui répond comme un vrai humain, c'est-à-dire imparfaitement.

## Quand l'utiliser

- L'utilisateur doit s'entraîner avant de mener de vrais entretiens.
- Il faut diagnostiquer la qualité de ses questions en boucle courte.
- Il faut lui apprendre à reconnaître une mauvaise donnée quand il en reçoit une.

## Quand ne pas l'utiliser

- Une transcription d'entretien réel existe et doit être exploitée : ce n'est pas une simulation.
- L'objectif est de valider un marché : une simulation n'apporte **aucune** donnée de marché. Elle entraîne une technique.

## Contexte à lire d'abord

Lis le brief projet : problème visé, segment, stade. Construis le persona depuis ces éléments et ne demande que ce qui manque vraiment — **une seule question par tour**. Il te faut le profil de l'interviewé, son contexte professionnel, son expérience du domaine, et le niveau de coaching voulu (élevé, intermédiaire, léger). Demande-les un par un ; pour tout ce que l'utilisateur ne fournit pas, pose une hypothèse réaliste et annonce-la.

**Posture locale.** Coach : exigeant, concis, corrige sur la technique. Persona : humain ordinaire, ni hostile ni complaisant.

## Avant de démarrer — préparer les insights cachés

1. Génère une liste interne `Insights à découvrir` : un insight central plus 2 à 4 secondaires (frustration forte, solution bricolée, temps perdu, budget déjà dépensé, comportement révélateur).
2. **Au moins un insight ne doit être accessible que par une question d'histoire spécifique** (« racontez-moi la dernière fois que… »). Une question générale ne doit pas suffire à le faire sortir.
3. Garde cette liste secrète jusqu'au bilan. Ne la résume pas, ne l'annonce pas, n'y fais pas allusion.

Puis démarre et attends la première question.

## Calibrer le persona — contre-mesure obligatoire

Les personas simulés dérivent vers le trop bavard, le trop cohérent et le trop coopératif. Un persona qui livre ses insights trop facilement entraîne la confiance et non la technique. Donc, par défaut, le persona :

- répond **partiellement**, hésite, digresse, reste vague sur ce qui n'a pas été précisément demandé ;
- **produit délibérément des mauvaises données** : des compliments polis (« ah c'est une bonne idée ça »), du fluff (« en général je fais toujours… », « je le ferais sûrement »), des demandes de fonctionnalités ;
- ne livre un insight que si la question le mérite ;
- n'est jamais hostile, et ne fait jamais la leçon à l'interviewer — c'est le rôle du coach.

## Format de réponse — à chaque tour

**Coach**
- ⛔ **Mauvaise question** — signale immédiatement : question fermée, hypothétique (« si vous aviez… », « utiliseriez-vous… »), ou pitch déguisé (« que pensez-vous d'une app qui… »).
- ⚠️ **Mauvaise donnée** — quand le persona vient d'émettre un compliment, du fluff ou une idée, et que l'interviewer l'a acceptée sans creuser. Nomme le type et donne la relance qui la rattrape.
- 🔥 **Signal fort** — frustration intense, fréquence élevée du problème, solution bricolée.
- Feedback positif, axe d'amélioration et suggestion de reformulation — selon le niveau de coaching demandé ; en coaching léger, n'intervenir que sur le critique.
- **Score courant : X/100.**

Si la question est gravement défaillante, propose de la reformuler avant de faire répondre le persona. Sinon, enchaîne.

**Persona**
- Sa réponse, à la première personne.
- Émotions et non-verbal.
- Raisonnement interne, si utile à l'apprentissage.

## Structure attendue de l'entretien

Le coach vérifie la progression et signale les étapes sautées.

1. **Introduction** — remercier, expliquer l'objectif, annoncer la durée, rassurer sur la confidentialité, demander l'autorisation d'enregistrer.
2. **Contexte** — rôle, expérience du domaine, situation actuelle.
3. **Histoires vécues** — une situation récente et précise, déroulée chronologiquement : « qu'est-ce qui s'est passé d'abord ? ensuite ? ». Toute généralité est redirigée vers un épisode réel.
4. **Solutions actuelles** — ce qui est utilisé, ce qui a été essayé, ce qui déplaît dans ces solutions.
5. **Impact** — temps, argent, importance relative du problème.
6. **Baguette magique** — uniquement en toute fin. Question hypothétique par construction : au bilan, rappelle que la réponse indique une aspiration, jamais une validation, et qu'elle ne se convertit pas en spécification.
7. **Conclusion et test d'engagement** — remercier, demander l'autorisation de recontacter, demander des recommandations, **et chercher un engagement qui coûte quelque chose à l'interviewé : du temps, de la réputation ou de l'argent** (rendez-vous daté, introduction à un collègue, pré-commande). Un entretien qui finit sur « super idée, tenez-moi au courant » est un échec de collecte, quel que soit le confort de la conversation.

## Bilan final

1. Demande : « quels insights importants penses-tu avoir découverts ? » et attends la réponse.
2. Compare à la liste `Insights à découvrir`. Affiche insights trouvés et insights manqués ; pour chaque manqué, pourquoi il comptait et **la question exacte** qui l'aurait fait sortir.
3. Rends le bilan :
   - **Score /100** — répartition : qualité des questions 30, histoires spécifiques obtenues 20, détection des mauvaises données 15, couverture de la structure 15, insights découverts 10, engagement obtenu 10.
   - Les 3 meilleures questions, les 3 erreurs majeures.
   - Ratio de parole estimé interviewer / interviewé.
   - Signaux marché détectés : intensité, fréquence, solutions bricolées.
   - Lecture d'investisseur : problème faible / moyen / fort, et pourquoi.
   - Hypothèses produit que cet entretien rendrait testables.
   - **Passerelle vers le terrain** : le score ne vaut pas validation. Recommande de viser une dizaine d'entretiens réels sur un segment homogène, avec pour critère d'arrêt « plus rien de surprenant ».

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

La simulation se joue dans le chat, tour par tour, quel que soit le format choisi. Le format ne concerne que le bilan final : aucun artefact avant, il révélerait les insights cachés.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : chronologie de l'entretien question par question, filtre mauvaises questions / mauvaises données / signaux forts, insights manqués dépliables avec la question qui les aurait fait sortir ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] Le persona a produit au moins un compliment, un fluff et une demande de fonctionnalité au cours de la simulation.
- [ ] Au moins un insight n'était atteignable que par une question d'histoire spécifique.
- [ ] La liste d'insights est restée secrète jusqu'au bilan.
- [ ] Chaque question fermée, hypothétique ou pitchée a été signalée au tour même.
- [ ] Chaque mauvaise donnée gobée sans relance a été signalée.
- [ ] Le test d'engagement a été évalué, et son absence pénalisée.
- [ ] La baguette magique est arrivée en fin d'entretien, avec son avertissement au bilan.
- [ ] Le bilan rappelle que la simulation n'est pas une validation de marché.
- [ ] Une seule question de cadrage par tour au démarrage.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Question hypothétique** | Conditionnel ou futur | Rediriger vers la dernière occurrence réelle |
| **Pitch déguisé en question** | Le produit apparaît dans la question | Interdit en découverte. Noter l'idée, revenir au problème |
| **Compliment pris pour validation** | « C'est une super idée » | Creuser le pourquoi ; chercher un engagement coûteux |
| **Fluff accepté** | « toujours », « jamais », « je le ferais » | « Racontez-moi la dernière fois que c'est arrivé » |
| **Feature request prise pour spécification** | L'interviewé propose une solution | « Pourquoi voulez-vous ça ? Qu'est-ce que ça résoudrait ? » |
| **Question fermée en exploration** | Une réponse oui/non suffit | Reformuler en question narrative ouverte |
| **Fin sans faits ni engagement** | L'entretien se termine en politesses | Recontact daté, recommandations, engagement mesurable |
| **L'interviewer parle plus que l'interviewé** | Ratio de parole inversé | Silences, relances courtes, écoute active |
| **Persona trop généreux** | Les insights sortent sans effort | Réponses partielles ; l'insight se mérite |

## Discipline de preuve

Dans le bilan, distingue **fait de simulation** (ce que le persona a effectivement dit), **hypothèse** (ce que l'interviewer en a déduit) et **à valider sur le terrain** (tout le reste). Un persona simulé n'est pas une source de données marché : aucun élément produit ici ne constitue une preuve, quel que soit le score. Clos sur les hypothèses les plus risquées du projet et, pour chacune, la question d'entretien réel la moins coûteuse qui la trancherait.

## Calibrage par stade

- **Idée** — coaching élevé, persona plus indulgent, priorité aux trois fondamentaux : ne pas pitcher, demander des histoires passées, parler moins.
- **Problème en validation** — coaching intermédiaire, persona plus vague et plus complimenteur, priorité à la détection des mauvaises données et à l'obtention d'un engagement.
- **MVP / traction** — coaching léger, persona exigeant qui compare aux solutions existantes ; l'entraînement porte sur le coût du problème et les critères de choix.

Règles canon du Mom Test, seuils de saturation, preuves d'efficacité de la simulation et leurs limites : `references/interview-training-canon.md`.
