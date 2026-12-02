# impulz-skills

Plugin de skills open source pour entrepreneur·es, par Impulz, le coach IA de l'entrepreneuriat.

21 skills, de l'idée au pitch. Ils guident l'étude de marché, la recherche utilisateur, le modèle économique, le choix d'un MVP et la préparation d'un pitch. Chaque skill distingue les faits sourcés des hypothèses, et dit ce qui reste à valider sur le terrain.

Les skills suivent le format ouvert [Agent Skills](https://agentskills.io) (un dossier par skill, avec un fichier `SKILL.md`). Ils fonctionnent avec tout agent qui lit ce format : Claude Code, Codex, Cursor, GitHub Copilot, OpenCode et d'autres. Ils sont rédigés en français.

## Installer

**Claude Code**, comme plugin :

```text
/plugin marketplace add aladincoach/impulz-skills
/plugin install impulz-skills@impulz-skills
```

Les skills s'appellent alors par leur nom, par exemple `/impulz-skills:segmentation-marche`.

**Autres agents**, avec l'outil en ligne de commande [skills](https://github.com/vercel-labs/skills), qui installe les skills dans le dossier de chaque agent :

```bash
npx skills add aladincoach/impulz-skills              # choisir les agents et les skills
npx skills add aladincoach/impulz-skills --list       # voir les skills disponibles
npx skills add aladincoach/impulz-skills --skill options-mvp
```

Avec GitHub CLI : `gh skill install aladincoach/impulz-skills`.

**À la main** : copiez les dossiers de skills voulus dans le dossier de skills de votre agent (voir sa documentation).

Une fois installés, décrivez simplement votre besoin (« aide-moi à segmenter mon marché ») : l'agent choisit le skill adapté.

## Les skills

| Étape | Skill | À quoi il sert |
| --- | --- | --- |
| Cadrer | `cadrage-profil-entrepreneur` | Première conversation avec le fondateur : moyens disponibles, perte acceptable, forces et contraintes |
| Imaginer | `ideation-entrepreneuriat` | Imaginer et comparer des concepts de produits, de services ou d'activités |
| Comprendre le marché | `tendances-marche` | Scan de marché : sources datées, tendances, signaux faibles |
| | `taille-marche` | TAM, SAM et SOM en bottom-up, avec scénarios |
| | `segmentation-marche` | Identifier et prioriser les segments de lancement |
| | `analyse-concurrence` | Alternatives (statu quo compris), grille pondérée, positionnement |
| | `cartographie-parties-prenantes` | Qui décide, paie, utilise, prescrit ou bloque un achat |
| Comprendre le client | `creation-persona` | Persona de travail, attributs observés ou supposés |
| | `parcours-client` | Parcours actuel d'un persona, frictions et opportunités |
| | `sondage-qualification` | Sondage court pour recruter les bons interlocuteurs |
| | `trame-entretien-decouverte` | Préparer une trame d'entretien et ses relances |
| | `simulation-entretien-decouverte` | S'entraîner à l'entretien face à un persona simulé, avec un coach |
| | `synthese-entretien-utilisateur` | Fiche traçable d'un entretien, verbatims à l'appui |
| Construire l'offre | `conception-modele-economique` | Modèle de revenus et logique de prix |
| | `options-mvp` | Hypothèse la plus risquée et façon la moins coûteuse de la tester |
| | `simulation-test-landing-page` | Visite simulée d'une landing page et diagnostic UX |
| Convaincre | `accroche-pitch` | Plusieurs accroches d'ouverture de pitch |
| | `amelioration-elevator-pitch` | Rendre un pitch court clair et factuel |
| | `test-pitch` | Éprouver un pitch face à des personas exigeants |
| | `revue-pitchdeck` | Audit slide par slide et réécriture d'un deck |
| | `evaluation-deck-ba` | Filtre et notation d'un deck façon comité de business angels |

## Format des résultats

Par défaut, un skill livre une page interactive : publiée en privé si votre agent sait publier des pages (artefact de Claude par exemple), sinon écrite dans un fichier HTML local. Demandez « en markdown » ou ajoutez `--format md` pour un résultat en texte. Les documents que vous fournissez sont lus par le modèle de votre agent, avec votre compte : n'y mettez que ce que vous êtes autorisé à partager.

**Confidentialité** : le plugin ne collecte ni ne transmet aucune donnée. Voir la [politique de confidentialité (Privacy)](PRIVACY.md).

Ces skills aident à réfléchir ; ils ne remplacent ni un avis juridique, ni un avis financier, ni la validation auprès de vrais clients.

## Licence et citation

Ce plugin est publié sous licence [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Vous pouvez l'utiliser, le modifier et le redistribuer, y compris dans un cadre commercial, à condition de citer la source et d'indiquer vos modifications.

Mention à reprendre :

> D'après **impulz-skills** (Impulz) — https://github.com/aladincoach/impulz-skills — licence CC BY 4.0

Les travaux cités dans les fichiers `references/` restent la propriété de leurs auteurs.
