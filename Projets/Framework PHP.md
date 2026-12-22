---
type: project
domain: web development
status: learning prototype
source: https://github.com/f469/php-framework
---
# Framework PHP

Projet d'apprentissage construit à partir du tutoriel officiel Symfony « Create your own PHP Framework ». Il assemble les composants Symfony plutôt que de partir d'un framework complet.

## Stack
- PHP >= 8.4.1.
- Composer et autoloading PSR-4.
- Symfony HttpFoundation, Routing et HttpKernel.
- PHPUnit et PHP-CS-Fixer.

## Architecture
- `index.php` charge l'autoloader, la configuration et le noyau.
- `src/Config/config.php` déclare les routes `/hello` et `/form`.
- `src/main.php` crée la requête, construit la collection de routes, effectue le matching, résout le contrôleur et ses arguments, puis envoie la réponse.
- Les contrôleurs délèguent le rendu à `App\Pages\Renderer`.
- `Renderer` inclut un template selon la route courante.

## Points techniques à surveiller dans l'état lu
- Les routes ne déclarent pas encore de méthodes HTTP autorisées.
- Le test est un test factice et son namespace `Test` ne correspond pas au mapping Composer `Tests\\`.
- Le rendu repose sur une inclusion de fichier à partir de `$_route` ; ce mécanisme mérite d'être encadré et testé.
- Le README reste très succinct.

## Connexions
- [[PHP]].
- [[Symfony]].
- [[HTTP et cycle requête-réponse]].
- [[Routage]].
- [[Autoloading et PSR-4]].
- [[Tests automatisés]].
- [[Architecture logicielle]].
- [[Projets et explorations]].
