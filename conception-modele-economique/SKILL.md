---
name: conception-modele-economique
description: À utiliser pour choisir un modèle de revenus et une logique de prix — conversation sur la disposition à payer avant la grille tarifaire, unité de valeur facturée explicite, garde-fous anti-copie et anti-sous-tarification, freemium conditionné à une checklist, validation hiérarchisée par force de preuve.
license: CC-BY-4.0
metadata:
  id: "playbook.designing-business-model"
  axis: "playbook"
  status: "draft"
  version: "0.3.0"
  owner: "coaching"
---

# Concevoir un modèle économique

Fait choisir une logique de monétisation adossée à la valeur perçue, et sort avec les hypothèses critiques et le test associé. Un modèle économique est un jeu d'hypothèses, pas un formulaire à remplir.

## Quand l'utiliser

- Il faut choisir ou revoir un modèle de revenus.
- Il faut fixer une première logique de prix et savoir comment la tester.
- Le fondateur hésite entre abonnement, usage, commission, freemium.

## Quand ne pas l'utiliser

- La question porte sur la taille du marché ou le choix du segment.
- Le problème lui-même n'est pas encore établi : la conversation prix sert alors de test de désirabilité, pas d'optimisation de grille — dis-le et reste à ce niveau.

## Contexte à lire d'abord

Lis le brief projet : offre, segments, stade, contraintes de coûts, tarifs concurrents connus, fiches d'entretien. Ne demande que ce qui manque réellement, une question à la fois.

## Protocole

**1. Benchmarker les tarifs concurrents — comme un intrant.** Relève les modèles et niveaux de prix pratiqués, avec leur périmètre. **Ce benchmark est un intrant, jamais une conclusion.** « Le concurrent est à 29 €, on met 25 € » n'est pas une logique de prix.

**2. Explorer les modèles de revenus possibles.** Trois à cinq options : abonnement, usage, commission, licence, service, mixte. Pour chacune : ce qu'elle suppose sur le client, ses conditions de viabilité, ses risques.

**3. Avoir la conversation sur la disposition à payer — maintenant, pas à la fin.** Il n'est jamais trop tôt. Pour chaque segment prioritaire, fais poser les trois questions dans cet ordre :

> quel prix te paraîtrait **acceptable** ? · à partir de quel prix trouves-tu ça **cher** ? · à partir de quel prix est-ce **prohibitif** — au point d'en rire ?

Prépare aussi un questionnaire à quatre questions prêt à l'emploi pour ses futurs entretiens clients : trop cher / cher mais envisageable / bonne affaire / trop bon marché pour être crédible.

> **Avertissement obligatoire à afficher** : ce sont des méthodes **déclaratives**. Elles surestiment la disposition à payer réelle — c'est l'un des résultats les plus solides de l'économie expérimentale. Signal directionnel uniquement : jamais une prévision de volume ni de chiffre d'affaires.

**4. Choisir l'unité de valeur facturée — avant tout niveau de prix.** Par utilisateur, par usage, par résultat, par volume traité ? **Vérifie qu'elle croît avec la valeur reçue par le client.** C'est le levier le mieux documenté, et il compte davantage que le niveau de prix lui-même. Aucune fourchette tarifaire ne se propose avant que cette unité soit posée.

**5. Recommander un modèle et une logique de prix.** Deux garde-fous obligatoires :

- **Anti-copie** — la recommandation doit expliciter la chaîne *valeur différentielle → prix*. « Cohérent avec le marché » n'est pas une justification.
- **Anti-sous-tarification** — si le prix recommandé est sous la médiane du benchmark, **exige une justification écrite** : stratégie de pénétration assumée, coût de service très faible, effet de réseau recherché. Un bon produit sous-tarifé est un mode d'échec documenté, et la sous-tarification est bien plus fréquente que l'inverse.

**6. Freemium — seulement si les trois conditions sont réunies.**

- coût marginal de service quasi nul ;
- boucle de croissance organique identifiée (viralité, effet de réseau) ;
- frontière gratuit / payant nette, avec un saut de valeur évident.

Si une condition manque, propose un essai gratuit limité ou un pilote payant. Repères praticiens datés : conversion freemium vers payant de l'ordre de **2 à 5 %**, contre **15 à 20 %** pour un essai gratuit limité. Un freemium sans moteur de croissance est une base de coûts sans revenus.

**7. Hiérarchiser la validation par force de preuve.** Classe les actions proposées sur l'échelle :

> sondage < entretiens structurés sur le prix < test A/B de page tarifaire < **précommande ou pilote payant**

**Inclus au moins une action comportementale.** Chacune avec sa métrique et son **seuil de succès pré-engagé**.

**8. Sortir avec les hypothèses critiques.** Pour le modèle recommandé : les deux ou trois hypothèses dont la fausseté le ferait s'effondrer, et le test associé à chacune. Ajoute une cadence de revue du prix — au moins annuelle, trimestrielle en croissance.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

L'avertissement sur les méthodes déclaratives reste à côté des curseurs : un revenu recalculé n'est pas une prévision.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : comparaison des modèles de revenus, curseurs de prix, de volume et de coût de service avec revenu recalculé, repère de la médiane du benchmark ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Une valeur changée par le lecteur s'affiche comme « scénario du lecteur », à côté de la valeur d'origine, avec un bouton pour la rétablir. Le bouton de copie donne les valeurs d'origine, puis le scénario s'il existe.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; exécute son script (avec Node ou un navigateur) dans l'état d'origine et pour chaque scénario ou réglage proposé, et compare chaque nombre affiché à la version Markdown ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.

## Rubrique de sortie — auto-vérification avant de rendre

- [ ] Le format rendu est celui du tableau « Format de restitution » ; le contenu est complet dans ce format.
- [ ] Le benchmark concurrent est étiqueté comme intrant.
- [ ] La conversation sur la disposition à payer précède toute grille tarifaire.
- [ ] L'avertissement sur le caractère déclaratif et surestimant est affiché.
- [ ] L'unité de valeur facturée est explicite et croît avec la valeur reçue.
- [ ] La recommandation explicite la chaîne valeur différentielle → prix.
- [ ] Tout prix sous la médiane du benchmark porte sa justification écrite.
- [ ] Le freemium, s'il est proposé, satisfait les trois conditions.
- [ ] Les actions de validation sont classées par force de preuve.
- [ ] Au moins une action est comportementale, avec seuil pré-engagé.
- [ ] Les hypothèses critiques du modèle sont listées avec leur test.
- [ ] Une cadence de revue du prix est proposée.

## Anti-patterns

| Anti-pattern | Détection | Contre-mesure |
|---|---|---|
| **Sous-tarification systématique** | Prix choisi « pour ne pas effrayer », sous la médiane sans justification | Entretiens sur le prix, unité de valeur explicite, positionnement assumé. La sous-tarification est nettement plus fréquente que la surtarification |
| **Prix copié du concurrent** | « Ils sont à 29 €, on met 25 € » | Le benchmark est un intrant ; exiger la logique de valeur |
| **Freemium par défaut** | Freemium proposé sans moteur de croissance ni analyse du coût de service | Les trois conditions, sinon essai limité ou pilote payant |
| **Produit surchargé et cher** | Beaucoup de fonctionnalités, prix élevé, valeur diffuse | Segmenter par disposition à payer **avant** le packaging ; classer les fonctionnalités en moteurs, remplissages et repoussoirs |
| **Bon produit sous-valorisé** | La valeur est réelle, le prix ne la capte pas | Repartir de la valeur différentielle mesurable |
| **Prix figé** | Aucune revue depuis le lancement | Cadence de revue, avec test à chaque itération |
| **Réponse de sondage prise pour un achat** | « 70 % des sondés paieraient 20 € » traité comme une prévision | Rappeler le biais hypothétique ; convertir en test comportemental avant tout engagement |
| **Monétisation optimisée avant la désirabilité** | Travail fin de packaging sur un problème non validé | Au stade idée, la conversation prix est un test de désirabilité : quelqu'un accepte-t-il d'en parler sérieusement ? |

## Discipline de preuve

**Fait** = tarif public relevé, prix effectivement payé, engagement signé. **Hypothèse** = disposition à payer déclarée, projection de conversion — le statut par défaut de tout chiffre de ce protocole. **À valider** = ce qui ferait s'effondrer le modèle. La disposition à payer déclarée dépasse largement la réelle ; l'ampleur du biais varie fortement selon le bien et la méthode, donc **n'applique aucun facteur correctif mécanique** — préfère la validation comportementale. Les chiffres de cabinets de conseil en tarification convergent avec la recherche sur le fond (le prix est négligé et sous-optimisé) mais proviennent d'enquêtes déclaratives ou de données propriétaires non auditées, publiées par des acteurs qui vendent ce conseil. Termine par les hypothèses les plus risquées et le test le moins cher pour chacune.

## Calibrage par stade

- **Idée** — la conversation prix teste la désirabilité, pas la grille. Un seul chiffre directionnel par segment suffit ; l'optimisation serait du gaspillage.
- **MVP** — l'unité de valeur facturée devient la décision centrale, car elle structure le produit autant que le revenu. Première validation comportementale : précommande ou pilote payant.
- **Traction** — packaging, paliers et cadence de revue trimestrielle deviennent pertinents ; les tests A/B de page tarifaire deviennent exploitables.

Méthodes de disposition à payer et leurs limites, unité de valeur, repères freemium, biais hypothétique et sources : `references/pricing-canon.md`.
