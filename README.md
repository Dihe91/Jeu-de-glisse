# Jeu de glisse (Low Sun)

Descente en longboard sur une route côtière au soleil couchant, puis dans un canyon. Le jeu tourne dans le navigateur avec WebGPU, sans aucune bibliothèque.

## Lancer le jeu

1. Il faut un navigateur compatible WebGPU (Chrome ou Edge récent, Safari récent).
2. Servir le dossier avec un petit serveur local, par exemple :
   ```
   python3 -m http.server 8000
   ```
3. Ouvrir http://localhost:8000

Commandes : ← → pour diriger, ↑ pour se replier, espace pour glisser, R pour recommencer, C pour filmer une vidéo, H pour masquer l'interface.

## Fichier manquant

Tout est là pour la route côtière : elle est jouable. Il manque seulement `assets-canyon/world_2.png`, les données 3D du décor du canyon. Sans lui, la route du canyon ne se charge pas.
