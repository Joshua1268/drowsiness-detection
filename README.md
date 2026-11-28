# Drowsiness detection

Détection de somnolence en temps réel avec une webcam. Un CNN classe chaque œil comme ouvert ou fermé ; si les yeux restent fermés sur plusieurs images d'affilée, une alarme sonore se déclenche.

## Fonctionnement

1. dlib détecte le visage, puis un classifieur Haar d'OpenCV localise les yeux.
2. Chaque œil est passé au CNN (deux couches de convolution, entraîné avec Keras).
3. Un score monte à chaque image où les yeux sont fermés et redescend sinon. Au-delà du seuil, l'alarme sonne. Un visage sans aucun œil détecté compte comme yeux fermés, ce qui arrive souvent quand ils le sont vraiment.

Le modèle est entraîné sur `dataset.npz` : 1 452 images d'yeux, moitié ouverts, moitié fermés. Il atteint 94,8 % de précision sur le jeu de validation (20 %).

## Utilisation

```bash
pip install -r requirements.txt
```

- `trainmodel.ipynb` entraîne le modèle et l'enregistre en `.h5`.
- `prediction_cam.ipynb` lance la détection sur la webcam. Le nom du fichier `.h5` à charger se règle dans le notebook.

L'alarme utilise les sons système de macOS (`afplay`).
