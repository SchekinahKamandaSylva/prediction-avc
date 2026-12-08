# Prédiction des AVC

Projet de **Sylvain Kamanda** pour concevoir et évaluer un modèle statistique sur les accidents vasculaires cérébraux (AVC), avec Python.

## Premier objectif

Construire un prototype reproductible qui classe des profils selon leur association avec un antécédent d’AVC. Le jeu de données envisagé pour cette étape indique si un AVC a déjà eu lieu. Il ne contient pas de suivi réel permettant d’estimer un risque futur à cinq ans.

## Outils

- **pandas** pour charger et explorer les données.
- **scikit-learn** pour prétraiter les données, entraîner le modèle et mesurer ses performances.

## Plan de travail

1. Examiner les données et documenter les valeurs manquantes.
2. Entraîner une régression logistique de référence et l’évaluer sur un jeu de test réservé.
3. Rapporter le rappel, la précision et la courbe précision-rappel.
4. Étudier la faisabilité d’un modèle de premier AVC à cinq ans à partir d’une cohorte longitudinale, puis l’évaluer sur une cohorte indépendante.

## Données pour le prototype

Télécharge le [Stroke Prediction Dataset sur Kaggle](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset), puis place `healthcare-dataset-stroke-data.csv` dans le dossier local `data/`. Les conditions de redistribution du fichier ne sont pas établies.

## Sources

- [Stroke Prediction Dataset sur Kaggle](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset)
- [Projet de référence de George Melrose](https://github.com/georgemelrose/Patient-Level-Stroke-Prediction-Models)

Le projet est en phase de conception.
