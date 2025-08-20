# 🐕 WoofOrNot-ML-Model

![alt text](doc/img-readme.png)

## Description
WoofOrNot-ML-Model est un projet de classification d’images dont l’objectif est de distinguer les photos de chiens réels de celles générées par intelligence artificielle, grâce à des techniques de transfert learning et des réseaux de neurones convolutionnels.

## Dataset
Le jeu de données provient de Kaggle (*ai-generated-dogs-jpg-vs-real-dogs-jpg*).<br>

![alt text](doc/dataset.png)<br>

[ai-generated-dogs-jpg-vs-real-dogs-jpg](https://www.kaggle.com/datasets/albertobircoci/ai-generated-dogs-jpg-vs-real-dogs-jpg)

## Installation
1. Cloner le dépôt.
2. Créer et activer un environnement virtuel (optionnel).
3. Installer les dépendances :
   ```bash
   pip install -r requirements.txt
   ```
   Les principales bibliothèques requises sont TensorFlow, Keras, KaggleHub, NumPy, Pandas, Pillow, Matplotlib et Scikit-Learn.

## Structure du projet
```
WoofOrNot-ML-Model/
├── dataset/        # Images d'entraînement, validation et test (+ CSV d'annotations)
├── doc/            # Documentation (ex. architecture ResNet50)
├── test_images/    # Images de démonstration pour l’inférence
├── training.ipynb  # Notebook principal de préparation des données et d’entraînement
└── requirements.txt
```

## Entraînement & Modèles
Le notebook `training.ipynb` détaille :
- la préparation et l’exploration des données,
- l’entraînement de six architectures : deux CNN personnalisés (**CNN_LOW**, **CNN_HIGH**), ainsi que les variantes **Feature Extraction (FE)** et **Fine-Tuning (FT)** de **ResNet50V2** et **MobileNetV2**.

### Résultats
Un comparatif des performances montre notamment que le modèle **MobileNetV2** fine-tuné atteint **99,25 % de précision** sur le jeu de test, constituant le meilleur compromis précision/temps d’entraînement.

![alt text](doc/training-results.png)

## Utilisation
1. Ouvrir `training.ipynb`.
2. Suivre les cellules pour :
   - télécharger/organiser le dataset,
   - entraîner ou charger un modèle,
   - exécuter des prédictions sur vos propres images ou celles de `test_images/`.

## Contribution
@CedGav19<br>
@AlexandreGRZ