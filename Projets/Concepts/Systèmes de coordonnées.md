---
type: concept
domain: mathématiques, développement de jeux
---
# Systèmes de coordonnées

Un système de coordonnées permet de repérer des positions par rapport à une origine et à des axes. Il faut distinguer les coordonnées du monde, celles d'une grille et celles de l'écran lorsque ces espaces ne coïncident pas.

## Exemple : jeu top-down
Dans [[La Clé du Village]], les positions en pixels peuvent être converties en indices de tuiles. Pour une tuile de taille T, la colonne et la ligne s'obtiennent en divisant les coordonnées par T puis en prenant la partie entière.

## Relations
- [[Vecteurs et normes]]
- [[Géométrie analytique]]
- [[La Clé du Village — mécanique et géométrie]]
- [[Simulation et discrétisation]]

## Question
Quelles erreurs apparaissent lorsqu'on mélange coordonnées locales, coordonnées du monde et coordonnées de l'écran ?
