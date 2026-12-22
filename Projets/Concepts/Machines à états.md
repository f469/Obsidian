---
type: concept
domain: informatique, modélisation
---
# Machines à états

Une machine à états décrit un système par un ensemble d'états et des transitions déclenchées par des événements ou conditions. Elle aide à rendre explicites les situations possibles d'un système, ainsi que les changements autorisés entre elles.

## Exemple concret
Dans [[La Clé du Village]], la variable `state` prend les valeurs `title`, `play`, `dead` ou `win`. Les entrées clavier et les conditions de jeu déclenchent les transitions.

## Comparaisons
- [[Émulateur CHIP-8]] : le cycle fetch/decode/execute transforme l'état de la machine virtuelle.
- [[Framework PHP]] : une requête traverse des étapes de traitement ; ce n'est pas nécessairement une machine à états formelle, mais le parcours peut être modélisé.
- [[Architecture logicielle]] : l'emplacement de la logique de transition dépend de la séparation des responsabilités.

## À distinguer
Une machine à états n'explique pas à elle seule pourquoi un événement survient, ni toutes les interactions continues d'un système. Elle formalise surtout les états pertinents et les transitions retenues par le modèle.

## Questions
- Quels états sont réellement distincts ?
- Quelles transitions sont impossibles ou interdites ?
- Les transitions dépendent-elles d'événements, de conditions, ou des deux ?
- Quelles informations le modèle omet-il ?

## Passerelles
- [[Simulation et discrétisation]]
- [[Architecture logicielle]]
- [[Cartographie/Questions ouvertes]] — règles, contraintes et possibilités d'action.
