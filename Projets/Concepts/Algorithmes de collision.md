---
type: concept
domain: mathématiques appliquées, développement de jeux
---
# Algorithmes de collision

Un algorithme de collision détermine si deux objets occupent des régions qui se chevauchent ou entrent en contact. Le choix dépend de la géométrie des objets et de la précision recherchée.

## Exemple : AABB
Dans [[La Clé du Village]], les boîtes englobantes alignées sur les axes permettent de tester rapidement le chevauchement de rectangles. Le test compare les limites gauche, droite, haute et basse des deux rectangles.

## Relations
- [[Systèmes de coordonnées]]
- [[Vecteurs et normes]]
- [[La Clé du Village — mécanique et géométrie]]
- [[Simulation et discrétisation]]

## Question
À partir de quel niveau de complexité les boîtes englobantes deviennent-elles insuffisantes, et quel coût supplémentaire justifie une géométrie plus précise ?
