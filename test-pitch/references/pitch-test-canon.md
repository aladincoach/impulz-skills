# Canon du test de pitch — intention contre comportement, biais des personas simulés

**Condition d'usage** — à lire quand l'utilisateur veut conclure quelque chose du verdict, quand il conteste le caractère bloquant du test de reformulation, ou pour situer honnêtement la valeur d'une simulation. Un test ordinaire n'exige pas ce fichier.

Recherche documentaire du 2026-07-04. Titres de sources en langue originale.

---

## 1. Le feedback positif déclaratif ne vaut à peu près rien

Les trois types de mauvaises données : **compliments**, **flou** (généralités, hypothèses sur le futur) et **idées**. « C'est une super idée » est du bruit. Seuls comptent les faits passés, les engagements concrets et les objections précises.

*Source : Fitzpatrick, The Mom Test (2013) — praticien de référence. Ses règles convergent avec la recherche académique (désirabilité sociale, fiabilité supérieure des comportements passés), mais ce n'est pas une étude.*

## 2. Une intention déclarée surestime systématiquement le comportement

| Repère | Valeur | Source |
|---|---|---|
| Effet d'un changement d'intention sur le comportement | **d+ = 0,36** — un changement moyen-fort d'intention ne produit qu'un changement faible-moyen de comportement | Webb & Sheeran (2006), méta-analyse de 47 expériences |
| Corrélation intention-comportement, intentions **certaines** | **r = 0,64** | Synthèse Sheeran & Webb (2016) |
| Corrélation intention-comportement, intentions **incertaines** | **r = 0,41** | idem |

L'écart vient surtout des *inclined abstainers* : ceux qui déclarent vouloir agir, puis n'agissent pas. **La fermeté de l'intention est donc une information en soi** — d'où l'obligation de la qualifier.

**Limite** : cette méta-analyse porte sur des comportements individuels (santé, consommation). L'extrapolation aux décisions d'achat B2B ou d'investissement est plausible — le **sens** du biais est constant — mais son **ampleur** dans ces contextes est non vérifiée.

*Source : Webb & Sheeran (2006), Psychological Bulletin 132(2) ; Sheeran & Webb (2016) — académique établi.*

## 3. Comprendre avant d'aimer

Méthode du *five-second test* : exposer brièvement le message, puis demander « qu'est-ce que ce produit fait ? pour qui ? ». Seuil praticien courant : **~70 % de reformulations correctes** avant de tester autre chose.

*Seuil praticien UX, non académique, non vérifié comme norme. Source : Maze, Lyssna.*

## 4. Les biais documentés d'un persona simulé

| Biais | Effet |
|---|---|
| **Sycophancie** | Tendance à produire la réponse qui fait plaisir, dégradant la fidélité de la simulation |
| **Écrasement de la variance** | Réponses « moyennes », sous-représentation des cas minoritaires et des réactions dérangeantes |
| **Adhérence de rôle superficielle** | Le rôle est joué en surface, sans ses contraintes réelles |

La sycophancie est **structurelle** : les modèles optimisés pour être utiles divergent du comportement humain typique précisément là où la simulation exige de la friction — désaccord, rejet, indifférence. Une instruction « ne sois pas bienveillant » ne suffit pas : il faut des **contraintes structurelles** (objections obligatoires, coûts concrets, priorités concurrentes).

*Source : « LLM Social Simulations Are a Promising Research Method » (arXiv 2504.02234, 2025) ; « Whose Personae? » (AIES 2025) ; « SycEval: Evaluating LLM Sycophancy » (2025) — académique récent.*

## 5. Un seul évaluateur produit du bruit

| Repère | Valeur |
|---|---|
| Fiabilité inter-évaluateurs entre juges investisseurs humains | **ICC ≈ 0,25** |
| Cohérence LLM / juges | ICC ≈ 0,51 |
| Corrélation moyenne LLM / investisseur | 0,52 |

Le verdict d'un persona unique — humain ou simulé — ne doit **jamais** être présenté comme représentatif de « la cible ». D'où la variante à trois profils et la règle des convergences.

*Source : « Artificial Intelligence and Strategic Decision-Making: Evidence from Entrepreneurs and Investors » (arXiv 2408.08811, 2024) — pré-publication, ordre de grandeur.*

## 6. Ce qu'une évaluation structurée peut approcher

Une étude sur 600 transcriptions de pitchs rapporte **85,0 %** de précision sur la décision (deal / no-deal) et une corrélation de Spearman de **0,896** avec l'évaluation humaine structurée.

**Ce que cela ne dit pas** : qu'un persona prédit la décision d'**un** investisseur donné. C'est une prédiction d'**agrégat** sur un pipeline structuré, avec des critères imposés — pas une simulation libre de personnalité.

*Source : « Predicting Business Angel Early-Stage Decision Making Using AI » (arXiv 2507.03721, 2025) — pré-publication.*

## 7. La décision réelle se prend en minutes

Les business angels décident pendant ou juste après un pitch de 15 minutes ; les analystes de fonds passent 2 à 5 minutes par dossier. Et ces décisions varient fortement selon l'évaluateur.

*Source : Clark (2008), 24 business angels ; pratique déclarée des analystes, convergente avec les données DocSend.*

---

## Controverses

1. **Les personas synthétiques sont contestés comme méthode de recherche.** Une partie de la communauté UX/HCI les juge dangereux — données plausibles mais invalides, normalisation vers le groupe majoritaire, disparition des cas dérangeants. Une autre y voit un outil de préparation acceptable **si les limites sont affichées**. Position à tenir : outil d'entraînement et de déminage, **jamais de validation**.
2. **La simulation ne remplace jamais le terrain.** Convergence de toutes les sources : le test simulé sert à préparer — déminer les objections, corriger la clarté. La validation vient de vraies interactions avec de vrais décideurs, aux critères propres.

---

## Sources principales

- Fitzpatrick (2013), *The Mom Test* : https://www.momtestbook.com/ — synthèse : https://www.sachinrekhi.com/p/the-mom-test-rob-fitzpatrick
- Webb & Sheeran (2006), *Does changing behavioral intentions engender behavior change?*, Psychological Bulletin 132(2) ; Sheeran & Webb (2016), *The Intention–Behavior Gap* : https://compass.onlinelibrary.wiley.com/doi/abs/10.1111/spc3.12265
- Anthis et al. (2025), *LLM Social Simulations Are a Promising Research Method* : https://arxiv.org/pdf/2504.02234
- *Whose Personae? Synthetic Persona Experiments in LLM Research* (AIES 2025) : https://arxiv.org/pdf/2512.00461
- *SycEval: Evaluating LLM Sycophancy* (2025) : https://arxiv.org/html/2502.08177v4
- *Artificial Intelligence and Strategic Decision-Making* (2024) : https://arxiv.org/pdf/2408.08811
- *Predicting Business Angel Early-Stage Decision Making Using AI* (2025) : https://arxiv.org/abs/2507.03721
- Clark (2008), *The impact of entrepreneurs' oral 'pitch' presentation skills* : https://www.tandfonline.com/doi/abs/10.1080/13691060802151945
- Maze, *Five-Second Testing: Step-by-Step Guide* : https://maze.co/collections/user-research/five-second-test/
