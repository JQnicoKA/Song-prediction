# Prédiction de réécoute de chansons

Projet simple de machine learning : prédire si un utilisateur réécoutera une chanson dans le mois qui suit sa première écoute, à l'aide d'une forêt aléatoire (*Random Forest*).

Les données proviennent de la compétition Kaggle [WSDM - KKBox's Music Recommendation Challenge](https://www.kaggle.com/c/kkbox-music-recommendation-challenge/overview) et comptent environ 7,4 millions d'écoutes.

## Contenu

Le notebook [`song_prediction.ipynb`](song_prediction.ipynb) présente les étapes suivantes :

1. Présentation et chargement des données
2. Exploration et préparation (valeurs manquantes, dates, encodage)
3. Entraînement d'une forêt aléatoire avec scikit-learn
4. Évaluation et interprétation du modèle

## Résultats

| Modèle | Accuracy (test) |
|---|---|
| Référence (classe majoritaire) | 0,504 |
| Forêt aléatoire (100 arbres, profondeur 5) | **0,625** |

Le contexte de l'écoute (onglet, écran et point d'entrée dans l'application) est de loin l'information la plus utile au modèle. Les limites et pistes d'amélioration sont détaillées à la fin du notebook.

## Lancer le projet

```bash
git clone https://github.com/JQnicoKA/Song-prediction.git
cd Song-prediction
pip install -r requirements.txt
jupyter notebook song_prediction.ipynb
```

Les données (environ 1,2 Go) sont téléchargées automatiquement par le notebook. Prévoir environ 16 Go de RAM et plusieurs minutes d'exécution.
