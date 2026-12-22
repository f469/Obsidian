---
type: concept
domain: développement web, PHP
---
# Autoloading et PSR-4

L'autoloading charge automatiquement les fichiers qui définissent les classes utilisées par un programme. PSR-4 décrit une convention reliant les préfixes de namespace à des chemins de répertoires.

## Dans le framework PHP
Le projet [[Framework PHP]] utilise Composer et un mapping PSR-4. Le namespace d'une classe doit correspondre au préfixe et au chemin configurés ; un décalage entre namespace déclaré et configuration peut empêcher le chargement ou les tests.

## Relations
- [[Architecture logicielle]]
- [[Routage]]
- [[Tests automatisés]]

## Question
Comment une convention de nommage devient-elle une règle d'organisation du code et une dépendance de l'outillage ?
