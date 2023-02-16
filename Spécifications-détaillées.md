## Contexte
Plateforme : C# winform sur Visual Studio avec monogame

Inspirations : Le jeu "Reigns" : https://fr.wikipedia.org/wiki/Reigns

<div align="center">![Reigns2](https://user-images.githubusercontent.com/114054413/219408543-8788dd02-2a18-43f6-badc-ca5446381ae7.jpg)</div>

Source : https://www.macstories.net/reviews/reigns-game-of-thrones-review/

## L'accueil

Nous allons créer une page d'accueil dans l'ambiance de notre jeu avec un bouton central pour démarrer une partie, un bouton pour les crédits et les règles ainsi qu'un petit bouton pour quitter.

## Les jauges

Quatre jauges représentent les statistiques de notre royaume. Ce sont la popularité (la satisfaction du peuple), la défense (les capacités de l'armée), l'argent (les fonds du royaume) et la population (le nombre d'habitants du royaume). Il faut gérer ces jauges grâce aux divers actions des cartes afin de les garder dans le positif. Si une jauge arrive à 0, cela provoque un _game over_ selon la jauge vide.

<div align="center">![jauges](https://user-images.githubusercontent.com/114054413/219408418-fb606cae-1232-4fec-8523-e6a6c387583f.png)</div>

Source : https://bagogames.com/reigns-review/

## Les cartes

Nous allons créer des cartes à dialogues avec deux choix possibles selon l'action décrite par la carte. Une fois le choix fait, l'action a un impact sur les jauges et la carte disparait avant l'apparition de la prochaine carte. Les cartes sont aléatoires et les jauges affectées seront mises en évidence selon le choix, avant la sélection de ce dernier.

## Les cartes spéciales (mini-jeux)

Nous allons créer deux catégories de cartes spéciales dont le choix peut provoquer un mini-jeu. 

La première est la carte énigme qui déclenche une énigme (un fenêtre avec un QCM). Si le joueur gagne, la jauge la plus basse augmente sinon elle se voit diminuée.

<div align="center">![enigme](https://user-images.githubusercontent.com/114054413/219408245-4e3a1316-9520-41f8-bba1-f44674ab7e15.png)</div>

Source : https://www.ledauphine.com/france-monde/2018/11/07/qui-veut-gagner-des-millions-revient-presente-par-camille-combal

La seconde est la carte combat qui déclenche un combat tour par tour (une fenêtre s'ouvre sur un combat). Dans le combat, nous avons la possibilité d'attaquer (la puissance de l'attaque est tirée aléatoirement dans une _range_ de dégâts possibles) ou de se défendre. Au début de chaque tour, l'ennemi nous dira s'il va faire une attaque forte ou faible (la puissance de l'attaque est tirée aléatoirement dans une _range_ de dégâts possibles). Cela nous permettra de choisir de façon stratégique l'action à faire. Si le joueur gagne, la popularité augmente. S'il perd, la défense se voit diminuée.

<div align="center">![combat](https://user-images.githubusercontent.com/114054413/219407891-7b40ac51-ed29-4069-ba34-9543fac61fb4.png)</div>

Source : https://www.gameskinny.com/623bu/heartbeast-studios-talks-a-new-course-to-teach-students-to-create-a-turn-based-rpg

## Victoire/défaite

Le but du jeu est de mourir de vieillesse. Pour cela, il faut réussir à garder les quatre jauges en positif pendant 99 ans soit 99 cartes.
Si une de ces jauges arrivent à 0, le joueur meurt selon la jauge vide (par exemple, si la jauge vide est celle de la défense, il meurt à cause d'une attaque ennemie sur le royaume).
Arrivé à l'écran de fin (victoire ou défaite), le joueur aura la possibilité de rejouer ou de quitter le jeu.

<div align="center">![endgame](https://user-images.githubusercontent.com/114054413/219407679-57fe3a8d-b6ed-41e1-b738-d49d77b1e74f.png)</div>

Source : https://bagogames.com/reigns-review/

[Maquette](Maquette)

[Retour Home](Home)