# Prédiction des AVC

Projet de **Sylvain Kamanda** pour concevoir et évaluer un modèle statistique sur les accidents vasculaires cérébraux (AVC), avec Python.

## Premier objectif

Construire un prototype reproductible qui classe des profils selon leur association avec un antécédent d’AVC. Le jeu de données utilisé pour cette étape indique si un AVC a déjà eu lieu. Il ne contient pas de suivi réel permettant d’estimer un risque futur à cinq ans.

## Outils

- **pandas** pour charger et explorer les données.
- **scikit-learn** pour prétraiter les données, entraîner le modèle et mesurer ses performances.

## Plan de travail

1. **Explorer les données avec pandas.** Charger le CSV brut, vérifier les valeurs manquantes par colonne, distinguer les statuts tabagiques `Unknown` et afficher la répartition des antécédents d’AVC. Examiner ensuite les associations avec l’âge, l’hypertension, la glycémie, l’IMC et le tabagisme.
2. **Préparer les données.** Séparer les jeux d’entraînement et de test en conservant la proportion de cas d’AVC. Ajuster l’imputation et l’encodage uniquement sur les données d’entraînement.
3. **Entraîner un premier modèle avec scikit-learn.** Construire une régression logistique de référence, puis envisager une comparaison avec une forêt aléatoire.
4. **Évaluer le modèle.** Sur le jeu de test réservé, compter les cas repérés, les cas manqués et les fausses alertes. Rapporter le rappel, la précision et la courbe précision-rappel.
5. **Documenter le prototype.** Publier le code, les graphiques et les résultats sur GitHub pour permettre aux volontaires de reproduire l’analyse et de contribuer.

### Avancement

Le premier notebook a été créé et exécuté localement. Il confirme que 201 valeurs d’IMC sont manquantes et que 1 544 statuts tabagiques sont déclarés `Unknown`. Il présente aussi la répartition de la variable cible dans un tableau et un graphique.

### Suite envisagée

Pour estimer le risque d’un premier AVC à cinq ans, il faudra des caractéristiques mesurées avant l’événement, un suivi réel et une cohorte indépendante pour évaluer le modèle.

## Données pour le prototype

Le [CSV brut](data/healthcare-dataset-stroke-data.csv) est disponible dans le dossier `data/`. Il contient 5 110 observations et 12 colonnes, dont la variable cible `stroke`. Au total, 249 personnes (4,87 %) ont un antécédent d’AVC.

## Sources

- [Stroke Prediction Dataset sur Kaggle](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset)
- [Projet de référence de George Melrose](https://github.com/georgemelrose/Patient-Level-Stroke-Prediction-Models)

Le projet est en phase de conception.
