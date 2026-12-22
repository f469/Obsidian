---
type: concept
domain: mathématiques appliquées, développement de jeux
project: La Clé du Village
---
# La Clé du Village — mécanique et géométrie

Cette fiche isole les idées géométriques visibles dans le prototype. Elle sert de pont entre le code du jeu et les mathématiques utilisées pour représenter l'espace, calculer des distances et détecter des interactions.

## Concepts présents dans le code
- **Carte en grille** : tuiles carrées de 32 px ; conversion des coordonnées du monde en indices de ligne et colonne.
- **Collision AABB** : test de chevauchement entre rectangles alignés sur les axes.
- **Déplacement par axes séparés** : permet au personnage de glisser le long d'un mur plutôt que de bloquer tout son mouvement.
- **Normalisation des vecteurs** : conserve une vitesse comparable en diagonale et en déplacement cardinal.
- **Distance euclidienne** : mesure la proximité du joueur avec un PNJ ou un slime.
- **Recul et amortissement** : produisent une réponse physique simplifiée après une attaque ou une collision.

## Connexions mathématiques
- [[Géométrie analytique]]
- [[Vecteurs et normes]]
- [[Systèmes de coordonnées]]
- [[Algorithmes de collision]]
- [[Simulation et discrétisation]]

## Liens de projet
- [[La Clé du Village]]
- [[Machines à états]]
- [[Architecture logicielle]]

## Expériences possibles
1. Dessiner deux rectangles et écrire la condition exacte de leur intersection.
2. Comparer un déplacement diagonal normalisé à un déplacement diagonal non normalisé.
3. Calculer la distance entre deux points et comparer le résultat à une interaction fondée sur un rayon.
4. Modifier mentalement la taille des tuiles : quelles parties du code devraient dépendre de cette constante ?

## Question ouverte
À quel moment une géométrie de jeu devient-elle une abstraction mathématique réutilisable dans d'autres simulations ?
