---
type: concept
---
# La Clé du Village — mécanique et géométrie

## Concepts présents dans le code
- Carte en grille de tuiles carrées de 32 px.
- Coordonnées de monde converties en indices de ligne et colonne par division entière.
- Collision AABB (boîtes alignées sur les axes) par test de chevauchement rectangulaire.
- Déplacement par axes séparés pour permettre le glissement le long des murs.
- Normalisation des vecteurs pour conserver une vitesse constante en diagonale.
- Distances euclidiennes pour le rayon d'interaction avec le PNJ et la détection des slimes.
- Recul et amortissement pour produire une réponse physique simple.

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
