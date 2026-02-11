# Segmentation d'Image par Fuzzy C-Means (FCM)

Ce dépôt contient une implémentation complète de l'algorithme de clustering **Fuzzy C-Means (FCM)** en Python, appliquée à la segmentation d'images. Le projet explore la transition entre la segmentation en niveaux de gris et la segmentation couleur (RVB).

##  Présentation du Projet

L'objectif de ce travail est de segmenter une image en regroupant ses pixels par similarité de couleur ou d'intensité à l'aide de la logique floue. Contrairement au K-Means, le FCM permet à un pixel d'appartenir à plusieurs clusters avec des degrés d'appartenance différents, ce qui offre une meilleure gestion des zones de transition.

### Fonctionnalités incluses :
* **Implémentation de l'algorithme FCM** : Calcul itératif des centres de clusters et mise à jour de la matrice d'appartenance $U$.
* **Segmentation Niveaux de Gris** : Application sur une image 1D avec $K=2$ clusters.
* **Segmentation Couleur (RVB)** : Extension de l'algorithme aux données tridimensionnelles (Rouge, Vert, Bleu).
* **Visualisation** : Génération de heatmaps pour représenter l'appartenance aux clusters et affichage du résultat final segmenté.

##  Prérequis

Pour exécuter ce notebook, vous aurez besoin des bibliothèques suivantes :

```bash
pip install numpy matplotlib opencv-python
