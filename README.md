# Détection de tumeurs cérébrales sur IRM, focus post-traitement

Projet de la matière « Analyse et restitution », BUT Science des données, sujet 1.

> Ce projet est une **aide à la décision**. Il ne s'agit en aucun cas d'un outil de diagnostic médical.

## Problématique

Dans quelle mesure des post-traitements simples améliorent-ils la segmentation automatique des tumeurs cérébrales sur IRM, sans faire perdre les petites tumeurs réelles ?

Les modèles de segmentation produisent des masques imparfaits (taches parasites, trous, contours irréguliers). Nous entraînons deux modèles, puis nous mesurons par une étude d'ablation l'effet de chaque opération de post-traitement, afin de recommander un pipeline adapté à chaque modèle.

## Niveau choisi

**Niveau standard**, c'est-à-dire deux modèles de segmentation (YOLO-seg et U-Net), au moins six opérations de post-traitement et une étude d'ablation séparée pour chaque modèle.

## Répartition des rôles

| Membre | Rôle principal | Tâches |
|---|---|---|
| Assia Aouimeur | Modèles et post-traitement | Import et exploration des données, entraînement du U-Net, module de post-traitement, étude d'ablation, présentation |
| Jana Laouchir | Données et évaluation | Découpage par patient, normalisation, conversion des masques au format YOLO, calcul des métriques, tableau de référence |

Les deux membres participent à l'entraînement de YOLO, à l'interprétation, au rapport et à la présentation, et doivent savoir expliquer tout le projet.

## Données

Jeu de données **Brain MRI Segmentation (LGG)**, disponible sur Kaggle (mateuszbuda/lgg-mri-segmentation). Il contient 110 patients atteints de gliomes de bas grade, soit 3 929 coupes IRM de 256 × 256 pixels avec leur masque tracé par un expert.

Les images médicales **ne sont pas stockées sur GitHub**. Pour reproduire le projet, il faut télécharger le jeu de données depuis Kaggle, le placer au format zip dans un dossier Google Drive, puis lancer les notebooks dans Google Colab.

Règles respectées
- découpage **par patient** (70 % entraînement, 15 % validation, 15 % test), avec une graine aléatoire fixée (42) et une vérification automatique qu'aucun patient n'est dans deux groupes ;
- normalisation des intensités **par patient** (z-score) ;
- coupes sans tumeur conservées pour mesurer les fausses alertes.

## Organisation du code

Les notebooks sont dans le dossier `notebooks/` et se lancent dans cet ordre.

| Ordre | Notebook | Rôle | GPU |
|---|---|---|---|
| 1 | `01_exploration.ipynb` | Exploration des données (nombre de coupes, présence et taille des tumeurs) | Non |
| 2 | `02_preparation.ipynb` | Découpage par patient, normalisation, conversion des masques au format YOLO | Non |
| 3 | `03_yolo.ipynb` | Entraînement de YOLO11n-seg et prédiction des masques bruts | Oui |
| 4 | `06_unet.ipynb` | Entraînement du U-Net (resnet34) et prédiction des masques bruts | Oui |
| 5 | `04_metriques.ipynb` | Métriques sur les masques bruts (Dice, IoU, HD95, sensibilité) et tableau de référence | Non |
| 6 | `05_postprocess.ipynb` | Sept opérations de post-traitement, tests sur masques synthétiques, ablation sur la validation | Non |

Bibliothèques principales utilisées : ultralytics, segmentation-models-pytorch, PyTorch, OpenCV, NumPy, pandas, SciPy, Matplotlib.

## Premiers résultats (masques bruts, test)

| Modèle | Dice | IoU | HD95 (px) | Sensibilité | Sensibilité petites tumeurs | Fausses alertes |
|---|---|---|---|---|---|---|
| YOLO11n-seg | 0,81 | 0,731 | 8,99 | 94,0 % | 83,1 % | 0,7 % |
| U-Net resnet34 | 0,83 | 0,751 | 8,39 | 96,8 % | 89,8 % | 1,0 % |

Sur la validation, le post-traitement n'a presque aucun effet sur YOLO, dont les masques sont déjà lisses. Pour le U-Net, il réduit les fausses alertes, et l'ouverture morphologique offre le meilleur compromis car elle ne fait perdre aucune petite tumeur.

## Prochaines étapes

- Intervalles de confiance par bootstrap et tests statistiques
- Réglage des paramètres des opérations sur la validation et étude de l'ordre des combinaisons
- Courbe taille / sensibilité et galerie des échecs
- Fichier de configuration YAML pour enchaîner les opérations
- Démonstration Streamlit ou Gradio
