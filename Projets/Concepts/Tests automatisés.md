---
type: concept
domain: ingénierie logicielle
---
# Tests automatisés

Un test automatisé exécute un programme ou une partie de programme dans des conditions contrôlées afin de vérifier un comportement attendu. Un bon test rend explicite une hypothèse sur le fonctionnement du système.

## Dans les projets
- [[Framework PHP]] : PHPUnit est présent, mais le test observé était encore factice et son namespace ne correspondait pas au mapping Composer.
- [[La Clé du Village]] : les règles de déplacement, de collision et de transition d'état pourraient être isolées pour des tests ciblés.
- [[Émulateur CHIP-8]] : chaque opcode peut être testé en donnant un état initial précis puis en vérifiant l'état obtenu.

## Relations
- [[Architecture logicielle]]
- [[Machines à états]]
- [[Jeu d'instructions et opcodes]]

## Question
Comment tester les invariants d'un système sans se limiter à vérifier des exemples particuliers ?
