# Devoir 2 : Validation Croisée KNN sur CIFAR-10

Ce projet implémente un classifieur K-Plus Proches Voisins (KNN) avec une validation croisée à 5 plis sur le jeu de données CIFAR-10.

## Objectif
Reproduire la courbe de précision en fonction de la valeur de *k* pour évaluer la performance du modèle.

## Fonctionnalités
- Chargement et prétraitement des données CIFAR-10.
- Sous-échantillonnage pour optimiser le temps de calcul.
- Validation croisée (5-fold) pour différentes valeurs de *k*.
- Visualisation des résultats (moyenne des précisions et écart-type).

## Prérequis
Le code est écrit en Python (Jupyter Notebook). Les bibliothèques suivantes sont nécessaires :
- `numpy`
- `matplotlib`
- `scikit-learn`

## Utilisation
1. Assurez-vous d'avoir le dossier de données `cifar-10-batches-py` dans le répertoire courant.
2. Ouvrez le notebook `Assignment_2.ipynb`.
3. Exécutez toutes les cellules pour lancer l'entraînement et afficher le graphique.

## Fichiers
- `Assignment_2.ipynb` : Le notebook contenant le code et les explications.
- `Assignment 2.pdf` : L'énoncé du devoir.
- `knn_cross_validation_plot.png` : Image générée de la courbe de validation croisée.
