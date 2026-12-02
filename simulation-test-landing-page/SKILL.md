---
name: simulation-test-landing-page
description: À utiliser pour simuler la visite d'une landing page puis en tirer un diagnostic UX priorisé — persona sous coût d'opportunité et autorisé à partir, signaux qualifiés en vanity metrics ou engagements, benchmarks de conversion par industrie et canal, checklist éthique fake door, protocole de test réel à seuils pré-engagés.
license: CC-BY-4.0
metadata:
  id: "playbook.simulating-landing-page-test"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Simuler un test de landing page

Repère les ambiguïtés et frictions évidentes d'une page **avant** de payer du trafic, puis produit le protocole de test réel. La simulation génère des hypothèses ; elle ne prédit pas le comportement.

## Quand l'utiliser

- Une landing page ou une maquette existe et doit être éprouvée avant diffusion.
- Il faut prioriser des corrections de clarté et de friction.
- Il faut concevoir le test réel qui suivra : canal, volume, métrique, seuil.

## Quand ne pas l'utiliser

- L'objectif est de valider la demande. Aucune simulation ne le fait — seul du trafic réel le fait.
- Du trafic réel est déjà disponible : analyse-le, il vaut infiniment mieux qu'un persona.

## Contexte à lire d'abord

Lis le brief projet et la page. Il te faut le **segment cible**, l'**industrie** et le **canal d'acquisition prévu** — les trois conditionnent toute lecture de conversion. Demande-les s'ils ne sont pas déductibles, une question à la fois.

## Cadrage à afficher en tête de restitution — obligatoire

> Cette simulation génère des hypothèses de friction et de clarté. Elle **ne prédit pas** le comportement réel : les personas simulés sont documentés comme trop complaisants, et encensent des concepts que de vrais utilisateurs questionnent ou rejettent ensuite. Le biais va donc dans la direction la plus dangereuse — le faux positif.

## Protocole

**1. Simuler la visite — sous contrainte anti-complaisance.**

Le persona n'est pas un évaluateur bienveillant. Impose-lui :

- un **coût d'opportunité** explicite : il allait faire autre chose, il a une trentaine d'onglets ouverts, cette page doit gagner son attention ;
- l'obligation, **pour chaque section**, de citer **au moins une raison de quitter la page** ;
- l'autorisation explicite de conclure **« je pars sans rien faire »** — c'est un résultat valide, souvent le plus instructif.

Restitue son parcours section par section : ce qu'il comprend, ce qu'il cherche, ce qui l'arrête, ce qui le fait douter, ce qu'il fait.

**2. Diagnostic expert.** Clarté de la promesse, hiérarchie de l'information, crédibilité, friction de l'appel à l'action, objections non traitées, cohérence entre le canal d'arrivée et le message.

**3. Qualifier chaque signal sur l'échelle d'engagement.** Pour chaque action recommandée, précise quel signal elle produira :

> visite < clic sur l'appel à l'action < email < inscription qualifiée < **précommande ou paiement**

Les emails froids et les clics sont des **métriques de vanité** ; ce qui coûte quelque chose est la vérité. Privilégie les recommandations qui font **monter** le test dans cette échelle — remplacer « laisse ton email » par une précommande symbolique quand c'est crédible.

**4. Situer les objectifs sur les bons benchmarks.** Un « bon » taux n'existe pas dans l'absolu : il se lit par **industrie** et par **canal**. Compare aux médianes du fichier de référence, en citant leur année. Comparer un smoke test logiciel à une médiane toutes industries est une erreur de lecture.

**5. Checklist éthique, si la page teste une offre inexistante (fake door).** Les quatre conditions :

- message honnête après le clic — « en construction », pas un formulaire trompeur ;
- option de liste d'attente ;
- **aucune collecte de paiement sous prétexte trompeur** ;
- **exclusion des parcours sensibles** — paiement, sécurité, santé.

Sur un produit existant où la confiance est déjà engagée, déconseille-le. Propose la **précommande remboursable** comme alternative : preuve plus forte, et éthiquement plus propre.

**6. Protocole de test réel — la vraie sortie de ce skill.** Termine par :

- le **canal** d'acquisition, choisi pour ressembler au canal réel — pas le réseau personnel du fondateur ;
- le **volume minimal** avant toute lecture, fixé à l'avance ;
- la **métrique** unique ;
- le **seuil de succès et le seuil d'échec, chiffrés** ;
- la **durée**.

Sans seuils pré-engagés, toute lecture a posteriori sera une rationalisation.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

Le cadrage obligatoire reste en tête de page, avant la conclusion.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : parcours section par section avec raison de quitter, filtre des recommandations par priorité et par niveau d'engagement, protocole de test réel copiable ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] Le cadrage sur la nature de la simulation figure en tête.
- [ ] Le persona était sous coût d'opportunité explicite.
- [ ] Chaque section a produit au moins une raison de quitter la page.
- [ ] L'option « je pars sans rien faire » était disponible et a été honnêtement envisagée.
- [ ] Chaque recommandation précise le signal qu'elle produira sur l'échelle d'engagement.
- [ ] Les benchmarks cités le sont par industrie **et** par canal, avec leur année.
- [ ] La checklist fake door est appliquée si l'offre n'existe pas.
- [ ] Le protocole de test réel est complet : canal, volume minimal, métrique, seuils, durée.
- [ ] Le canal proposé n'est pas l'entourage du fondateur.
- [ ] Les recommandations sont priorisées par effort et impact.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Simulation prise pour un test utilisateur** | La page est modifiée, ou la demande jugée validée, sur la seule foi du persona | Cadrage en tête + protocole de test réel en clôture, systématiquement |
| **Complaisance du persona** | Uniquement des réactions positives ou des critiques cosmétiques | Coût d'opportunité, une raison de partir par section, verdict négatif autorisé |
| **Métriques de vanité** | Le succès se mesure en vues, likes ou emails froids | Reporter la mesure sur l'échelle d'engagement ; suivre la persistance — confirmation d'email, réponse à une relance |
| **Trafic biaisé** | « J'ai partagé sur mon réseau et dans trois groupes » | Recruter du trafic sur le segment cible ; analyser les conversions par source |
| **Faux positif de curiosité** | Fort taux de clic sur le bouton, aucune suite | Mesurer l'étape suivante : inscription après le message honnête, réponse à la relance, acompte |
| **Conclusion sur volume trop faible** | Décision prise sur 30 visiteurs et 2 conversions | Volume minimal fixé avant lecture ; sinon le résultat est anecdotique |
| **Benchmark unique appliqué partout** | Comparaison à un « 2-3 % » générique, hors industrie et hors canal | Médianes sectorielles et par canal, datées |
| **Confondre promesse et produit** | Fort taux de conversion lu comme preuve d'usage futur | Un smoke test mesure l'appétence pour la **promesse**, pas l'usage ni la rétention |

## Discipline de preuve

**Fait de simulation** = ce que le persona a fait sous les contraintes posées. **Hypothèse** = la friction supposée, la conversion attendue. **À valider** = tout ce qui concerne le comportement réel. Les études empiriques sur les utilisateurs synthétiques concluent à des réponses superficielles, complaisantes et à faible pouvoir prédictif — « des hypothèses construites sur des hypothèses ». Position à tenir : usage assumé en **idéation et préparation**, jamais en **validation**. Les benchmarks de conversion se périment chaque année : cite toujours leur date. Termine par les deux ou trois frictions les plus probables et le test réel le moins coûteux qui les confirmerait.

## Calibrage par stade

- **Idée** — l'objectif est la clarté de la promesse. Un test réel à faible volume suffit à trancher si le message est compris ; ne cherche pas de taux fin.
- **MVP** — monte dans l'échelle d'engagement : précommande ou acompte plutôt que collecte d'emails.
- **Traction** — les tests A/B sur trafic réel remplacent la simulation, qui n'a plus d'intérêt dès que des visiteurs existent.

Médianes de conversion par industrie et par canal (datées), preuves sur les utilisateurs synthétiques, éthique du fake door et sources : `references/landing-test-canon.md`.
