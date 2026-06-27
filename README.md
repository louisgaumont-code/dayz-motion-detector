# DayZ Motion Detector

Détecte les mouvements à l'écran pendant une partie de DayZ et émet une alerte sonore.

## Fonctionnement

Le script capture en continu la zone d'écran définie, compare chaque image avec la précédente, et encadre en vert toute zone où un mouvement est détecté. Un bip sonore est émis à chaque détection.

## Prérequis

```
pip install opencv-python numpy pyautogui
```

> `winsound` est inclus dans Python sur Windows, aucune installation nécessaire.

## Configuration

Modifiez les constantes en haut du fichier `dayz_motion_detector.py` :

| Paramètre      | Description                                              | Défaut          |
|----------------|----------------------------------------------------------|-----------------|
| `SCREEN_REGION`| Zone de l'écran à analyser `(x, y, largeur, hauteur)`   | `(0,0,1920,1080)` |
| `THRESHOLD`    | Sensibilité (plus bas = plus sensible)                   | `25`            |
| `MIN_AREA`     | Surface minimale d'un mouvement détecté (px²)            | `500`           |
| `ALERT_SOUND`  | Activer/désactiver le bip sonore                         | `True`          |

## Utilisation

```
python dayz_motion_detector.py
```

Appuyez sur **Q** ou **Échap** pour quitter.
