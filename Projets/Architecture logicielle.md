---
type: concept
---
# Architecture logicielle

Organiser un programme en modules, couches ou composants dont les responsabilités sont explicites.

## Exemples dans les projets
- [[La Clé du Village]] : séparation entre monde/carte (`world.lua`) et logique principale (`main.lua`).
- [[Émulateur CHIP-8]] : séparation interface de l'état machine (`chip8.h`) et implémentation (`chip8.c`).
- [[Framework PHP]] : configuration des routes, contrôleurs, résolution et rendu.

## Questions utiles
- Où réside l'état ?
- Qui a le droit de le modifier ?
- Quelle partie connaît quelle autre partie ?
- Comment tester chaque responsabilité séparément ?
- Quels invariants doivent rester vrais ?

## Connexions
[[Machines à états]] · [[Programmation modulaire]] · [[Tests automatisés]] · [[Projets et explorations]]
