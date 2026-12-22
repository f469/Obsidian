---
type: project
domain: systems programming
status: early implementation
source: https://github.com/f469/emul17012024
---
# Émulateur CHIP-8

Émulateur pédagogique de **CHIP-8** en C. Le dépôt présente les structures essentielles d'une machine virtuelle : mémoire, registres, compteur ordinal, pile, écran, clavier et timers.

## Architecture matérielle simulée
- Mémoire de 4096 octets ; programme chargé à partir de `0x200`.
- 16 registres généraux de 8 bits (`V0` à `VF`), avec `VF` utilisé comme indicateur de retenue.
- Registre d'index `I`, compteur ordinal `pc`, pile de 16 entrées et pointeur `sp`.
- Écran monochrome de 64 × 32 pixels.
- Clavier hexadécimal à 16 touches.
- Timers de délai et de son.
- Police intégrée de 16 glyphes.

## État du code observé
`initialize()` initialise certains registres et charge la police, mais les remises à zéro de l'écran, de la pile, des registres, de la mémoire et des timers restent à compléter. `emulateCycle()` effectue le fetch/decode/execute, mais seul l'opcode `ANNN` (chargement de `I`) est implémenté. Le chargement de ROM et la boucle d'exécution sont encore des TODO ; `main.c` exécute actuellement un cycle puis s'arrête.

## Connexions conceptuelles
- [[Langage C]].
- [[Architecture des ordinateurs]].
- [[Machines virtuelles et interprétation]].
- [[Jeu d'instructions et opcodes]].
- [[Mémoire et adressage]].
- [[Systèmes numériques]].
- [[Projets et explorations]].
