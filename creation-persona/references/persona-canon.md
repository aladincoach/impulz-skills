# Canon du persona — typologie, seuils de données, critique académique

**Condition d'usage** — à lire quand le type de persona est contesté ou incertain, quand l'utilisateur demande combien d'entretiens sont nécessaires, ou quand la méthode elle-même est mise en cause. La production d'un persona ordinaire n'exige pas ce fichier.

Recherche documentaire du 2026-07-04. Titres de sources en langue originale.

---

## 1. Les trois types, et leurs seuils

Un persona vaut ce que valent ses données. Le type doit être **déclaré**, jamais implicite.

| Type | Données requises | Coût | Valeur |
|---|---|---|---|
| **Proto-persona** | Aucune recherche nouvelle — atelier d'équipe de **2-4 h** formalisant les hypothèses | Très faible | Aligner l'équipe. Insuffisant pour décider |
| **Persona qualitatif** | **5-30 utilisateurs** interviewés, par vagues de ~5 jusqu'à épuisement des insights nouveaux | Moyen | « La meilleure approche pour la plupart des équipes » |
| **Persona statistique** | Qualitatif **+ ≥ 100 répondants**, idéalement 500+, analyse statistique | Élevé | Souvent proche du qualitatif pour un coût très supérieur — « casser une noix avec une presse hydraulique » |

Le seuil de 5-30 est cohérent avec la saturation qualitative établie (9-17 entretiens pour des populations homogènes, Hennink & Kaiser 2022).

*Source : NN/g, « 3 Persona Types: Lightweight, Qualitative, and Statistical ».*

## 2. Pourquoi un proto-persona n'est pas une connaissance

Les proto-personas sont « souvent une représentation inexacte des utilisateurs » et portent un **effet chambre d'écho** : ils renforcent les fausses croyances de l'équipe s'ils ne sont pas suivis de recherche. Légitimes comme point de départ à valider, jamais comme base de décision.

*Source : NN/g, même article.*

## 3. Pourquoi le comportement plutôt que la démographie

Les personas bien exécutés reposent sur des caractéristiques **comportementales et attitudinales** riches et sur le « pourquoi » des comportements — que seule la recherche qualitative avec de vrais utilisateurs révèle. La démographie n'entre que si elle change une décision.

Corollaire empirique important : **chaque attribut ajouté agit comme un filtre d'intersection**. Plus une description cumule d'attributs précis, plus la proportion de population réellement décrite chute. La sur-spécification détruit la représentativité qu'elle semble renforcer.

*Source : NN/g (Laubheimer), « Personas vs. Jobs-to-Be-Done » ; travaux empiriques de Chapman et al. postérieurs à 2006.*

## 4. Pourquoi le Job-to-be-Done est la colonne vertébrale

Personas et JTBD sont **compatibles** : un bon persona contient déjà les objectifs et résultats attendus que formalise le JTBD — le « job » pour lequel on « embauche » le produit (Christensen), les *outcomes* recherchés (Ulwick). Le faux duel « persona ou JTBD » masque le vrai clivage : **donnée contre fiction**.

*Source : NN/g, « Personas vs. Jobs-to-Be-Done » ; en regard, UXmatters (2019) qui recommande de remplacer les personas par les JTBD.*

## 5. Pourquoi peu de personas, différenciés par le comportement

Consensus praticien (Cooper, NN/g) : un petit ensemble différencié par besoins et comportements, pas par la démographie. La recherche sur les personas data-driven traite explicitement la réduction d'un grand nombre de segments à un ensemble gérable.

**Aucun nombre magique n'est sourcé** : « 3 à 5 personas » est du lore praticien, non vérifié comme optimum.

*Source : Jansen, Jung & Salminen (2019), « Creating manageable persona sets from large user populations ».*

---

## La critique académique, et comment y répondre

**Chapman & Milham (2006), *The Personas' New Clothes*** — la référence citée contre la méthode. Quatre arguments :

1. Les bénéfices revendiqués ne sont soutenus que par des anecdotes, souvent émanant de parties intéressées (consultants).
2. On ne peut pas savoir combien d'utilisateurs réels un persona représente.
3. Un persona n'est ni vérifiable ni falsifiable : il n'a donc **aucune validité démontrable**.
4. Risque de conflits d'équipe tranchés par la fiction plutôt que par les données.

**La réponse opérationnelle** est celle qu'impose le protocole : tracer chaque attribut observé / supposé, et définir ce qui invaliderait le persona. C'est ce qui le rend falsifiable — donc utilisable.

**Les défenses documentées.** Pruitt & Grudin (2003) défendent les personas comme outil d'engagement et de communication d'équipe, pas comme instrument de mesure. Le courant *data-driven personas* (Jansen, Salminen, Jung) ancre les personas dans des données comportementales à grande échelle. Position d'équilibre NN/g : les personas fonctionnent quand ils sont fondés sur de la recherche et utilisés pour décider — pas affichés en poster.

**Aucun benchmark fiable n'existe sur l'impact mesuré des personas sur le succès produit.** La littérature note précisément l'absence de preuve quantitative robuste. Tout chiffre de ROI de personas circulant en ligne est **non vérifié**.

## Limites propres aux personas générés

Littérature émergente : les modèles produisent des personas plausibles avec des risques documentés de **stéréotypie** et de **fausse cohérence**. Aucune preuve à ce jour qu'un persona entièrement généré vaille un persona issu d'entretiens. À traiter comme générateur d'hypothèses, pas de connaissances.

**Risque de contamination du corpus** : des verbatims inventés à la première personne sont indiscernables de vraies données d'entretien. D'où le marquage `(fictif)` obligatoire — la règle miroir de « guillemets = mot à mot » côté synthèse d'entretien. Une citation fabriquée qui entre dans le corpus ne peut plus en sortir.

*Source : arXiv (2025), « Using AI for User Representation: An Analysis of 83 Persona Prompts ».*

---

## Sources principales

- Chapman & Milham (2006), *The Personas' New Clothes* (HFES) : https://journals.sagepub.com/doi/10.1177/154193120605000503 — PDF auteur : https://cnchapman.wordpress.com/wp-content/uploads/2007/03/chapman-milham-personas-hfes2006-0139-0330.pdf
- NN/g, *3 Persona Types: Lightweight, Qualitative, and Statistical* : https://www.nngroup.com/articles/persona-types/
- NN/g, *Personas vs. Jobs-to-Be-Done* : https://www.nngroup.com/articles/personas-jobs-be-done/
- Salminen et al. (2021), *A Survey of 15 Years of Data-Driven Persona Development* : https://www.tandfonline.com/doi/full/10.1080/10447318.2021.1908670
- Jansen, Salminen, Jung, Guan (2021), *Data-Driven Personas* : https://books.google.com/books/about/Data_Driven_Personas.html?id=CDMcEAAAQBAJ
- arXiv (2025), *Using AI for User Representation: An Analysis of 83 Persona Prompts* : https://arxiv.org/pdf/2508.13047
- UXmatters (2019), *The Pitfalls of Personas and Advantages of Jobs to Be Done* : https://www.uxmatters.com/mt/archives/2019/02/the-pitfalls-of-personas-and-advantages-of-jobs-to-be-done.php
- Hennink & Kaiser (2022), *Sample sizes for saturation in qualitative research* : https://www.sciencedirect.com/science/article/pii/S0277953621008558

Autres sources consultées : Pruitt & Grudin, Salminen « Are Data-Driven Personas Considered Harmful? », NN/g vidéo JTBD, Chapman billet de synthèse, Frontend.com.
