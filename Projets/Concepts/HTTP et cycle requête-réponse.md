---
type: concept
domain: développement web
---
# HTTP et cycle requête-réponse

HTTP organise l'échange entre un client et un serveur. Une requête contient notamment une méthode, une cible et des en-têtes ; le serveur produit une réponse avec un statut, des en-têtes et éventuellement un corps.

## Dans le framework PHP
Le projet [[Framework PHP]] s'appuie sur Symfony HttpFoundation pour représenter la requête et la réponse, puis sur Routing et HttpKernel pour organiser le traitement.

## Relations
- [[Routage]]
- [[Architecture logicielle]]
- [[Tests automatisés]]

## Question
À quel moment une requête cesse-t-elle d'être une simple donnée d'entrée et devient-elle le fil directeur de l'exécution du programme ?
