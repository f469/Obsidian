---
type: project
domain: game development
status: prototype in progress
source: https://github.com/f469/la-cle-du-village
---
# La Clé du Village

Petit jeu d'aventure top-down développé en **Lua** avec **LÖVE 11.5**. Les commentaires et le README sont en anglais ; les textes du jeu restent en français. Le dépôt ne contient pas d'assets externes : graphismes et sons sont produits par le code.

## Architecture
- [[Lua]] et [[LÖVE]] : environnement d'exécution.
- `main.lua` : boucle de jeu, états, joueur, PNJ, ennemis, dialogues, interface et sons.
- `world.lua` : carte en grille, tuiles, collisions et rendu du décor.
- `conf.lua` : configuration de la fenêtre (800 × 600).

## Systèmes déjà présents
- Machine à états : titre, jeu, défaite, victoire.
- Carte tile-based, collisions rectangulaires et déplacement par axes.
- Joueur avec points de vie, invulnérabilité temporaire, recul et attaque.
- Slimes avec errance puis poursuite du joueur.
- PNJ, dialogues, clé, porte verrouillée, coffre et trésor.
- Sons synthétisés en code.

## Pistes consignées dans le README
Deuxième carte/donjon et transitions, inventaire et objets, sprites dessinés en images, boss final.

## Connexions
- [[Programmation de jeux vidéo]].
- [[Architecture logicielle]].
- [[Machines à états]].
- [[Cartes en tuiles et systèmes de coordonnées]].
- [[La Clé du Village — mécanique et géométrie]].
- [[Projets et explorations]].
