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

## Fichiers manquants

Ce dépôt contient tout le code, toutes les données JSON, toutes les textures et tous les sons. **Il manque 6 fichiers de plus de 4 Mo (données 3D du personnage et du décor), sans lesquels le jeu ne se lance pas.** Ils doivent être ajoutés à leur emplacement exact :

- `assets/rider_0.png`
- `assets/rider_1.png`
- `assets/rider_2.png`
- `assets/world_1.png`
- `assets/world_2.png`
- `assets-canyon/world_2.png`
