# Projet mi-session - Forage de données (marketing)

## Problématique
Analyser le comportement d'achat et de fidélité de clients à partir de données marketing (achats précédents, revenus, retours, abonnement Amazon Prime) afin d'identifier les facteurs associés à la fidélité client.

## Données
`Projet-Mi-session-DataSet.xlsx` : jeu de données marketing contenant des variables telles que la valeur d'achat, l'achat précédent, le revenu, le nombre de retours, l'abonnement Amazon Prime et la fidélité du client.

## Méthode
- Importation et exploration des données (structure, types de variables)
- Analyse descriptive et visualisations (nuages de points, diagrammes en barres) avec `Rcmdr`, `DataExplorer` et `ggplot2`
- Étude des relations entre variables explicatives (achats, revenu, retours) et la fidélité client
- Tests d'association (tableaux de contingence) entre variables catégorielles

## Résultats
Voir le rapport PDF inclus (`Rapport final.pdf`) pour le détail des résultats et conclusions. L'énoncé du travail est disponible dans `Projet mi-session A2024.pdf`.

## Reproduire
```bash
Ouvrir le fichier "foraga_mi_session.Rmd" dans RStudio et faire Knit (nécessite les packages Rcmdr, DataExplorer, ggplot2, readr).
```
