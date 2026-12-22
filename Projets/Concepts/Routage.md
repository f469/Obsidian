---
type: concept
domain: développement web
---
# Routage

Le routage associe une requête entrante à une destination logicielle, généralement un contrôleur. Une route peut être définie par un chemin, une méthode HTTP, des paramètres et des contraintes.

## Dans le framework PHP
Le projet [[Framework PHP]] déclare les routes `/hello` et `/form`. Le composant Symfony Routing permet de faire correspondre la requête à une route et de récupérer les paramètres nécessaires.

## Relations
- [[HTTP et cycle requête-réponse]]
- [[Architecture logicielle]]
- [[Autoloading et PSR-4]]

## Question
Comment éviter que les règles de routage, la logique métier et le rendu des réponses deviennent trop étroitement dépendants ?
