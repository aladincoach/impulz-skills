# Canon du test de landing page — benchmarks datés, utilisateurs synthétiques, éthique fake door

**Condition d'usage** — à lire pour citer un benchmark de conversion, quand l'utilisateur veut conclure quelque chose de la simulation, ou pour arbitrer un fake door. Une simulation ordinaire n'exige pas ce fichier.

Recherche documentaire du 2026-07-04. Titres de sources en langue originale.

> **Péremption.** Les benchmarks de conversion bougent chaque année — le rapport 2024 note une baisse générale liée à la chute de l'attention. **Ne cite jamais ces chiffres sans leur année.** Ce tableau est à réviser annuellement.

---

## 1. Benchmarks de conversion — édition 2024

Source unique : **Unbounce Conversion Benchmark Report 2024** (données Q4 2024 : 41 000+ landing pages, 464 M visiteurs, 57 M conversions). **Médianes**, non moyennes, pour neutraliser les valeurs extrêmes.

**Médiane globale toutes industries : 6,6 %.**

| Industrie | Médiane 2024 |
|---|---|
| Logiciel / SaaS | **3,8 %** |
| E-commerce | **4,2 %** |
| Services financiers | **8,4 %** |
| Événements et loisirs | **12,3 %** |

*Fourchette sectorielle complète : 3,8 % → 12,3 % sur les 9 industries du rapport. Chiffres sectoriels lus via reprises de presse (MarketingProfs, PR Newswire), page primaire partiellement accessible — fiabilité bonne, à re-sourcer avant tout usage en dur.*

| Canal d'acquisition | Taux moyen 2024 |
|---|---|
| Email | **19,3 %** |
| Paid social Meta | 12-17,9 % |
| Google paid search | 11,3 % |
| Paid search global | 10,9 % |
| YouTube | 6-9 % |
| LinkedIn | significativement plus bas |

> « Les visiteurs venant d'email convertissent ~60 % mieux que ceux des réseaux payants. »

**Heuristique praticienne pour smoke tests early-stage** : 10-15 % de clic sur l'appel à l'action = signal fort ; < 5 % = repositionner le message *(PainOnSocial, 2026 — **non vérifié**, aucune base académique, à présenter comme heuristique de praticien uniquement)*.

**Limite de comparabilité** : la « conversion » de ce rapport mélange des objectifs différents (lead, clic, achat) selon les pages, et l'échantillon est constitué de pages construites sur une seule plateforme — biais de sélection. Les médianes servent de repère, **pas d'étalon absolu**.

## 2. Ce que valent les utilisateurs synthétiques

La comparaison la plus citée (Nielsen Norman Group, réponses synthétiques confrontées à trois études réelles) conclut que les réponses des utilisateurs synthétiques sont **trop superficielles** et surtout **complaisantes** : elles encensent des concepts que de vrais utilisateurs ont ensuite questionnés ou rejetés.

**Le biais va dans la direction la plus dangereuse : le faux positif.**

Les revues académiques confirment : faible validité écologique, aplatissement des identités, adhérence de rôle superficielle, « des hypothèses construites sur des hypothèses ». Seules **35 %** des études utilisant des personas générés discutent la représentativité de ces personas.

**Position à tenir** : usage assumé en **idéation et préparation** — détecter les ambiguïtés évidentes d'une page avant de payer du trafic. **Jamais en validation.**

*Source : NN/g (comparaison synthétique vs réel) ; ACM Interactions, « The Synthetic Persona Fallacy » ; arXiv « Whose Personae? » (2025) ; arXiv « The Illusion of Intervention » (2026).*

## 3. La hiérarchie des signaux

> visite < clic sur l'appel à l'action < email < inscription qualifiée < **précommande / paiement**

Les compliments et les intentions déclarées ne coûtent rien, donc ne valent rien. Seuls comptent les engagements qui coûtent : temps, réputation, argent. Formule praticienne : *les likes et les emails sont des métriques de vanité, les cartes bancaires sont la vérité.*

Suivre aussi la **persistance** : confirmation d'email, réponse à une relance.

*Source : Fitzpatrick, The Mom Test (2013) ; guides smoke test (CXL, Tradecraft).*

## 4. Le trafic doit ressembler au canal réel

Un smoke test alimenté par le réseau personnel du fondateur, des communautés d'early adopters ou du trafic de curiosité produit des **faux positifs structurels**. La source de trafic doit être documentée et choisie pour ressembler au canal d'acquisition réel — d'où les écarts massifs par canal du tableau ci-dessus.

## 5. Éthique du fake door

Un fake door — bouton vers une offre ou une fonctionnalité inexistante — est acceptable sous quatre conditions :

1. message honnête après le clic (« en construction ») ;
2. option de liste d'attente ;
3. aucune collecte de paiement sous prétexte trompeur ;
4. exclusion des parcours sensibles (paiement, sécurité).

Sur un **produit existant**, où la confiance est déjà engagée, plusieurs praticiens le déconseillent totalement ; sur une landing page pré-produit, il pose beaucoup moins de problème. **Zone grise juridique** dès qu'on collecte des emails ou des paiements sous un prétexte trompeur.

**Alternatives propres** : la précommande remboursable et la liste d'attente honnête — preuve plus forte et éthiquement plus sûre.

*Source : Chameleon ; Amplitude ; ProdPad ; Stanier (guides 2024-2026) — consensus praticien.*

## 6. Seuils pré-engagés

Métrique, seuil chiffré et durée fixés **avant** le lancement, comme pour tout test. Sinon toute lecture a posteriori devient une rationalisation. Fixer aussi un **volume minimal** avant lecture — règle praticienne : plusieurs centaines de visiteurs ciblés par variante *(ordre de grandeur, non vérifié académiquement)*.

*Source : Bland & Osterwalder (2019) ; Camuffo et al. (2020).*

## 7. Ce qu'un smoke test ne mesure pas

Il mesure l'appétence pour la **promesse**, pas pour le produit. Un fort taux de conversion ne dit rien de l'usage ni de la rétention futurs : c'est une preuve de niveau **intermédiaire** dans la hiérarchie dire → faire → payer.

---

## Sources principales

- Unbounce, *Conversion Benchmark Report* (édition 2024) : https://unbounce.com/conversion-benchmark-report/ — *What is the average landing page conversion rate? (Q4 2024 data)* : https://unbounce.com/average-conversion-rates-landing-pages/
- MarketingProfs, *Landing Page Conversion Benchmarks for 2024* : https://www.marketingprofs.com/charts/2024/52374/landing-page-conversion-benchmarks
- ACM Interactions, *The Synthetic Persona Fallacy: How AI-Generated Research Undermines UX Research* : https://interactions.acm.org/blog/view/the-synthetic-persona-fallacy-how-ai-generated-research-undermines-ux-research
- The Voice of User, synthèse de la comparaison NN/g synthétique vs réel : https://www.thevoiceofuser.com/the-largest-review-of-synthetic-participants-ever-conducted-found-exactly-what-youd-expect-synthetic-users-dont-work/
- arXiv (2025), *Whose Personae? Synthetic Persona Experiments in LLM Research* : https://arxiv.org/html/2512.00461v1
- arXiv (2026), *The Illusion of Intervention: Your LLM-Simulated Experiment is an Observational Study* : https://arxiv.org/pdf/2605.20767
- Fitzpatrick (2013), *The Mom Test* — synthèse : https://readingraphics.com/book-summary-the-mom-test/
- Chameleon, *Fake Door Testing — How it Works, Benefits & Risks* : https://www.chameleon.io/blog/fake-door-testing
- Amplitude, *What Is Fake Door Testing: Methods And Best Practices* : https://amplitude.com/explore/experiment/fake-door-testing
- CXL, *Guide to Smoke Testing* : https://cxl.com/blog/smoke-test/
