# Criminalité organisée et facteurs socio-économiques (2017–2023)

Projet universitaire collectif · Licence MIASHS · Avril 2026

## Objectif

Étudier les associations entre l'indice de criminalité organisée et les indicateurs socio-économiques de différents pays, à partir de données de 2017 et 2023.

## Méthodologie

- Collecte et harmonisation des indicateurs : PIB, chômage, IDH et urbanisation.
- Nettoyage et fusion des données par code ISO avec Excel et Python (pandas).
- Conception du modèle relationnel, intégration et interrogation de la base avec SQL et phpMyAdmin.
- Analyse descriptive, graphiques et cartographie mondiale sous R.
- Corrélations de Pearson, ANOVA et régressions linéaires simples et multiples.

## Résultats

| Analyse | Résultat |
|---|---|
| Comparaison 2017 / 2023 (ANOVA) | p = 0,144 : différence moyenne non significative |
| Régression simple sur l'IDH | Association négative ; R² ≈ 0,110 |
| Régression multiple | R² ≈ 0,163 ; p-value globale ≈ 7,27 × 10⁻¹¹ |

Le modèle multiple est statistiquement significatif, mais n'explique qu'environ 16 % de la variabilité de l'indice. L'IDH présente une association négative avec la criminalité organisée ; le chômage ne montre pas de relation linéaire significative dans les analyses bivariées. Ces résultats ne permettent pas d'établir de causalité.

## Ma contribution

Collecte, nettoyage et intégration SQL des indicateurs de 2017, et participation aux analyses statistiques et corrélations sous R, au sein d'une équipe de quatre étudiants.

## Compétences mobilisées

**R · Python · SQL · Excel · phpMyAdmin** — préparation de données, modélisation relationnelle, visualisation, statistiques inférentielles et interprétation scientifique.

Le rapport universitaire abrégé pourra être ajouté à ce dépôt ultérieurement.
