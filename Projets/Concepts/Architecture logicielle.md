---
type: concept
domain: informatique
---
# Architecture logicielle

Organiser un programme en modules, couches ou composants dont les responsabilités sont explicites. Une architecture n'est pas seulement un rangement de fichiers : elle définit les dépendances, les frontières de responsabilité et les endroits où l'état peut être lu ou modifié.

## Exemples dans les projets
- [[La Clé du Village]] : séparation entre monde/carte (`world.lua`) et logique principale (`main.lua`).
- [[Émulateur CHIP-8]] : séparation entre interface de l'état machine (`chip8.h`) et implémentation (`chip8.c`).
- [[Framework PHP]] : configuration des routes, contrôleurs, résolution et rendu.

## Questions utiles
- Où réside l'état ?
- Qui a le droit de le modifier ?
- Quelle partie connaît quelle autre partie ?
- Comment tester chaque responsabilité séparément ?
- Quels invariants doivent rester vrais ?

## Relations conceptuelles
- [[Machines à états]] : l'architecture détermine où les états et transitions sont gérés.
- [[Machines virtuelles et interprétation]] : une machine simulée possède un état interne et une interface d'exécution.
- [[Tests automatisés]] : une bonne séparation facilite l'observation et la vérification des comportements.

## Question ouverte
Une architecture doit-elle refléter la structure du problème, celle de l'équipe, ou les changements probables du programme ? Ces critères peuvent entrer en conflit.
