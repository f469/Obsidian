---
type: concept
domain: informatique
---
# Jeu d'instructions et opcodes

Un jeu d'instructions définit les opérations qu'une machine peut effectuer. Un opcode est la partie d'une instruction qui identifie l'opération à exécuter ; les autres bits peuvent encoder des registres, des adresses ou des constantes.

## Exemple : CHIP-8
L'instruction `ANNN` charge la valeur `NNN` dans le registre d'index `I`. L'émulateur doit extraire les champs binaires de l'instruction, reconnaître son motif et appliquer l'effet attendu.

## Relations
- [[Machines virtuelles et interprétation]]
- [[Mémoire et adressage]]
- [[Architecture des ordinateurs]]

## Question
Comment concevoir un langage d'instructions suffisamment expressif pour un usage donné tout en gardant son interprétation simple ?
