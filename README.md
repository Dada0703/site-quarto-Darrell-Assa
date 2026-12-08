# Site personnel — Darrell Assa

Site personnel bilingue réalisé avec Quarto dans le cadre du cours STT-4230 à l’Université Laval. J’y présente mon parcours en économique, en statistique et en mathématiques, mes intérêts en économétrie appliquée et mes travaux universitaires. J’ai commencé mes études à l’hiver 2023 et je prévois de les terminer en mai 2027.

## Contenu

- `index.qmd` — Présentation en anglais, puis en français.
- `parcours.qmd` — Formation, cours pertinents en économétrie, compétences et expériences.
- `realisations.qmd` — Réalisations, apprentissages, limites et justifications techniques.
- `declaration-ia.qmd` — Déclaration d’usage de l’IA.

## Réalisations

1. **Portfolio individuel STT-4230** — Analyse exploratoire des séismes avec R, comparaison d’une régression linéaire et d’un lissage LOWESS, méthodes S3 et mesure de temps d’exécution.
2. **Projet d’équipe terminé** — Tutoriel interactif sur l’ACP. Ma contribution porte sur l’introduction et les principes de la méthode.
3. **Travaux pratiques IFT-1004** — Liens vers les trois dépôts des travaux de programmation.
4. **Télétravail et satisfaction au travail** — Projet d’équipe en économétrie appliquée (ECN-3160) qui compare des modèles de régression en Python à partir de données d’enquête néerlandaises.

Les traces sources sont précisées dans la page Réalisations.

## Rendu local

Ouvrir `site-personnel.Rproj` dans RStudio, puis exécuter cette commande dans le terminal pour générer l’aperçu local :

```bash
quarto render --output-dir _preview --no-clean
```

Ouvrir `_preview/index.html` dans un navigateur. Le dossier `_preview/` sert à la relecture locale.

## Publication

GitHub Pages est configuré pour publier depuis la branche `main` et le dossier `/docs`.

Après chaque modification, exécuter `quarto render`, puis pousser les sources et le dossier `docs/` sur GitHub.

## Liens de remise

- Site public — https://dada0703.github.io/site-quarto-Darrell-Assa/
- Dépôt source — https://github.com/Dada0703/site-quarto-Darrell-Assa
- Commit à évaluer — À compléter après la dernière mise à jour.
- Réalisation du portfolio — `realisations.qmd`, section « Explorer les séismes avec R ».
- Réalisation du projet — `realisations.qmd`, section « Expliquer l’ACP par un tutoriel interactif ».
- Déclaration IA — `declaration-ia.qmd`.

## Usage de l’IA

Codex a été utilisé pour préparer la structure, la mise en page et certains textes du site, ainsi que pour effectuer des vérifications techniques. Les usages sont détaillés dans la page Déclaration IA.
