# Segmentation de profils météorologiques avec K-Means

## Présentation du projet

Ce travail pratique utilise l'algorithme non supervisé **K-Means** pour regrouper des observations météorologiques qui se ressemblent. Le but est de décrire les profils obtenus à partir des mesures, sans classes prédéfinies.

L'analyse complète, les graphiques et le code se trouvent dans le [notebook `advanced_classification_TP.ipynb`](./advanced_classification_TP.ipynb).

## Données utilisées

Le projet utilise le fichier `weatherAUS.csv` du jeu de données [Weather Dataset - Rattle Package sur Kaggle](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package). Le fichier initial contient **145 460 observations et 23 variables**, recueillies dans différentes stations australiennes.

Six variables météorologiques numériques sont utilisées pour le clustering :

| Variable | Description | Unité |
|---|---|---|
| `MinTemp` | Température minimale | °C |
| `MaxTemp` | Température maximale | °C |
| `Rainfall` | Précipitations | mm |
| `Humidity3pm` | Humidité relative à 15 h | % |
| `WindGustSpeed` | Vitesse maximale des rafales | km/h |
| `Pressure3pm` | Pression atmosphérique à 15 h | hPa |

## Méthode

1. **Préparation :** aucun doublon exact n'a été relevé. Après le retrait des lignes où l'une des six variables est manquante, il reste **120 813 observations**.
2. **Valeurs extrêmes :** une règle IQR est appliquée successivement à chaque variable. Le jeu final comprend **93 802 observations**.
3. **Standardisation :** `StandardScaler` centre et réduit les six variables afin qu'elles soient comparables dans le calcul des distances de K-Means.
4. **Expériences :** quatre modèles sont comparés pour $K=2, 3, 4$ et $5$. Pour chacun, le notebook affiche les effectifs, les centroïdes dans les unités d'origine et une projection 2D par ACP.
5. **Choix de $K$ :** la méthode du coude et le coefficient de silhouette sont calculés pour $K=2$ à $10$. La silhouette est évaluée sur un échantillon reproductible de 10 000 observations au maximum.
6. **Interprétation :** le modèle final ajoute une étiquette de cluster à chaque observation, puis compare les moyennes des six variables et les effectifs de chaque groupe.

## Résultats principaux

Le meilleur score de silhouette est obtenu pour **$K=3$** : **0,2748**, contre 0,2537 pour $K=2$. L'inertie passe de 406 176,3 pour $K=2$ à 335 033,7 pour $K=3$, puis diminue progressivement quand davantage de clusters sont ajoutés. Le choix de trois groupes est donc un compromis appuyé par le maximum de silhouette et la lecture de la courbe du coude.

Les moyennes du modèle final donnent les profils suivants :

| Cluster | Effectif | Profil moyen |
|---|---:|---|
| 0 | 43 387 (46,3 %) | Journées chaudes et sèches : température minimale 16,67 °C, maximale 29,68 °C, humidité 40,28 %, précipitations 0,02 mm, rafales 42,38 km/h et pression 1011,70 hPa. |
| 1 | 42 800 (45,6 %) | Journées plus fraîches et sèches : température minimale 7,60 °C, maximale 19,46 °C, humidité 51,23 %, précipitations 0,04 mm, rafales 33,43 km/h et pression 1020,06 hPa. |
| 2 | 7 615 (8,1 %) | Journées plus humides et plus pluvieuses parmi les observations conservées : température minimale 11,99 °C, maximale 19,99 °C, humidité 62,59 %, précipitations 0,92 mm, rafales 40,19 km/h et pression 1016,12 hPa. |

Le score de silhouette indique que la séparation reste **modérée** : les profils se chevauchent et ne forment pas trois groupes parfaitement distincts. Les numéros des clusters sont attribués par l'algorithme ; ils n'ont pas de signification intrinsèque.

## Limite importante : le filtre IQR sur la pluie

La distribution des précipitations est très asymétrique. Après retrait des valeurs manquantes, le premier quartile de `Rainfall` vaut 0 mm et le troisième 0,6 mm. La borne supérieure IQR est donc de **1,5 mm** ; le filtre retire **24 296 observations pluvieuses** au-delà de cette limite.

Ces fortes précipitations peuvent correspondre à de vrais événements météorologiques, et non à des erreurs de mesure. Le cluster 2 décrit donc les journées humides et pluvieuses **dans les données conservées**, mais pas les épisodes de fortes pluies. Cette limite doit être prise en compte si l'objectif de l'étude est précisément d'identifier les événements extrêmes.

## Visualisations

Le notebook contient les statistiques descriptives, les histogrammes, une matrice de corrélation, des nuages de points, les visualisations des quatre expériences et les graphiques du coude et de la silhouette. La projection finale est également proposée en 3D avec Plotly : les six variables sont réduites à trois axes d'ACP, qui représentent ensemble **77,8 % de la variance**. Cette projection sert à visualiser les clusters ; le modèle K-Means est, lui, entraîné sur les six variables standardisées.

## Exécuter le notebook

### Dans Google Colab

1. Ouvrir le notebook dans Colab.
2. Si le jeu de données n'est pas déjà disponible, importer le fichier `kaggle.json` lorsque le notebook le demande.
3. Exécuter toutes les cellules dans l'ordre.

### En local

Installer les dépendances principales :

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn plotly kaggle
```

Le notebook cherche d'abord un CSV dans `weather_data/`. Si le fichier n'y est pas, il utilise le client Kaggle pour télécharger le jeu de données. Il faut alors configurer ses identifiants Kaggle localement ou placer `weatherAUS.csv` dans `weather_data/`.

**Ne jamais ajouter `kaggle.json` ou un jeton d'API au dépôt Git.** Dans VS Code, l'affichage interactif Plotly peut nécessiter l'extension de rendu Jupyter appropriée ; le notebook contient aussi des graphiques Matplotlib.
