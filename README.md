# Courbes de croissance
Analyse de courbes de croissance bactérienne

## Objectif
Analyser la croissance de bactéries à partir de mesures de densité optique. 

## Données
DO600, mesure horaire pendant 12 h. 

## Auteur
rabea allal

## Licence
MIT

## Méthode
Le taux de croissance est calculé sur la phase exponentielle. Le taux de croissance spécifique (μ) est calculé par la formule :

μ = (ln(DO600₂) - ln(DO600₁)) / (t₂ - t₁).

La phase exponentielle est identifiée par la partie linéaire de la courbe ln(DO600) en fonction du temps.
