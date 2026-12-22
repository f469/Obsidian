---
type: concept
domain: informatique
---
# Mémoire et adressage

La mémoire est un espace de stockage organisé en unités adressables. Une adresse ne désigne pas le contenu lui-même : elle indique où le programme peut lire ou écrire une donnée.

## Exemple : CHIP-8
L'émulateur [[Émulateur CHIP-8]] représente 4096 octets de mémoire. Les programmes sont chargés à partir de l'adresse conventionnelle `0x200`. Le registre d'index `I` et le compteur ordinal `pc` jouent des rôles distincts : l'un sert notamment à pointer des données, l'autre à suivre l'exécution.

## Relations
- [[Machines virtuelles et interprétation]]
- [[Jeu d'instructions et opcodes]]
- [[Architecture des ordinateurs]]

## Question
Comment une représentation abstraite de la mémoire rend-elle possible l'exécution d'un programme, et quelles erreurs apparaissent lorsque les adresses et les limites sont mal gérées ?
