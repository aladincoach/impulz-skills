---
name: cartographie-parties-prenantes
description: À utiliser pour cartographier qui décide, paie, utilise, prescrit et bloque un achat — comité réel plutôt que décideur unique, statu quo traité comme partie prenante, qualification mobilisateur/bavard/bloqueur, point d'entrée au plus petit comité viable. Ne pas utiliser pour comparer des offres concurrentes → voir analyse-concurrence.
license: CC-BY-4.0
metadata:
  id: "playbook.mapping-market-stakeholders"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Cartographier les parties prenantes

Reconstitue le comité qui décide réellement, y compris ceux qui ont intérêt à ce que rien ne bouge, et en déduit un point d'entrée et un message par rôle.

## Quand l'utiliser

- L'achat implique plusieurs personnes aux critères divergents.
- Il faut comprendre qui peut dire non, et pas seulement qui dit oui.
- Il faut choisir un point d'entrée dans une organisation ou un écosystème.

## Quand ne pas l'utiliser

- La question porte sur les offres comparées à l'achat plutôt que sur les personnes.
- L'achat est individuel et sans influence externe : la carte serait plus lourde que le sujet.

## Contexte à lire d'abord

Lis le brief projet : offre, segment, géographie, contraintes réglementaires. Lis les fiches d'entretien : elles révèlent les rôles réels, qu'aucun organigramme ne donne.

**Une question à poser en priorité si elle n'est pas déductible** : le contexte de vente — B2C, B2B petite entreprise, B2B grand compte, marché régulé — et l'ordre de grandeur du panier. Il commande toute la profondeur de la carte. Puis ne demande que ce qui manque, une question à la fois.

## Protocole

**1. Calibrer la carte au contexte.**

- **B2C** — carte simplifiée : acheteur, utilisateur, prescripteur.
- **B2B petite et moyenne entreprise** — attends-toi à 4 à 7 parties prenantes.
- **B2B grand compte** — attends-toi à 6 à 10 décideurs, parfois plus, sur plusieurs fonctions.
- **Marché régulé** — ajoute les autorités et les organismes de conformité, qui peuvent bloquer sans jamais apparaître dans la conversation commerciale.

**Une carte à décideur unique est fausse par construction** dès que la vente est complexe.

**2. Identifier les acteurs par rôle.** Décideur, payeur, utilisateur, prescripteur, gatekeeper technique, champion, régulateur. Chaque rôle a un **critère de victoire différent** : nomme-le. Pour chacun : ce qu'il gagne, ce qu'il risque, ce qui le ferait dire non.

**3. Ajouter le statu quo comme partie prenante — obligatoire.** Qui défend le processus actuel ? Quel est le coût perçu du changement ? Qui a peur de se tromper ? C'est statistiquement l'acteur numéro un : la majorité des deals perdus le sont sans décision, pas au profit d'un concurrent.

Distingue deux causes, qui n'appellent pas la même réponse :

- **préférence pour le statu quo** — l'existant est jugé suffisant ;
- **indécision** — peur de faire le mauvais choix. C'est la cause dominante.

Face à l'indécision, re-marteler le problème **aggrave** la perte. Il faut réduire le risque perçu du choix : périmètre réduit, réversibilité, garantie, étape intermédiaire.

**4. Qualifier les acteurs clés — mobilisateur, bavard ou bloqueur.** Le test est comportemental, pas relationnel :

- a-t-il **déjà fait aboutir un changement transverse** dans son organisation ?
- **challenge-t-il** l'information qu'on lui donne, ou approuve-t-il tout ?

Un contact enthousiaste qui approuve tout est presque toujours un bavard. Un sceptique qui conteste est souvent un mobilisateur. Le pouvoir d'influence hiérarchique ne prédit pas la capacité à construire le consensus — c'est celle-ci qui prédit l'adoption.

**5. Limiter et prioriser.** Huit à dix acteurs déterminants au maximum. Une carte de vingt-cinq acteurs sans hiérarchie ne produit aucune décision.

**6. Choisir le point d'entrée — plus petit comité viable.** Plus le comité à aligner est grand, plus la probabilité d'achat chute. Privilégie l'entrée qui minimise le nombre d'acteurs à convaincre pour un premier oui, quitte à élargir ensuite. Trace la chaîne d'influence qui en découle.

**7. Équiper le champion.** Le fondateur n'aura qu'une fraction du temps du comité : l'essentiel des discussions se tiendra sans lui. Les livrables recommandés doivent donc être des **outils que le mobilisateur utilisera en interne, seul** — dossier d'une page, comparatif, calcul de retour sur investissement — et pas seulement des messages clés.

**8. Décliner le message par rôle.** Retour sur investissement pour le payeur, effort et risque pour l'utilisateur, conformité et sécurité pour le gatekeeper, preuve et pairs pour le prescripteur. Un message unique pour tous est un anti-pattern documenté.

**9. Dater et prévoir la révision.** Les rôles changent en cours de cycle : un bloqueur juridique ou sécurité apparaît souvent tard. Nomme les acteurs susceptibles d'entrer en jeu plus tard.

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
3. l'interaction utile ici : carte des acteurs filtrable par rôle et par profil (mobilisateur, bavard, bloqueur), message adapté au rôle au clic, statu quo toujours visible ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] Le contexte de vente est explicite et la profondeur de la carte y correspond.
- [ ] Aucun acteur n'est étiqueté « le décideur » seul dans une vente complexe.
- [ ] Le statu quo figure dans la carte, avec ses défenseurs et le coût perçu du changement.
- [ ] Préférence pour le statu quo et indécision sont distinguées, avec des réponses différentes.
- [ ] Chaque acteur clé est qualifié mobilisateur / bavard / bloqueur, sur preuve comportementale.
- [ ] Chaque rôle porte son critère de victoire propre.
- [ ] Dix acteurs au maximum, priorisés.
- [ ] Le point d'entrée retenu minimise le nombre d'acteurs à aligner.
- [ ] Les livrables proposés sont utilisables par le champion sans le fondateur.
- [ ] Un message distinct par rôle.
- [ ] La carte est datée et signale les acteurs susceptibles d'apparaître plus tard.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Carte à décideur unique** | Un seul acteur marqué décideur, pas de comité | Reconstituer le comité réel ; demander « qui peut dire non ? » autant que « qui dit oui ? » |
| **Utilisateur enthousiaste pris pour un champion** | Le contact adore le produit mais n'a jamais porté de changement interne | Appliquer le test comportemental |
| **Statu quo absent** | Aucune ligne pour « ne rien faire » ni pour le processus actuel | L'ajouter systématiquement, avec ses forces réelles |
| **Indécision traitée comme une objection** | Le deal stagne, on répond en re-vendant le problème | Réduire le risque perçu du choix. Re-marteler le problème augmente la probabilité de perte |
| **Carte exhaustive non priorisée** | Vingt acteurs, zéro décision | Dix maximum, hiérarchisés, un point d'entrée choisi |
| **Message unique** | Un seul pitch pour tous les rôles | Décliner par critère de victoire |
| **Carte figée** | Aucune date, aucune anticipation des entrants tardifs | Dater ; nommer les bloqueurs potentiels de fin de cycle |
| **Organigramme pris pour carte d'influence** | Les rôles sont déduits des titres de poste | Le parcours d'achat est non linéaire : valider par des comportements observés |

## Discipline de preuve

**Fait** = rôle constaté dans un entretien ou un deal réel. **Hypothèse** = rôle déduit d'un titre ou d'un usage sectoriel — le statut par défaut de toute carte générée. **À valider** = ce qui changerait le point d'entrée s'il était faux. Les chiffres de taille de comité proviennent de recherches d'éditeurs de solutions commerciales, non publiées en revue à comité de lecture : les ordres de grandeur convergent entre sources indépendantes, les décimales relèvent du marketing de la recherche. Cite des ordres de grandeur. Termine par les hypothèses de rôle les plus risquées et la question la moins coûteuse pour trancher chacune.

## Calibrage par stade

- **Idée** — l'objectif est de savoir à qui parler pour apprendre, pas encore pour vendre. Carte courte, centrée sur qui vit le problème et qui a le budget.
- **Problème validé / MVP** — la carte se peuple des rôles réels rencontrés en entretien. C'est le moment de qualifier les mobilisateurs et de choisir le point d'entrée.
- **Traction** — la carte se nourrit des motifs réels de blocage observés dans le pipeline ; l'enjeu devient l'outillage du champion et la réduction du risque perçu.

Taille des comités, profils, chiffres du « no decision » et limites méthodologiques : `references/stakeholders-canon.md`.
