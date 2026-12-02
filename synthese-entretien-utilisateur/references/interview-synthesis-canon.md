# Canon de la synthèse d'entretien — règles sourcées, seuils de corpus, vérification

**Condition d'usage** — à lire quand la fiche doit être justifiée (pourquoi cette règle), quand l'utilisateur contexte une contrainte du protocole, ou quand la question porte sur le nombre d'entretiens nécessaires. La production d'une fiche ordinaire n'exige pas ce fichier.

Recherche documentaire du 2026-07-04. Titres de sources en langue originale.

---

## 1. Pourquoi chaque affirmation doit porter sa preuve

L'unité de connaissance est le **nugget** : `observation + preuve (verbatim, extrait, timestamp) + tags`. Trois composants, non deux. Un insight sans preuve attachée n'est pas un insight, c'est une opinion — et il devient invérifiable dès que le corpus grossit.

*Source : Sharon (système Polaris, WeWork, 2017) ; Pidcock, « What is Atomic UX Research? » — praticien, convergent.*

## 2. Pourquoi les guillemets sont mot à mot

L'analyse thématique exige que le rapport s'appuie sur des extraits **vifs et exacts** des données (phase 6). Paraphraser entre guillemets détruit la valeur probante et fabrique de fausses données.

**Risque spécifique d'une synthèse générée par un modèle** : lisser le langage parlé ou produire une citation plausible mais absente. C'est la raison d'être de la règle, et de la vérification par échantillonnage contre la transcription. Constat praticien largement partagé ; pas encore de littérature académique stabilisée sur ce cas d'usage précis — à traiter comme émergent.

*Source : Braun & Clarke (2006), phase 6 ; pratique NN/g.*

## 3. Pourquoi coder avant d'interpréter

Six phases : familiarisation → codes initiaux → recherche de thèmes → revue des thèmes → définition et nommage → rapport. Partir large, labels courts et clairs, laisser les thèmes émerger des données plutôt que plaquer une grille d'hypothèses.

*Source : Braun & Clarke (2006) — parmi les articles les plus cités des méthodes qualitatives ; NN/g, « Coding in Thematic Analysis ».*

## 4. Pourquoi chercher activement la contradiction

Le biais de confirmation privilégie les données conformes aux attentes. En synthèse il prend deux formes précises : le **tri sélectif des citations**, et l'**interprétation orientée des passages ambigus**. Contre-mesure praticienne : « research, don't validate ». Contre-mesure académique : relecture croisée d'échantillons par un tiers.

*Source : Wason (1960) ; NN/g, « Confirmation Bias in UX ».*

## 5. Pourquoi une fiche ne généralise jamais

Un entretien est un échantillon de 1. Les patterns ne se lisent qu'en agrégeant plusieurs entretiens d'un même segment. La fiche doit donc être conçue pour être agrégée — d'où l'exigence de tags stables.

*Source : Guest, Bunce & Johnson (2006) ; Alvarez (2014).*

## 6. Pourquoi synthétiser immédiatement, dans un format constant

Un « interview snapshot » par entretien — citation mémorable, faits rapides, opportunités exprimées, insights — sert d'index pour relire le corpus. Rythme recommandé : analyse courte après chaque entretien, synthèse hebdomadaire, analyse de fond périodique. Enregistrer et transcrire systématiquement.

*Source : Torres, Continuous Discovery Habits ; Mellinger, First Round Review (2023) — praticien, non quantifié expérimentalement.*

---

## Benchmarks chiffrés

Domaine pauvre en benchmarks : les chiffres pertinents portent sur le **corpus**, pas sur la fiche individuelle.

| Repère | Valeur | Source |
|---|---|---|
| Composants d'un nugget | 3 (observation, preuve, tags) | Sharon 2017 / Pidcock 2018 — praticien convergent |
| Phases d'analyse thématique | 6 | Braun & Clarke 2006 — académique canonique |
| Patterns exploitables | ~5-10 entretiens d'un même segment | Alvarez 2014 — praticien |
| Saturation | 9-17 entretiens, populations homogènes | Hennink & Kaiser 2022 — académique |
| Rythme d'analyse | après chaque entretien + hebdo + fond | Mellinger, First Round 2023 — non quantifié |
| Taux d'erreur synthèse humaine vs LLM | **non vérifié** — littérature émergente | — |

Conséquence pour le coaching : avant ~5 entretiens sur un segment, aucune lecture de pattern n'est légitime ; entre 9 et 17, la saturation devient plausible pour une population homogène. Ces seuils se citent comme ordres de grandeur, jamais comme garanties.

---

## Controverses et limites

1. **Fiabilité inter-codeurs.** Braun & Clarke (analyse thématique réflexive) contestent que l'accord inter-codeurs soit un critère de qualité pertinent — le codage est interprétatif par nature. D'autres traditions (codebook, content analysis) l'exigent. Position à tenir : la relecture croisée est une bonne pratique pragmatique, pas un fétiche statistique.
2. **Perte de contexte de l'atomic research.** Découper en nuggets peut détacher la citation de sa situation (ironie, contexte de la question posée). Réponse de Pidcock : le contexte dépend de la discipline d'usage du repository, pas du modèle. Contre-mesure : toujours lier le nugget à sa source complète — d'où la localisation obligatoire.
3. **Le nombre fixe d'insights n'a aucun fondement.** Forcer un compte pousse à fabriquer des insights faibles sur un entretien pauvre, ou à en tronquer sur un entretien riche. Aucune source ne soutient un nombre fixe — d'où la fourchette 3-7 et l'autorisation explicite d'en produire moins.
4. **Interdire toute interprétation ne fonctionne pas.** Une interdiction pure est contournée silencieusement. Un champ « Lecture du coach » explicitement étiqueté comme hypothèse est plus sûr qu'une prohibition — l'interprétation devient visible et contestable au lieu de se déguiser en fait.

---

## Sources principales

- Braun & Clarke (2006), *Using thematic analysis in psychology* : https://www.researchgate.net/publication/235356393_Using_thematic_analysis_in_psychology
- Hennink & Kaiser (2022), *Sample sizes for saturation in qualitative research* : https://www.sciencedirect.com/science/article/pii/S0277953621008558
- Guest, Bunce & Johnson (2006), *How Many Interviews Are Enough?* : https://journals.sagepub.com/doi/10.1177/1525822X05279903
- NN/g, *Confirmation Bias in UX* : https://www.nngroup.com/articles/confirmation-bias-ux/
- NN/g, *Coding in Thematic Analysis* : https://www.nngroup.com/videos/coding-thematic-analysis/
- Pidcock, *What is Atomic UX Research?* : https://blog.prototypr.io/what-is-atomic-research-e5d9fbc1285c
- Torres / User Interviews, *How to Interview Customers Continuously* : https://www.userinterviews.com/blog/how-to-interview-customers-continuously-with-teresa-torres-of-product-talk
- First Round Review, *The early user research playbook for founders* (Mellinger) : https://review.firstround.com/podcast/the-early-user-research-playbook-for-founders-jeanette-mellingers-expert-advice-for-validating-your-idea-with-high-quality-interviews/

Autres sources consultées : NN/g thematic-analysis, Maze, User Interviews field guide, Pidcock repository, Vappingo.
