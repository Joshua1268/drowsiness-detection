# Drowsiness Detection

Système de détection de somnolence basé sur un réseau de neurones convolutif (CNN) et la détection de points du visage (dlib). Une alerte sonore est déclenchée lorsqu'une somnolence prolongée est détectée.

## Contenu

- `trainmodel.ipynb` : entraînement du modèle CNN
- `prediction_cam.ipynb` : inférence en temps réel via webcam
- `cnn_model.h5`, `my_model.h5` : poids des modèles entraînés
- `shape_predictor_68_face_landmarks.dat` : prédicteur dlib des 68 points du visage
- `alert.mp3` : son d'alerte
- `dataset.npz` : jeu de données prétraité

## Prérequis

- Python 3.x
- OpenCV, dlib, TensorFlow/Keras, NumPy

## Installation

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Utilisation

Lancer `prediction_cam.ipynb` pour la détection en temps réel, ou `trainmodel.ipynb` pour ré-entraîner le modèle.

## Auteur

**Josué Kouassi**
*ML Engineer & AI Engineer*

Email : josue.kouassi.ds@gmail.com
