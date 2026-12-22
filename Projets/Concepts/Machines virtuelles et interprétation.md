---
type: concept
domain: informatique, architecture des ordinateurs
---
# Machines virtuelles et interprétation

Une machine virtuelle est un modèle d'ordinateur défini par un état interne et un ensemble d'instructions. Un interpréteur lit ces instructions et applique leurs effets à l'état de la machine. L'intérêt est de séparer le programme exécuté de la machine physique qui réalise l'interprétation.

## Exemple : CHIP-8
Dans [[Émulateur CHIP-8]], l'état comprend notamment mémoire, registres, index, compteur ordinal, pile, écran, clavier et timers. Le cycle fetch/decode/execute lit une instruction, l'identifie puis modifie cet état.

## Notions liées
- [[Mémoire et adressage]] — où les instructions et données sont conservées.
- [[Jeu d'instructions et opcodes]] — quelles opérations la machine sait exécuter.
- [[Simulation et discrétisation]] — représentation d'un système par des états calculables.
- [[Architecture logicielle]] — séparation entre état, interface et logique d'exécution.

## Question
Une machine virtuelle est-elle seulement une imitation d'une machine, ou une définition alternative de ce qu'est une machine ?
