# Jeu de dames

Jeu de dames (règles classiques 8x8) en Python, avec interface graphique développée en Tkinter.

## Fonctionnalités

- Mode **1 contre 1** (local, à deux joueurs sur le même écran)
- Mode **1 contre IA** (l'IA capture en priorité, sinon joue le premier coup possible)
- Promotion automatique en dame en atteignant la dernière ligne
- Système d'**indices** limité (3 par joueur) pour visualiser les coups possibles
- Musique de fond et effets sonores (déplacement, capture) via Pygame
- Mode plein écran (touche `F11`, `Échap` pour quitter)

## Technologies

- Python
- Tkinter (interface graphique)
- Pygame (audio)

## Lancer le jeu

```bash
pip install pygame
python Projet_dames_V2.py
```

## Fichiers

- `Projet_dames_V2.py` — logique du jeu et interface
- `musique.wav`, `clic.wav`, `capture.wav` — sons du jeu
