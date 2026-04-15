# 🌍 Analyse climatique en Tunisie (1975–2025)

Ce projet analyse l'évolution des températures en Tunisie (1975–2025) et leur relation avec la concentration atmosphérique de CO2.

## 📌 Description

L'étude combine des données climatiques et des données de CO2 pour identifier des tendances de réchauffement, mesurer des corrélations statistiques, et produire des visualisations interprétables.

## 🎯 Objectifs

- Étudier l'évolution des températures en Tunisie sur 50 ans.
- Identifier les tendances climatiques majeures (annuelles, saisonnières, décennales).
- Analyser la relation entre température moyenne et CO2.

## ⚙️ Méthodologie

- Intégration et préparation des données (ERA5 / NOAA).
- Nettoyage et transformation des séries temporelles.
- Analyse descriptive (moyennes, extrêmes, anomalies).
- Analyse de corrélation et régression linéaire.
- Visualisation des tendances climatiques.

## 📊 Résultats

- Augmentation des températures sur la période étudiée.
- Corrélation positive entre température moyenne et CO2.
- Visualisations montrant une tendance de réchauffement progressive.

## 🛠️ Outils

- **R** (analyse et modélisation)
- **tidyverse / ggplot2** (manipulation et visualisation)
- **ncdf4** (lecture des données NetCDF ERA5)

## 📁 Structure du projet

```text
projet R/
├── data/
│   └── raw/              # Données brutes ERA5 / NOAA
├── notebooks/            # Notebooks et analyses exploratoires
├── reports/              # Rapports générés (HTML/PDF/TEX)
└── README.md
```

## 📂 Données

- **ERA5** : données de température (réanalyse climatique)
- **NOAA (Mauna Loa)** : séries de concentration de CO2

## 📈 Visualisations

### Évolution des températures
![Température](results/evolution_temperature.png)

### Corrélation CO2
![CO2](results/correlation_co2.png)

> Remarque : si les images ne sont pas encore exportées, ajoute-les dans `results/`.

## ▶️ Exécution

Le rapport principal est disponible dans `notebooks` (source) et `reports` (sorties).  
Pour regénérer les résultats, exécuter le script/notebook d'analyse R puis exporter le rapport.

## 👩‍💻 Auteur

**Farah Jallouz**
