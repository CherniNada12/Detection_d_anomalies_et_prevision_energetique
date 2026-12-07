# Détection d'anomalies et prévision énergétique à partir de séries temporelles

**ENET'Com · Data Science, Séries temporelles & Analyse prédictive**

Développement d'une approche de Data Science appliquée à l'analyse de données énergétiques horaires, dans le but de prévoir la consommation électrique et de détecter les comportements atypiques.

## Présentation du projet

Ce projet porte sur l'analyse et la modélisation de séries temporelles énergétiques. Il vise à exploiter les données historiques de consommation électrique pour identifier les tendances, comprendre les variations temporelles, construire des modèles prédictifs et détecter les consommations inhabituelles.

L'approche adoptée couvre plusieurs étapes d'un processus de Data Science, depuis l'exploration et la préparation des données jusqu'à l'évaluation des modèles et la visualisation des résultats.

## Objectifs et fonctionnalités

- Explorer et analyser les données de consommation énergétique afin d'identifier les tendances et les variations saisonnières.
- Préparer les séries temporelles et étudier leur stationnarité.
- Développer et comparer plusieurs modèles de prévision : **SARIMA, Prophet et LSTM**.
- Exploiter les résidus et **Isolation Forest** pour détecter les anomalies de consommation.
- Évaluer les performances des modèles à l'aide de métriques adaptées : **MAE, RMSE et MAPE**.
- Visualiser les prévisions, les consommations réelles et les anomalies détectées.

## Méthodologie

1. **Exploration des données (EDA)** : analyse statistique, visualisation des tendances et identification des variations saisonnières.
2. **Prétraitement** : nettoyage, préparation et structuration des données temporelles.
3. **Analyse des séries temporelles** : étude de la stationnarité et analyse des composantes temporelles.
4. **Modélisation prédictive** : entraînement et comparaison des modèles SARIMA, Prophet et LSTM.
5. **Détection d'anomalies** : analyse des résidus et application d'Isolation Forest pour identifier les comportements atypiques.
6. **Évaluation et visualisation** : comparaison des prévisions aux valeurs réelles et analyse des anomalies détectées.

## Technologies utilisées

| Domaine | Technologies |
|---|---|
| Langage | Python |
| Manipulation des données | Pandas, NumPy |
| Machine Learning | Scikit-learn, Isolation Forest |
| Séries temporelles | Statsmodels, SARIMA, Prophet |
| Deep Learning | TensorFlow, Keras, LSTM |
| Visualisation | Matplotlib |

## Évaluation des modèles

Les modèles de prévision sont évalués à l'aide de plusieurs indicateurs :

- **MAE (Mean Absolute Error)** : mesure l'erreur absolue moyenne.
- **RMSE (Root Mean Squared Error)** : pénalise davantage les erreurs importantes.
- **MAPE (Mean Absolute Percentage Error)** : mesure l'erreur moyenne en pourcentage, lorsque son calcul est pertinent pour les valeurs étudiées.

## Structure du dépôt

```text
Detection_d_anomalies_et_prevision_energetique/
│
├── Prévision de la consommation énergétique et détection d’anomalies sur des séries temporelles.ipynb
└── README.md
```

## Exécution du projet

Le projet a été développé dans un environnement **Google Colab**.

Pour consulter et exécuter le notebook :

1. Accéder au [dépôt GitHub](https://github.com/CherniNada12/Detection_d_anomalies_et_prevision_energetique).
2. Ouvrir le fichier `.ipynb`.
3. Cliquer sur **Open in Colab** si l'option est disponible, ou télécharger le notebook et l'importer dans [Google Colab](https://colab.research.google.com/).
4. Exécuter les cellules dans l'ordre.

## Environnement de développement

- Google Colab
- Python
- Git & GitHub

## Auteur

**Nada Cherni**  
Ingénieure en Ingénierie des Données et des Systèmes Décisionnels — ENET'Com

- GitHub : [CherniNada12](https://github.com/CherniNada12)
- LinkedIn : [Nada Cherni](https://linkedin.com/in/cherni-nada-281820213/)
