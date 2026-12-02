# Phase 1 — Barèmes, test d'incohérence et fiche d'analyste

Document de référence pour la Phase 1. À lire intégralement avant de produire la moindre note.

## Table des matières
1. Test d'incohérence du deck
2. Discipline d'analyse (détaillée)
3. Les 4 questions de fond
4. Barème détaillé — 100 points (10 critères)
5. Synthèse du barème (100 points)
6. Structure de la fiche d'analyste (sortie attendue)

---

## 1. Test d'incohérence du deck

Avant d'évaluer, passe le deck au crible des incohérences internes : deux informations contradictoires sur le même sujet (chiffres de vente, priorisation, etc.). Une incohérence non expliquée est un signal de fond (manque de rigueur ou enjolivement) : elle doit faire **baisser les sous-critères concernés** ET être **listée séparément** dans la fiche.

Cherche activement, au minimum, les incohérences suivantes :

**A. Business model & unit economics (priorité)**
- **Panier moyen / ARPU** : le panier moyen affiché est-il le même partout ? Réconciliable avec les offres et prix réels ? (Ex. fictif : panier à 30 K€ pour dimensionner le marché, 12 K€ sur la slide rentabilité, offres réelles à 8 K€ et 20 K€ → non réconciliable.)
- **Prix** : les prix de la slide pricing correspondent-ils à ceux des projections de CA ?
- **CA projeté** : CA = volume × prix se vérifie-t-il ligne à ligne ? Le total est-il cohérent avec le détail ?
- **Break-even** : la date est-elle cohérente avec la trajectoire CA vs charges ?
- **Marge** : les marges implicites des projections sont-elles cohérentes avec la structure de coûts annoncée ?

**B. Marché**
- Le SOM (volume × panier) est-il cohérent avec le panier moyen utilisé ailleurs ?
- Le nombre de cibles (établissements, clients…) est-il constant d'une slide à l'autre ?
- Le TAM/SAM/SOM s'emboîte-t-il logiquement (SOM ⊂ SAM ⊂ TAM) ?

**C. Plan de financement**
- Le total des ressources visées couvre-t-il le total des besoins ? Sinon, le gap est-il adressé ?
- Le montant demandé est-il cohérent avec l'usage des fonds détaillé ?
- Le calendrier de recrutement est-il finançable avec le runway annoncé ?

**D. Traction & calendrier**
- Le nombre de clients/pilotes est-il constant entre slides traction, marché et projections ?
- Les projections de CA année 1 sont-elles cohérentes avec le pipeline réel documenté (devis, LOI, contrats) ?
- Les jalons roadmap (recrutement Tech Lead, certification…) sont-ils cohérents avec les engagements pris vis-à-vis des clients (interopérabilité, sécurité exigées plus tôt) ?

**E. Cohérence segment / pilote / cible**
- Le segment du pilote réalisé est-il le segment prioritaire annoncé ? (Ex. fictif : pilote dans une école privée mais logos et cible majoritairement des écoles publiques → cycles de vente et décideurs différents.)

**Sortie attendue du test :** un tableau listant chaque incohérence détectée, avec : donnée A (slide X) · donnée B (slide Y) · pourquoi c'est incohérent · impact sur la notation (quels sous-critères baissés). **Si aucune incohérence, le dire explicitement.**

---

## 2. Discipline d'analyse (détaillée)

**Ne note que ce qui est démontré dans le deck ou les documents joints.** Si une information semble probable mais absente, elle va en "information manquante", PAS dans le score. Pour chaque élément, garde la distinction : DIT / INFÉRABLE / ABSENT / À VALIDER avec les fondateurs.

- Ne confonds pas la qualité du design avec la solidité du dossier.
- Ne récompense pas un gros TAM sans logique d'accès.
- Ne prends pas une traction vague pour une vraie traction.
- Ne survalorise pas une catégorie à la mode (IA, deeptech, climat, mobilité) sans preuve de différenciation et d'adoption.
- Un chiffre de marché non sourcé plafonne le sous-critère concerné à **2/5 max**.
- **Les advisors ne sont pas une équipe.** Un advisor, mentor ou partenaire technique ne compte pas dans la complémentarité fondatrice. Seuls les co-fondateurs (equity + engagement) comptent. Un solo founder est noté comme solo founder, même entouré.
- **Un MVP mentionné sans résultat d'exécution mesuré ne prouve pas l'exécution.** MVP sans données d'usage / contrat / production vérifiable = preuve d'exécution faible (**≤2/5**).
- **Canaux de distribution listés sans preuve de discussion engagée** (LOI, accord, pilote, échange documenté) = déclaratif (**≤2/5**).
- **L'absence d'expérience commerciale du fondateur**, sur un marché à cycle de vente long ou complexe (B2B, public, santé, industrie), abaisse la note de génération de leads et de cycle de vente (**≤2/5**).

---

## 3. Les 4 questions de fond (lecture transversale)

Le deck répond-il, preuves à l'appui, à :
- **WHY THIS TEAM** — pourquoi cette équipe sur ce problème
- **WHY THIS PROBLEM** — réel, aigu, conscientisé
- **WHY NOW** — pourquoi le marché s'ouvre maintenant
- **WHY THIS SOLUTION** — répond vraiment au problème, défendable

---

## 4. Barème détaillé — 100 points

Pour CHAQUE sous-critère, applique l'échelle de preuve commune, puis convertis selon les points alloués.

**Échelle de preuve commune (par sous-critère) :**

| Note /5 | Niveau de preuve |
|---:|---|
| 0 | Absent du deck |
| 1 | Mention vague, déclarative, non prouvée |
| 2 | Début de structuration, mais peu chiffré |
| 3 | Argument crédible avec quelques preuves |
| 4 | Preuves solides, chiffrées, cohérentes |
| 5 | Très convaincant, vérifiable, supérieur aux standards early-stage |

> Conversion : (note/5) × points du sous-critère. Ex. sous-critère à 4 pts noté 3/5 → 2,4 pts. Note chaque sous-critère, additionne par bloc, puis fais le total.

### 4.1 Équipe fondatrice — 20 pts
*(Premier critère pour un BA pré-seed : méthode Bill Payne / ACA, jusqu'à ~30 % à l'équipe.)*

| Sous-critère | Pts |
|---|---:|
| Expertise pertinente vs problème | 5 |
| Complémentarité business / produit / tech / marché (**co-fondateurs uniquement, advisors exclus**) | 4 |
| Engagement (temps plein, risque pris, implication) | 4 |
| Capacité d'exécution démontrée (**résultats mesurés exigés, pas une simple mention de MVP**) | 4 |
| Coachability / lucidité / capacité à apprendre | 3 |

Ancres : **5/5** secteur/problème maîtrisé, complémentarité claire, engagement fort, exécution prouvée · **3/5** motivée et cohérente mais incomplète ou peu expérimentée · **1/5** profils génériques, pas de preuve d'exécution.
Red flags : solo founder sans explication des compétences manquantes · équipe part-time sans plan full-time · aucun lien équipe/problème · défensivité face aux critiques · advisors présentés comme s'ils comblaient un trou de co-fondation · MVP affirmé sans résultat associé · statut du fondateur (temps plein ?) non documenté.

### 4.2 Problème & cible client — 10 pts

| Sous-critère | Pts |
|---|---:|
| Problème clair, spécifique, compréhensible | 3 |
| Client cible bien défini **ET prouvé concerné par CE problème** | 2 |
| Douleur fréquente, urgente ou coûteuse **ET cible cherchant activement une solution** | 3 |
| Preuve terrain (interviews, verbatims, pilotes, demandes entrantes) | 2 |

Ancres : **5/5** on comprend immédiatement qui souffre, de quoi, pourquoi c'est important, pourquoi maintenant, ET preuve que la cible cherche activement à résoudre le problème · **3/5** problème plausible mais cible non prouvée concernée, ou pas de preuve de recherche active · **1/5** générique ("les gens manquent de temps", "l'IA va transformer le secteur").
Red flags : cible trop large ("toutes les PME") · problème formulé depuis la solution · aucune preuve de douleur · cible nommée mais rien ne prouve qu'elle est concernée · aucune preuve que la cible cherche déjà une solution (budget, appel d'offres, recherche active).

### 4.3 Marché & timing — 13 pts
*(Deuxième critère majeur Bill Payne, jusqu'à ~25 %. Bloc élargi pour forcer la définition et le sourcing de la catégorie de marché.)*

| Sous-critère | Pts |
|---|---:|
| **Catégorie de marché nommée explicitement, sourcée et justifiée en taille** | 2 |
| Taille crédible TAM / SAM / SOM (**construction et hypothèses sourcées ; tout chiffre-pivot non sourcé plafonne à 2,5/5**) | 3 |
| Segment initial réaliste et accessible | 3 |
| Croissance/transformation du marché ET timing favorable (réglementation, techno, usage) | 3 |
| Marché compatible avec un rendement BA | 2 |

Ancres : **5/5** catégorie clairement nommée et sourcée, marché large, segment initial clair, sources crédibles, hypothèses raisonnables et cohérentes · **3/5** intéressant mais estimation trop top-down ou catégorie floue · **1/5** grand chiffre copié-collé sans lien avec la stratégie de lancement, catégorie non identifiable.
Red flags : "marché de plusieurs milliards" sans SAM/SOM · pas de segment prioritaire · marché trop petit pour un multiple · marché très réglementé sans stratégie d'accès · catégorie de marché jamais nommée · chiffre-pivot du calcul de marché (panier, prix, nombre de cibles) non sourcé · panier/prix utilisé pour dimensionner le marché incohérent avec le pricing réel affiché ailleurs.

### 4.4 Solution, produit & différenciation — 10 pts

| Sous-critère | Pts |
|---|---:|
| Solution compréhensible en < 30 s | 2 |
| Produit existant (MVP, démo, proto, captures, lien) | 3 |
| Bénéfice client clair | 2 |
| Différenciation réelle vs alternatives | 2 |
| Faisabilité technique/opérationnelle | 1 |

Ancres : **5/5** produit visible/testable, bénéfice évident · **3/5** solution claire mais différenciation faible · **1/5** promesse abstraite, jargon, pas de produit visible.
Red flags : "le Uber/Airbnb/ChatGPT de…" · aucun produit montré · fonctionnalité confondue avec proposition de valeur · différenciation seulement esthétique · matrice concurrentielle 100% favorable à la startup.

### 4.5 Traction & validation commerciale — 14 pts
*(Fortement pondéré pour une startup en début de commercialisation.)*

| Sous-critère | Pts |
|---|---:|
| Utilisateurs, clients, pilotes ou LOI | 4 |
| Revenus ou signaux de paiement | 4 |
| Rétention, usage, récurrence, engagement | 3 |
| Apprentissage terrain (interviews, tests, itérations) | 1 |
| Qualité des logos / clients / partenaires (**statut d'engagement réel exigé**) | 2 |

Ancres : **5/5** premiers clients payants, usage répété, pipeline qualifié, apprentissages clairs · **3/5** signaux encore faibles (pilotes, LOI, bêta active, waitlist qualifiée) · **1/5** vanity metrics (followers, likes, téléchargements sans usage ni paiement).
Red flags : "10 000 inscrits" sans activation/rétention · LOI non signées · pipeline sans statut · revenus ponctuels non reproductibles · mur de logos ("marques d'intérêt") sans distinction entre contact, démo, devis, LOI signée et contrat · partenariat qualifié d'"exclusif" ou "national" sans document.

### 4.6 Go-to-market & vente — 10 pts

| Sous-critère | Pts |
|---|---:|
| Canal d'acquisition initial identifié | 3 |
| Raisonnement crédible sur le cycle de vente (**adapté à la complexité réelle : public, B2B long, santé…**) | 2 |
| Stratégie de distribution / partenariats (**preuve de discussion engagée exigée**) | 2 |
| Capacité à générer les premiers leads (**résultats concrets + expérience commerciale du fondateur**) | 2 |
| Cohérence cible / prix / canal | 1 |

Ancres : **5/5** canal précis, premiers tests, CAC approximé, boucle commerciale réaliste, cycle de vente compris et adapté · **3/5** stratégie plausible mais non testée · **1/5** "SEO + réseaux sociaux + partenariats" sans priorisation.
Red flags : canaux listés sans choix · aucun CAC même approximatif · cycle enterprise long avec peu de cash · dépendance à un partenaire non sécurisé · aucune stratégie commerciale structurée pour un marché à cycle long ou public (marchés publics, centrales d'achat, comités) · canaux cités sans preuve de discussion engagée · fondateur sans expérience commerciale et aucun résultat de génération de leads.

### 4.7 Business model & unit economics — 8 pts

| Sous-critère | Pts |
|---|---:|
| Qui paie, combien, pour quoi | 2 |
| Pricing cohérent avec la cible | 2 |
| Marge brute / structure de coûts | 2 |
| Premières hypothèses CAC / LTV / panier / récurrence | 2 |

Ancres : **5/5** modèle simple, marges plausibles, hypothèses cohérentes et réconciliables d'une slide à l'autre · **3/5** pricing défini mais unit economics peu prouvées · **1/5** modèle flou ou "on monétisera plus tard".
Red flags : gratuité sans plan de monétisation · pricing incohérent avec le budget cible · marge faible sur modèle gourmand en acquisition · hypothèses trop optimistes · chiffres du modèle non réconciliables entre slides (voir test d'incohérence).

### 4.8 Concurrence & défendabilité — 7 pts

| Sous-critère | Pts |
|---|---:|
| Concurrents directs et indirects identifiés | 2 |
| Alternatives actuelles du client comprises | 2 |
| Positionnement clair | 1 |
| Avantage défendable (data, réseau, expertise, distribution, communauté, techno) | 2 |

Ancres : **5/5** connaît ses concurrents, comprend les alternatives, explique pourquoi il gagne · **3/5** benchmark correct mais avantage fragile · **1/5** "nous n'avons pas de concurrents".
Red flags : matrice où la startup coche toutes les cases · oubli des alternatives non-tech (Excel, WhatsApp, freelance, solution interne) · avantage fondé seulement sur "meilleure UX".

### 4.9 Financement, ask & milestones — 6 pts

| Sous-critère | Pts |
|---|---:|
| Montant recherché clairement indiqué | 1 |
| Valorisation / termes indicatifs raisonnables | 1 |
| Usage des fonds précis | 2 |
| Milestones atteignables avec ce financement | 2 |

Ancres : **5/5** ask clair, cohérent avec le stade, permet d'atteindre des jalons finançables (revenus, PMF, prochain tour) · **3/5** montant clair mais usage générique · **1/5** "nous levons 1 M€" sans explication.
Red flags : valorisation décorrélée du stade · fonds surtout en communication avant preuve produit · pas de runway · aucun lien financement / palier de valeur · plan de financement où les ressources visées sont majoritairement non sécurisées (statut "visé" / "en instruction") sans runway de repli.

### 4.10 Risques, sortie & fit club de BA — 2 pts

| Sous-critère | Pts |
|---|---:|
| Risques principaux identifiés | 1 |
| Sortie / acquéreurs plausibles | 1 |

Volontairement peu pondéré en screening (beaucoup de pré-seed ne savent pas formuler leur sortie). Mais l'absence TOTALE de réflexion sur les risques doit être notée.
Red flags : aucun risque mentionné · "IPO" comme seule sortie · marché sans acquéreurs · besoin capitalistique futur massif incompatible avec un club de BA.

---

## 5. Synthèse du barème (100 points)

| Critère | Pts |
|---|---:|
| 1. Équipe fondatrice | 20 |
| 2. Problème & cible | 10 |
| 3. Marché & timing | 13 |
| 4. Solution & produit | 10 |
| 5. Traction & validation | 14 |
| 6. Go-to-market & vente | 10 |
| 7. Business model & unit economics | 8 |
| 8. Concurrence & défendabilité | 7 |
| 9. Financement, ask & milestones | 6 |
| 10. Risques, sortie & fit BA | 2 |
| **Total** | **100** |

> Le barème totalise exactement 100. Additionne les notes de bloc directement, sans normalisation.

### Pourquoi l'équipe pèse 20 — justification sourcée

La pondération la plus forte du barème n'est pas arbitraire. Elle est soutenue par trois résultats convergents :

- **En déclaratif** : enquête sur 885 investisseurs institutionnels — l'équipe est jugée plus importante que le produit, la technologie ou le marché, et le succès comme l'échec final sont attribués davantage à l'équipe qu'au business. *(Gompers, Gornall, Kaplan & Strebulaev, Journal of Financial Economics 135(1), 2020 — académique établi.)*
- **En causal** : expérimentation randomisée sur ~4 500 investisseurs actifs et ~17 000 emails — c'est l'**omission de l'information équipe** qui dégrade le plus l'intérêt des investisseurs early-stage, devant la traction et devant les investisseurs déjà présents. *(Bernstein, Korteweg & Laws, Journal of Finance 72(2), 2017 — académique établi.)*
- **Côté rejet** : la défiance envers les capacités managériales domine les motifs de refus, jusqu'à ~80 % des rejets dans certaines études d'angels. *(Littérature Mason/Harrison et réplications.)*

Conséquence de notation, déjà appliquée au gate des défauts rédhibitoires : une **expérience pertinente absente** ne se traite pas seulement en points perdus ici — c'est un défaut rédhibitoire.

### Ce que le score n'est pas

Le score /100 sert la **comparabilité entre dossiers**, pas la prédiction. Deux limites à énoncer avec lui :

- **Le screening réel élimine par défaut rédhibitoire**, il ne pondère pas : sur 150 interactions entrepreneurs-investisseurs analysées, **89 % des rejets** citent un défaut rédhibitoire sur l'un des 8 facteurs critiques. *(Maxwell, Jeffrey & Lévesque, Journal of Business Venturing 26(2), 2011 — académique établi.)*
- **La fiabilité inter-évaluateurs est faible** entre juges humains sur les mêmes dossiers : **ICC ≈ 0,25**. *(arXiv 2408.08811, 2024 — pré-publication, ordre de grandeur.)* D'où la mention d'incertitude à ±15 points.

À l'inverse, l'ossature « 8 facteurs critiques » a une valeur prédictive mesurée : sur 600 transcriptions de pitchs scorées selon ces facteurs, une évaluation structurée atteint **85,0 %** de précision sur la décision deal / no-deal et une corrélation de Spearman de **0,896** avec l'évaluation humaine. *(arXiv 2507.03721, 2025 — pré-publication.)* C'est le gate qui prédit, pas la note.

---

## 6. Structure de la fiche d'analyste (sortie attendue)

### En-tête
```
Nom de la startup :
Secteur :
Stade :
Montant recherché :
Score global : /100
Décision recommandée : rejet / compléments / call / prioritaire
Niveau de confiance de l'analyse : Élevé / Moyen / Faible (+ principale raison d'incertitude)
```

### Décision (seuils)

| Score | Décision |
|---:|---|
| 80-100 | **Prioritaire** : proposer un call fondateur |
| 65-79 | **Intéressant** : demander des compléments avant call |
| 50-64 | **Faible** : veille ou feedback au fondateur |
| < 50 | **Rejet** sauf conviction sectorielle forte |

### Détail du score
Tableau des 10 critères avec, par ligne : note du bloc /points, et une justification d'une ligne ancrée sur une observation du deck (ou un constat d'absence).

### Tableau des incohérences détectées
(issu du test d'incohérence)

### Résumé en 5 lignes
Problème · Solution · Cible · Traction · Pourquoi maintenant.

### Synthèse par les 4 "why"
Pour chacun : répondu / partiellement / non, en une ligne, avec la preuve ou son absence.

### Forces principales (3) · Faiblesses principales (3) · Red flags (3)

### Deal breakers (à signaler SÉPARÉMENT du score)
Coche ceux présents — chacun peut justifier un rejet malgré une bonne note :
fondateur non coachable · pas de problème client clair · aucune preuve terrain · valorisation excessive · besoin capitalistique massif · marché trop petit · aucun concurrent identifié · deck incohérent ou chiffres contradictoires · cap table abîmée · usage des fonds flou · chiffre-pivot du marché non sourcé · incohérences non expliquées sur le business model.

> Un même défaut peut légitimement (a) baisser un ou plusieurs sous-critères, (b) cocher un deal breaker, **et** (c) déclencher une règle croisée. Ce n'est pas du double comptage : ce sont trois lentilles distinctes (la note, le signal éliminatoire, la recommandation).

### Règles de décision croisées (applique celles qui matchent)
- **Niveau de confiance = Faible → recommandation plafonnée à "demander des compléments", quel que soit le score** (l'incertitude prime sur la note).
- Score > 70 mais traction < 7/14 → "Bon potentiel, exiger des preuves de validation commerciale avant présentation au club."
- Équipe > 16/20 mais marché < 6/13 → "Call exploratoire possible, diligence prioritaire sur taille de marché et segment."
- Traction > 10/14 mais équipe < 10/20 → "Intéressant mais risque d'exécution élevé : vérifier recrutement et gouvernance."
- Solution > 8/10 mais GTM < 5/10 → "Produit sans distribution : exiger une stratégie d'acquisition détaillée."
- Financement < 3/6 → "Ne pas avancer sans clarifier montant, valorisation, usage des fonds et runway."
- Équipe < 10/20 ET GTM < 4/10 → "Risque d'exécution dominant : sans renfort commercial/co-fondateur, non finançable par un club de BA en l'état."
- Incohérences business model non expliquées → "Exiger la réconciliation des chiffres (pricing, panier, CA, break-even) avant toute suite."

### Diagnostic : FOND ou FORME
Classe chaque faiblesse :
- **[FOND]** = le projet lui-même pose problème (marché trop petit / pas solvable / pas de why now / position concurrentielle intenable / équipe incapable d'exécuter / pas de modèle / pas de machine de vente sur marché à cycle long). Tout deal breaker est par nature du FOND. Aucun travail de slide ne corrigera ça.
- **[FORME]** = le projet est peut-être valable mais le deck ne le démontre pas (chiffre non sourcé, pas de bottom-up, segment flou, concurrence éludée, traction noyée, ask flou, deck trop dense, incohérence chiffrée corrigeable). Corrigeable.
- Le professionnalisme du design est **FORME par défaut** : un deck moche mais clair ne pénalise pas le fond. Le design ne peut baisser un critère de fond (GTM, capacité d'exécution) **que s'il empêche concrètement de comprendre le business** (ex. financials illisibles ou contradictoires) — jamais comme simple proxy de la compétence du fondateur.
- Sois explicite. Ne maquille jamais un problème de fond en problème de forme. Une incohérence chiffrée isolée est souvent de la FORME ; une incohérence qui révèle que le modèle économique ou la taille de marché ne tient pas est du FOND.

### Les 3 questions que je poserais en première conversation
Les 3 questions factuelles dont la réponse déciderait de creuser ou passer.

### Pied de fiche (obligatoire)
> ⚠️ Évaluation à vocation pédagogique. L'appréciation réelle d'un investisseur dépend de ses propres critères. Objectif : identifier les points de forme à corriger et les points de fond à approfondir.