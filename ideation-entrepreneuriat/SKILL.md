---
name: ideation-entrepreneuriat
description: À utiliser pour imaginer de nouveaux concepts de produits, de services ou d'activités à partir d'un problème client, d'un segment et des atouts du fondateur. Explore des inspirations, combine des mécanismes de solution et sélectionne des concepts à explorer sur le terrain.
license: CC-BY-4.0
metadata:
  id: "playbook.generating-business-ideas"
  axis: "playbook"
  status: "draft"
  version: "0.2.0"
  owner: "coaching"
---

# Imaginer de nouveaux concepts entrepreneuriaux

Élargis les options avant de les comparer. Le résultat est une sélection de concepts distincts, chacun relié à un problème et à une première façon de l'explorer sur le terrain.

## Contexte à lire d'abord

Reprends le brief, les échanges et les documents fournis. Cadre le **segment et sa situation**, le **problème et ses conséquences**, les **atouts mobilisables** et les **contraintes** de temps, de budget ou de géographie qui comptent. Distingue les faits des hypothèses. Pose une question à la fois sur les seuls éléments qui changeraient l'exploration. Pour un atelier complet, présente le cadrage et fais-le valider s'il ne l'a pas déjà été. Si l'utilisateur demande des idées immédiatement et que le brief suffit, avance en indiquant brièvement tes hypothèses.

Si la décision porte déjà sur la manière de tester une hypothèse précise, oriente vers `options-mvp`. Si le besoin porte surtout sur la dynamique d'un marché, oriente vers `tendances-marche`.

## Protocole

1. **Chercher 5 à 8 inspirations utiles.** Explore des secteurs adjacents ou éloignés, des marchés internationaux pertinents et des façons différentes de délivrer ou financer un service. Pour chaque cas documenté, indique le mécanisme observé, son origine, un lien vérifiable et ce qui pourrait être transposé. Si la recherche est indisponible ou incomplète, continue avec des analogies explicitement hypothétiques et indique les exemples qui restent à vérifier.
2. **Ouvrir 15 à 20 pistes dans un atelier complet.** Lis `references/ideation-methods.md` et applique plusieurs méthodes qui produisent des mécanismes différents. Pour chaque piste, donne le besoin traité, le principe de solution et la méthode utilisée. Examine aussi des services humains, des changements de processus ou de modèle économique. Tu peux suspendre certaines contraintes pendant cette phase et les réintroduire à la sélection. Pour une demande rapide, réduis le nombre de pistes et conserve des approches réellement distinctes.
3. **Combiner les pistes en 5 à 8 concepts hybrides.** Croise une piste avec une inspiration, un autre mode de distribution, un modèle économique ou un atout distinctif. Pour chaque concept, indique les éléments combinés, le client, le problème, le fonctionnement et le bénéfice nouveau créé par la combinaison.
4. **Comparer les concepts.** Utilise les six chapeaux décrits dans la référence pour examiner les faits, la réaction possible du client, les risques, les bénéfices et les améliorations. Compare la désirabilité, la différenciation face aux alternatives, les atouts du fondateur, la faisabilité et le potentiel économique. Utilise `faible`, `moyen`, `fort` ou `inconnu`, avec une justification courte et les hypothèses décisives.
5. **Proposer trois concepts distincts.** Sélectionne le plus accessible, le plus prometteur et le plus audacieux. Pour chacun, donne la proposition de valeur en une phrase, le fonctionnement, l'alternative actuelle, l'atout mobilisable, la principale inconnue et une expérience peu coûteuse avec le signal observable recherché. Présente chaque concept comme une hypothèse à explorer.
6. **Itérer avec le fondateur.** Demande quelle piste il veut approfondir ou recombiner. Pour une piste retenue, propose de vérifier d'abord le problème et les alternatives auprès du segment si les preuves de terrain manquent.

En format rapide, condense la recherche, la génération et le remix. Présente directement le nombre de concepts demandé en gardant, pour chacun, son mécanisme distinctif, son lien avec les atouts du fondateur et un premier test.

## Format de restitution

Choisis le format avant de rédiger. Prends la première ligne du tableau qui s'applique :

| Signal | Format |
| --- | --- |
| `--format artefact`, ou l'utilisateur demande un artefact ou une page | **Artefact interactif** |
| `--format md`, ou l'utilisateur demande du Markdown ou un résultat pour un agent | **Markdown** |
| Ce skill est appelé par un autre skill ou tu es un sous-agent | **Markdown** |
| Aucun de ces signaux : le lecteur est un humain | **Artefact interactif** |

Les questions de cadrage et l'itération restent dans le chat.

**Artefact interactif.** Une page HTML autonome (CSS et JavaScript dans la page, aucune ressource externe, lisible sur téléphone, en clair et en sombre), publiée en accès privé avec l'outil de publication de pages de ton environnement s'il en a un (par exemple l'outil `Artifact` de Claude). Tout texte venu de l'utilisateur ou de ses documents s'insère dans la page comme du texte (échappé, `textContent`), jamais comme HTML ni comme script. Sans cet outil, écris un fichier `.html` local et donne son chemin. Rédige d'abord la version Markdown complète : elle applique toutes les règles de ce skill, et la page en reprend le contenu. La page contient, dans cet ordre :

1. la conclusion ou la décision à prendre ;
2. tout le contenu demandé par ce skill, avec les sources, les marques de preuve (`[Hypothèse]`, « à valider »…) et les avertissements visibles sans clic ;
3. l'interaction utile ici : filtre par méthode et par critère, comparaison de concepts côte à côte, sélection d'un favori qui prépare un texte à coller dans le chat ;
4. un bouton « Copier en Markdown », qui copie la version Markdown complète.

Avant de livrer, contrôle la page : chaque section de la version Markdown y figure ; aucun texte affiché ne vaut `NaN`, `undefined`, `null` ou vide. Corrige avant de publier, et dis dans le chat ce que tu n'as pas pu contrôler.

Dans le chat : le lien, la conclusion en trois phrases au plus, et les questions qui attendent une réponse.

**Markdown.** Le même contenu complet, dans la réponse, en Markdown simple : titres, listes, tableaux. Ni HTML, ni artefact. La réponse commence par le titre du livrable et finit avec lui.
