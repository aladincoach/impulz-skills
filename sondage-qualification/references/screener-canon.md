# Canon du screener — règles sourcées, chiffres de calibrage, dimensionnement

**Condition d'usage** — à lire pour justifier une contrainte du protocole, pour calibrer les attentes de taux de réponse d'un entrepreneur, ou pour dimensionner une diffusion. La rédaction d'un screener ordinaire n'exige pas ce fichier.

Recherche documentaire du 2026-07-04. Titres de sources en langue originale.

---

## 1. Pourquoi jamais d'intention

La littérature sur les *stated preferences* documente un **hypothetical bias** systématique : ce que les gens déclarent qu'ils feraient ou paieraient surestime ce qu'ils font réellement. Méta-analyse fondatrice : ratio médian valeur hypothétique / valeur réelle ≈ **1,35**, avec une distribution très asymétrique à droite — donc des dépassements bien plus grands dans une minorité de cas.

Conséquence directe : « seriez-vous intéressé par… » est invalide pour qualifier un répondant. La seule question qui informe est la dernière occurrence réelle, datée.

*Source : Murphy, Allen, Stevens & Weatherhead (2005) ; confirmé et affiné par Penn & Hu (2018). Résultat académique établi.*

## 2. Pourquoi des formulations neutres

Une question qui suggère la réponse socialement correcte déclenche le **social desirability bias** : sur-déclaration des bons comportements, sous-déclaration des mauvais. Contre-mesure standard : demander la fréquence réelle (« à quelle fréquence recyclez-vous ? ») plutôt qu'un jugement (« le recyclage est-il important ? »).

*Source : littérature classique depuis Crowne & Marlowe ; pratique convergente Kantar, Qualtrics.*

## 3. Pourquoi l'entonnoir, et pourquoi des distracteurs crédibles

Si le répondant devine ce que le chercheur cherche, il peut **gamer** le screener pour se qualifier — l'entretien est une gratification. D'où deux exigences :

- **Entonnoir** : des questions les plus larges et les moins révélatrices vers les plus spécifiques.
- **Red herrings réalistes** : les mauvaises options doivent être plausibles. Une option absurde signale la bonne réponse. Les binaires oui/non sont déconseillés pour la même raison — trop faciles à deviner.
- **Une question ouverte** (« décrivez la dernière fois que… ») juge l'expérience réelle sans révéler le sujet. Plus coûteuse à analyser, nettement plus discriminante.

Les répondants professionnels des panels apprennent à passer les screeners : c'est la raison d'être de ces trois techniques.

*Source : NN/g, « Screening Participants for User-Research Studies » et « How to use Screening Questions to Select the Right Participants ».*

## 4. Pourquoi un pilote

Un test sur quelques personnes attrape typos, formulations confuses et erreurs de logique de saut avant que la diffusion ne les rende irréparables. Règle praticienne quasi unanime.

*Source : NN/g, « Recruiting and Screening Candidates for User Research Projects ».*

---

## Chiffres de calibrage

**Vérifiés** — rapport Survicate 2025, 4 332 sondages / 460 entreprises, minimum 30 réponses par sondage :

| Repère | Valeur |
|---|---|
| Taux de complétion médian | **75,2 %** |
| Temps de complétion médian | **42 s** |
| Taux de réponse médian — mobile in-app | 18,69 % |
| Taux de réponse médian — widget web | 7,64 % |
| Taux de réponse médian — Intercom | 5,41 % |
| Effet longueur — 2-3 questions | **15,97 %** (maximum) |
| Effet longueur — 4-6 questions | 9,37 % |
| Effet longueur — 7+ questions | 6,87 % |

Les sondages par lien sont exclus de ce rapport, non mesurables de façon fiable.

**Ordres de grandeur praticiens** — blogs d'éditeurs, forte variance, à citer comme fourchettes et jamais comme normes : sondage en ligne général ~10-30 % ; email ~12-25 % ; SMS 45-60 % ; utilisateurs connectés in-app jusqu'à 60-70 % *(SurveySparrow, Blitzllama, Pointerpro, 2024-2025 — non vérifié académiquement, dépend massivement de la relation à l'audience)*.

**Non vérifiés, à ne pas citer comme faits** : « 17 % de chute au-delà de 12 questions / 5 minutes » (SurveySparrow 2024, méthodologie non publiée) ; « 8-12 questions de screener acceptables pour un entretien de 45-60 min » (CleverX).

## Dimensionner la diffusion

L'*incidence rate* est la part des répondants qui passent les questions de qualification (75 qualifiés sur 100 répondants = 75 %). Il permet de remonter du nombre d'entretiens voulus au nombre de répondants à viser :

> répondants ≈ entretiens ÷ (incidence rate × taux d'acceptation d'entretien)

Exemple de calcul, pas une promesse : 5 entretiens, 20 % de qualification, 30 % d'acceptation → ~85-100 répondants. Les deux taux sont des hypothèses à réviser dès les premiers retours.

*Source : CloudResearch, Pollfish.*

---

## Controverses et limites

1. **Les benchmarks de taux de réponse sont des données d'éditeurs**, pas de la littérature académique : échantillons biaisés (clients de l'outil), définitions hétérogènes (réponse vs complétion). Utiles pour calibrer des attentes, jamais comme critère de succès.
2. **La réduction de l'hypothetical bias est un champ contesté.** Les techniques de mitigation (cheap talk, certainty scales, consequential design) ont une efficacité inégale et parfois nulle selon les méta-analyses. Les scénarios hypothétiques prédisent souvent la *direction* d'un effet, pas sa *magnitude* — raison de plus pour ne pas les utiliser en qualification.
3. **Le seuil « moins de 10 questions » est une heuristique praticienne**, pas un résultat scientifique. La vraie variable est le temps perçu et la pertinence — voir l'effet longueur mesuré ci-dessus.
4. **Un screener ne filtre que du déclaratif.** Même bien conçu, il ne remplace pas la vérification en début d'entretien.

---

## Sources principales

- NN/g, *Screening Participants for User-Research Studies* : https://www.nngroup.com/articles/screening-participants/
- NN/g, *How to use Screening Questions to Select the Right Participants for User Research* : https://www.nngroup.com/articles/screening-questions-select-research-participants/
- NN/g, *Recruiting and Screening Candidates for User Research Projects* : https://www.nngroup.com/articles/recruiting-screening-research-candidates/
- Murphy, Allen, Stevens & Weatherhead (2005), *A Meta-analysis of Hypothetical Bias in Stated Preference Valuation* : https://link.springer.com/article/10.1007/s10640-004-3332-z
- Penn & Hu (2018), *Understanding Hypothetical Bias: An Enhanced Meta-Analysis* : https://onlinelibrary.wiley.com/doi/abs/10.1093/ajae/aay021
- Survicate, *2025 Benchmark Report: What's a Good Survey Response Rate?* : https://survicate.com/reports/survey-response-rate-benchmarks/
- CloudResearch, *Survey Screening Questions: Good & Bad Examples* : https://www.cloudresearch.com/resources/blog/survey-screening-questions/
- Qualtrics, *What is Response Bias and How Can You Avoid It?* : https://www.qualtrics.com/experience-management/research/response-bias/

Autres sources consultées : Catalog of Bias, Holladay et al. 2024, Kantar, User Interviews, Pollfish, SurveySparrow.
