# Canon de l'entretien de découverte — Mom Test, seuils de saturation, limites de la simulation

**Condition d'usage** — à lire pour justifier une correction du coach, pour répondre à « combien d'entretiens dois-je faire ? », ou quand l'utilisateur conteste la valeur de l'exercice. La conduite d'une simulation ordinaire n'exige pas ce fichier.

Recherche documentaire du 2026-07-04. Titres de sources en langue originale.

---

## 1. Les trois règles du Mom Test

1. Parler de **la vie de l'interviewé**, pas de son idée.
2. Demander du **spécifique dans le passé**, pas des généralités ni des opinions sur le futur.
3. **Parler moins, écouter plus.**

*Source : Fitzpatrick, The Mom Test (2013) — référence praticienne canonique.*

## 2. Les trois mauvaises données, et leur relance

| Mauvaise donnée | Forme | Relance |
|---|---|---|
| **Compliment** | « C'est une super idée » — *fool's gold* | Pivoter vers le pourquoi ; chercher un engagement coûteux |
| **Fluff** | Générique (« je fais toujours… »), promesse (« je le ferais »), hypothétique (« je pourrais ») | Ancrer sur la dernière occurrence réelle |
| **Idée / feature request** | L'interviewé propose une solution | Creuser la motivation sous-jacente ; ne jamais prendre pour une spécification |

C'est la raison pour laquelle le persona simulé doit **produire** ces trois formes : on ne s'entraîne pas à détecter ce qu'on ne rencontre pas.

*Source : Fitzpatrick.*

## 3. Le test d'engagement

Un bon entretien se termine par un *commitment* ou un *advancement* : l'interviewé donne quelque chose qui **a un coût pour lui** — du **temps**, de la **réputation** ou de l'**argent** (rendez-vous de suivi, introduction à un collègue, pré-commande). Un entretien qui finit sur « super idée, tenez-moi au courant » est un échec de collecte.

*Source : Fitzpatrick.*

## 4. Ne jamais pitcher, et les trois erreurs YC

L'objectif est d'extraire de l'information, pas de vendre. Les trois erreurs les plus fréquentes : parler de son opinion ; parler de ses hypothèses au lieu de la vie de l'utilisateur ; trop parler.

**Les cinq questions de Migicovsky (YC)**, utilisables dans presque tout entretien :
1. Quelle est la partie la plus difficile de [X] ?
2. Racontez-moi la dernière fois que cela s'est produit.
3. Pourquoi était-ce difficile ?
4. Qu'avez-vous essayé pour le résoudre ?
5. Qu'est-ce qui ne vous plaît pas dans ces solutions ?

*Source : Blank, The Four Steps to the Epiphany ; Migicovsky, YC « How to Talk to Users ».*

## 5. Excaver l'histoire

Demander la dernière fois, dérouler **chronologiquement** (« qu'est-ce qui s'est passé d'abord ? ensuite ? »), rediriger toute généralité vers un épisode vécu. C'est la technique qui distingue un entretien qui produit des faits d'un entretien qui produit des opinions.

*Source : Torres, Continuous Discovery Habits (2021).*

## 6. Pourquoi la boucle courte

La pratique délibérée exige tâche ciblée + feedback rapide + répétition. En formation médicale, la simulation avec pratique délibérée surpasse la formation clinique traditionnelle — **taille d'effet 0,71** (méta-analyse sur 1990-2010). Le format « pause, feedback correctif, on rejoue » est validé en simulation médicale.

*Source : McGaghie et al. (2011).*

---

## Combien d'entretiens réels

**Académique**

| Source | Seuil | Condition |
|---|---|---|
| Guest, Bunce & Johnson (2006), étude fondatrice sur 60 entretiens | saturation largement atteinte à **~12** | population homogène, objectifs étroits |
| Hennink & Kaiser (2022), revue systématique de 23 tests empiriques | **9-17** | populations relativement homogènes |
| Hagaman & Wutich (2017), réanalyse cross-culturelle | **20-40** | métathèmes multi-sites, populations hétérogènes |

**Praticien**

- Alvarez, *Lean Customer Development* (2014) : premiers patterns vers **5** entretiens, patterns utiles après **~10** ; arrêter quand on n'entend plus rien de surprenant.
- Blank (Lean LaunchPad) : ~**10 entretiens/semaine, 100 en 10 semaines** — norme pédagogique, pas seuil de validité.
- Fitzpatrick : les premiers entretiens problème peuvent tenir en **10-15 min** ; continuer tant qu'on ne peut pas prédire les réponses.

**Ne jamais présenter « 12 entretiens » comme un seuil magique.** Les chiffres dépendent de l'homogénéité de la population, de la largeur de la question et de la définition retenue de la saturation (codes, métathèmes, saturation théorique). Le critère opérationnel le plus honnête reste « plus rien de surprenant ».

---

## Limites — à connaître et à énoncer

1. **La simulation ne remplace pas le terrain.** « Get out of the building » : la validation vient d'entretiens réels avec de vrais clients.
2. **Le transfert simulation → terrain n'est pas démontré** pour les entretiens de découverte spécifiquement. Les preuves d'efficacité viennent de la formation médicale ; l'extrapolation est plausible mais non testée.
3. **Les gains mesurés sont de la confiance auto-rapportée, pas de la performance.** Étude ChatGPT-4o voix comme patient simulé (27 étudiants en médecine, 3 universités, nov. 2024 – mars 2025) : utilité perçue médiane 3→4/5 (p = 0,010), confiance auto-rapportée +1 point de médiane (p < 0,001), volonté de répéter 4/5. **Pas de groupe contrôle, auto-déclaratif, petit échantillon** — preuve émergente, pas établie.
4. **Les personas LLM sont trop coopératifs.** La littérature sur les patients simulés note qu'ils sont plus bavards, plus cohérents et plus coopératifs que de vrais utilisateurs, et que l'évaluation de la fidélité des roleplays manque de standards. Un persona qui livre trop facilement **sur-entraîne la confiance et sous-entraîne la technique** — d'où la calibration obligatoire du protocole.
5. **Le poids de la pratique délibérée est débattu.** Les méta-analyses de Macnamara et al. lui attribuent une part de variance réelle mais plus faible que ce qu'affirmait Ericsson ; d'autres répliquent que ces méta-analyses sous-estiment l'effet faute d'individualisation. Le mécanisme « feedback court + répétition » reste consensuel.
6. **La baguette magique est en tension avec le Mom Test.** C'est une question hypothétique par construction. Des praticiens la défendent en toute fin d'entretien pour révéler le résultat désiré (proche du JTBD) ; Fitzpatrick la classerait dans le fluff. À conserver avec avertissement : la réponse est une aspiration, jamais une validation.

---

## Sources principales

- Migicovsky (Y Combinator), *How to Talk to Users* : https://jotengine.com/transcriptions/9NspFs3retzY9L4eUCxq0g — les cinq questions : https://www.startuparchive.org/p/eric-migicovsky-s-five-questions-you-can-ask-in-every-user-interview
- Fitzpatrick, *The Mom Test* — notes de synthèse : https://www.ricklindquist.com/notes/the-mom-test-by-rob-fitzpatrick
- Blank, *Customer Development* : https://steveblank.com/tag/customer-development/
- Torres / User Interviews, *How to Interview Customers Continuously* : https://www.userinterviews.com/blog/how-to-interview-customers-continuously-with-teresa-torres-of-product-talk
- Guest, Bunce & Johnson (2006), *How Many Interviews Are Enough?* : https://journals.sagepub.com/doi/10.1177/1525822X05279903
- Hennink & Kaiser (2022), *Sample sizes for saturation in qualitative research* : https://www.sciencedirect.com/science/article/pii/S0277953621008558
- McGaghie et al. (2011), *Does Simulation-based Medical Education with Deliberate Practice Yield Better Results?* : https://pmc.ncbi.nlm.nih.gov/articles/PMC3102783/
- PMC (2025), *Beyond Traditional Simulation: ChatGPT-4o Advanced Voice Mode for Communication Skills Practice* : https://pmc.ncbi.nlm.nih.gov/articles/PMC12175028/
- Roleplay-doh (2024), *Enabling Domain-Experts to Create LLM-simulated Patients* : https://arxiv.org/pdf/2407.00870

Autres sources consultées : Hagaman & Wutich, Macnamara, Springer 2021, Alvarez, Kauffman, Lenny's Newsletter, Awesome-LLM-Patient-Simulators.
