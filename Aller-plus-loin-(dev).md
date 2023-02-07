# Pour les développeurs et développeuses :

le projet se compose en réalité en différentes parties :

- le "moteur" du jeu : un ensemble d’éléments qui interagissent entre eux avec des règles plus ou moins modifiables facilement (par l’interface de Godot (variables exportées...) ou par le code)

- un plugin de gestion des données qui permet de passer d’un "niveau" à l’autre, de les sauvegarder, de gérer les sauvegardes...

- des documents pédagogique liés à des protocoles pour animer des ateliers pour des publics d’âges différents.

- une export web d’un ensemble de "jeux" pour proposer un "méta-jeu" où chaque "jeu" est un niveau d’un jeu plus grand.

Il faut donc différencier les modifications prévues et compatibles entre elles pour créer une diversité de "jeu", avec des changements dans le "moteur" qui peuvent créer des incompatibilités *hard lock* (bugs, messages d’erreurs, crash) et/ou *soft lock* (niveau qui ne peut plus être terminé parce-que la physique du jeu à changer et donc un obstacle devient infranchissable)

## arborescence étrange

Beaucoup de choix qui structurent le projet sont fait pour faciliter la manipulation lors d’un atelier par une personne qui ne connaît pas forcément Godot et ne sait pas coder.

La structuration de l’arborescence des nœuds du projet permet de rendre visible dans la scene "Jeu" seulement les nœuds intéressants et faciles à modifier dans le cadre d’un atelier sur le level design et les bases du game design.

## 2D Kinematic Character Demo

Le projet a été créé et est maintenu comme un prolongement de l’exemple [2D Kinematic Character Demo](https://godotengine.org/asset-library/asset/113). Pour commencer à explorer le code, suivre les tutoriels associés permet de comprendre une grande partie du fonctionnement du nœud `Avatar` :

- [Introduction à la physique](https://docs.godotengine.org/fr/stable/tutorials/physics/physics_introduction.html)
- [Utiliser KinematicBody2D](https://docs.godotengine.org/fr/stable/tutorials/physics/using_kinematic_body_2d.html)
- [Personnage cinématique (2D)](https://docs.godotengine.org/fr/stable/tutorials/physics/kinematic_character_2d.html)
- [Vue d’ensemble du mouvement 2D](https://docs.godotengine.org/fr/stable/tutorials/2d/2d_movement.html)

Il peut-être intéressant d’être familier avec les [TileMaps](https://docs.godotengine.org/fr/stable/tutorials/2d/using_tilemaps.html), un peu avec les [Signaux](https://docs.godotengine.org/fr/stable/getting_started/step_by_step/signals.html) et savoir [exporter une variable dans l’éditeur](https://docs.godotengine.org/fr/stable/tutorials/scripting/gdscript/gdscript_exports.html) pour commencer à rajouter des modes de déplacement et interactions avec des `Items`.

## Tilemap

Les Tilemap sont des outils très faciles à prendre en main à l’usage mais assez complexes à utiliser dans le code et surtout dans les interactions physique. Ainsi, les tuiles qui sont sensées interagir avec le joueur au delà de la simple plateforme, sont remplacée au démarrage du niveau par des scènes StaticBody2D qui comportent les éléments nécessaires à leurs bon comportement (CollusionShape2D, Sprite, LightOccluder2D, animations, lights...). à part les plateforme noires, chaque tuile correspond donc à une scène qui sera importer en lieu et place.

## les Items

Au maximum, les effets physiques (déplacements et intéractions) offertent par les capacités/items sont codées dans le script attaché à chaque noeud capacité/item, qui héritent tous de la class `Item`. Ils contiennent les variables et fonctions propre à leur fonctionnement et modifie les états et attribues du noeud `Avatar`. L’intéractions entre deux items (ex: sauter alors qu’on escalade un mur) est géré dans `Avatar` par les états d’interaction (`jumping`, `bouncing`, `attacking`...).

Ajouter une capacité au personnage peut être plus ou moins complexe.
- Si c’est une mécanique de déplacement qui n’intéragie pas avec d’autres, cela pourrait tenir en quelques lignes et ne nécessite que quelque connaissance de géométrie et une intuition de la physique et des vecteurs (voir `Voler`). 
- Le besoin de prévoir une intéraction avec une autre capacité de déplacement, prévoire des bugs ou ajouter une animation demandera d’être un peu plus à laise avec Godot pour aller explorer l’objet `Avatar` et ses autres enfants (voir `Téléporter`, `Escalader`)
- Créer une nouvelle intéraction entre le personnage et son environement nécéssitera de créer et modifier d’autres Objets (voir `Protéger`, `Détruire`)

## 2D Kinematic Character Demo

Le projet a été créé et est maintenu comme un prolongement de l’exemple [2D Kinematic Character Demo](https://godotengine.org/asset-library/asset/113). Ainsi, suivre les tutoriels associés permet de comprendre une grande partie du fonctionnement et du code du nœud Avatar :

- [Introduction à la physique](https://docs.godotengine.org/fr/stable/tutorials/physics/physics_introduction.html)
- [Utiliser KinematicBody2D](https://docs.godotengine.org/fr/stable/tutorials/physics/using_kinematic_body_2d.html)
- [Personnage cinématique (2D)](https://docs.godotengine.org/fr/stable/tutorials/physics/kinematic_character_2d.html)
- [Vue d’ensemble du mouvement 2D](https://docs.godotengine.org/fr/stable/tutorials/2d/2d_movement.html)

Il peut-être intéressant d’être familier avec les [TileMaps](https://docs.godotengine.org/fr/stable/tutorials/2d/using_tilemaps.html), un peu avec les [Signaux](https://docs.godotengine.org/fr/stable/getting_started/step_by_step/signals.html) et savoir [exporter une variable dans l’éditeur](https://docs.godotengine.org/fr/stable/tutorials/scripting/gdscript/gdscript_exports.html).

## EditorPlugin
Pour facilité au maximum l’usage de l’interface graphique de l’éditeur des outils et automatismes sont pris en charge par un EditorPlugin.

## Export et moteur de rendu

Ce projet est bien sur pensé pour fonctionner au sein de fortes contraintes matérielles. PC d’écoles et de centres de loisirs, Smartphone (à tester en profondeur et adapter UI), Raspberry Pi (à tester) et Web (export jouable mais aussi édition avec [web editor](https://editor.godotengine.org/releases/latest/)).

Donc le projet utilise seulement GLES2 ([En termes d’API graphiques, le backend GLES2 correspond à OpenGL 2.1 sur ordinateur de bureau, OpenGL ES 2.0 sur mobile et WebGL 1.0 sur le web.](https://docs.godotengine.org/fr/stable/tutorials/rendering/gles2_gles3_differences.html)).

## Godot 4.0

~~je préfère attendre que la documentation et les exemples soit bien à jour avec la version 4.0 pour repartir du nouvel exemple de plateformeur 2D. Il semblerait qu’il y ai une refonte du KinematicBody2D et des changements avec les TileMap, l’import de Script, l’export de variable... [Kinematic character 2D](https://github.com/godotengine/godot-demo-projects/tree/4.0-dev/2d/kinematic_character)~~. Le portage vers la 4.0 est fait dans la branche [godot-4.0](https://github.com/CorentinBrule/kinematic/tree/godot-4.0) tout au long de la beta.

Même si les developpeurs de Godot [réitèrent](https://godotengine.org/article/status-of-opengl-renderer) leur intention de garder un moteur OpenGL pour le web et les petites machines.. Il faudra peut-être continuer de maintenir le projet en 3.x pour garantir le fonctionnement sur du matériel plus ancien.

## pistes de choses à faire

- vérifier la scene en utilisant le plugin (en cours)
- typage des variables dans la save json ? [{"type":type}](https://github.com/godotengine/godot/issues/11866)
- outils de migrations de save.
- BBcode dans "narrative" ([bug d’alignement à droite](https://github.com/godotengine/godot/issues/64738), solution pour la 4.0)

- refaire la doc atelier

- reset complet des états de l’Avatar à la mort et aux Restarts et états des Items avec cooldown et animation
- rajouter Item "Manger" (détruire couleur alliée), "Double saut" (comme téléportation mais vertical)

- MAJ du plugin et des editors scripts :
    - integration de l’arborescence dans fichier de save pour les prochaines versions ?
    - prévisualisation avant importation
- générer les documents pédagogiques à partir de Godot (grille de la carte, GDD)