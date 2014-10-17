## MIWA (Millemont Institute for Wisdom and Action)


Ce projet se réalise à travers plusieurs projets
* "Organiser une rave party"
* Visite Chateau
* Cabaret

Pour ce projet, on aura besoin d'une sono : http://en.wikipedia.org/wiki/Sound_reinforcement_system

Quel prédicat entre "Rave party" et "sono" ? : "av:requires"

Créer un schéma de l'ontologie (voir le schéma ci-joint).

1. 1er cas d'utilisation :
Un utilisateur créer une idée
2. 2ème cas d'utilisation :
Un utilisateur recherche un projet
3. 3ème cas d'utilisation :
Si l'utilisateur trouve son projet, il peut le lier à l'idée, sinon, il créer le projet et le lie à son idée

Use case fonctionnel :

    Ajouter un élément
    Décrire un élément
    Relier des PAIR

[[pix/DynamiserMillemont.png]]

## Story telling

Peter demande à ses amis de dynamiser Millemont.
Peter va sur l'application, et créer un élément [Ajouter un élément] décrivant son idée "Dynamiser Millemont".
Guillaume se connecte sur le site, et ajoute le projet "Rave Party" [Ajouter un élément].
Guillaume créer une relation entre le projet "Rave Party" et "Dynamiser Millemont" en utilisant la relation "concrétise" [Relier des PAIR].
Guillaume créer une ressource appelée "Sono" [Ajouter un élément].
Guillaume créer une relation entre le projet "Rave Party" et "Sono" en utilisant la relation "requires" _Relier_des_PAIR_.
Guillaume trouve l'acteur "Martin" et le relie a son projet "Rave Party" en utilisant la relation "lead", car c'est "Martin" qui va pousser ce projet...

Ecrire le story telling pour les 2 autres projets décrits dans le schéma de l'ontologie.