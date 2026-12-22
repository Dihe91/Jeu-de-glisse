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

Ce dépôt contient tout le code et toutes les données JSON, mais pas encore tous les médias. **Le jeu ne se lance pas tant que les fichiers ci-dessous ne sont pas ajoutés**, à leur emplacement exact.

Fichiers de plus de 4 Mo (données 3D du personnage et du décor) :

- `assets/rider_0.png`
- `assets/rider_1.png`
- `assets/rider_2.png`
- `assets/world_1.png`
- `assets/world_2.png`
- `assets-canyon/world_2.png`

Autres médias (textures et sons) :

- `assets/arm_c.jpg`
- `assets/arm_s.jpg`
- `assets/asphalt_01_d.jpg`
- `assets/asphalt_01_n.jpg`
- `assets/board_a.mp3`
- `assets/board_b.mp3`
- `assets/board_d.mp3`
- `assets/brake.mp3`
- `assets/canvas_c.jpg`
- `assets/canvas_s.jpg`
- `assets/car_a.mp3`
- `assets/car_b.mp3`
- `assets/cd_0.jpg`
- `assets/cd_1.jpg`
- `assets/cd_2.jpg`
- `assets/cd_3.jpg`
- `assets/cd_4.jpg`
- `assets/cliff_side_d.jpg`
- `assets/cliff_side_n.jpg`
- `assets/cloth.mp3`
- `assets/cn_0.jpg`
- `assets/cn_1.jpg`
- `assets/cn_4.jpg`
- `assets/cone_a.mp3`
- `assets/cone_b.mp3`
- `assets/denim_c.jpg`
- `assets/denim_s.jpg`
- `assets/dig.mp3`
- `assets/dirt_a.mp3`
- `assets/dirt_b.mp3`
- `assets/dirt_c.mp3`
- `assets/drag_a.mp3`
- `assets/drag_b.mp3`
- `assets/dry_ground_rocks_d.jpg`
- `assets/dry_ground_rocks_n.jpg`
- `assets/fall_a.mp3`
- `assets/fall_b.mp3`
- `assets/gull_a.mp3`
- `assets/gull_b.mp3`
- `assets/helm_a.mp3`
- `assets/helm_b.mp3`
- `assets/horn.mp3`
- `assets/joint_a.mp3`
- `assets/joint_b.mp3`
- `assets/limb_a.mp3`
- `assets/limb_b.mp3`
- `assets/limb_c.mp3`
- `assets/limb_d.mp3`
- `assets/pass_a.mp3`
- `assets/pass_b.mp3`
- `assets/pass_c.mp3`
- `assets/pd_0.jpg`
- `assets/pd_1.jpg`
- `assets/pd_10.jpg`
- `assets/pd_11.jpg`
- `assets/pd_12.jpg`
- `assets/pd_13.jpg`
- `assets/pd_14.jpg`
- `assets/pd_15.jpg`
- `assets/pd_16.jpg`
- `assets/pd_18.jpg`
- `assets/pd_2.jpg`
- `assets/pd_3.jpg`
- `assets/pd_4.jpg`
- `assets/pd_5.jpg`
- `assets/pd_6.jpg`
- `assets/pd_7.jpg`
- `assets/pd_8.jpg`
- `assets/pd_9.jpg`
- `assets/pebble_a.mp3`
- `assets/pebble_b.mp3`
- `assets/pn_0.jpg`
- `assets/pn_1.jpg`
- `assets/pn_10.jpg`
- `assets/pn_11.jpg`
- `assets/pn_12.jpg`
- `assets/pn_13.jpg`
- `assets/pn_14.jpg`
- `assets/pn_15.jpg`
- `assets/pn_16.jpg`
- `assets/pn_17.jpg`
- `assets/pn_18.jpg`
- `assets/pn_2.jpg`
- `assets/pn_3.jpg`
- `assets/pn_4.jpg`
- `assets/pn_5.jpg`
- `assets/pn_6.jpg`
- `assets/pn_7.jpg`
- `assets/pn_8.jpg`
- `assets/pn_9.jpg`
- `assets/post.mp3`
- `assets/print.png`
- `assets/rock.mp3`
- `assets/rock_face_03_d.jpg`
- `assets/rock_face_03_n.jpg`
- `assets/rocks_ground_02_d.jpg`
- `assets/rocks_ground_02_n.jpg`
- `assets/roll_a.mp3`
- `assets/roll_b.mp3`
- `assets/sea.mp3`
- `assets/shore.png`
- `assets/sky.jpg`
- `assets/slide_a.mp3`
- `assets/stone_a.mp3`
- `assets/stone_b.mp3`
- `assets/stone_c.mp3`
- `assets/stone_d.mp3`
- `assets/ta_0.webp`
- `assets/ta_1.webp`
- `assets/ta_2.webp`
- `assets/ta_3.webp`
- `assets/ta_4.webp`
- `assets/ta_5.webp`
- `assets/tn_0.jpg`
- `assets/tn_1.jpg`
- `assets/tn_2.jpg`
- `assets/tn_4.jpg`
- `assets/waves.png`
- `assets/wind_a.mp3`
- `assets/wind_b.mp3`
- `assets/withered_grass_d.jpg`
- `assets/withered_grass_n.jpg`
- `assets/wood.mp3`
- `assets/worn_asphalt_d.jpg`
- `assets-canyon/world_0.png`
