# Comment marche le système de combat

Le jeu utilise la POO pour fonctionner, les classes principales sont:
+ [`Stat`](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Stat.py): Représente les statistiques d'une entité.
+ [`Attaque`](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Attaque.py): Toute action qui puisse influer sur cette ou une autre entité.
+ [`Monstre`](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Monstre.py): 1er type d'entité, tout ennemi au joueur.
+ [`Joueur`](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Joueur.py): 2nd type d'entité, le personnage que contrôle le joueur.

## Détail fichier par fichier
+ [Attaque.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Attaque.py) contient (explications dans la [section correspondante](#les-attaques)):
	- `TypeAttaque` (énum)
	- `EffetAttaque` (enum ou alias de `int`)
	- `Attaque` (classe)
+ [Bouton.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Bouton.py) contient:
	- `Bouton` (classe): Gère les boutons de l'écran titre.
+ [dessin.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/dessin.py) contient:
	- Quelques fonctions de dessin.
+ [fonction_combat.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/fonction_combat.py) contient:
	- Des fonctions gerant les attaques des entitées
+ [fonctions_boutons.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/fonctions_boutons.py)
	- Les fonctions utilisées par les boutons de Bouton.py.
+ [import_var](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/import_var.py) a pour but:
	- d'importer les variables de variables_globales.py en assurant les modifications inter-modules (fichiers).
+ [Joueur.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Joueur.py) contient:
	- `Joueur` (classe): explications dans la [section correspondante](#joueur).
	- `joueur` (objet `Joueur`): Le joueur dans les combats.
+ [main.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/main.py) a pour but:
	- D'être le point de départ du programme pour le mode boss rush.
	- Itèrer parmis les combats
+ [Monstre.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Monstre.py) contient (explications dans la [section correspondante](#monstre)):
	- `TypeMonstre` (énum)
	- `Monstre` (classe)
+ [Stat.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Stat.py) contient:
	- `Stat` (classe: )explications dans la [section correspondante](#les-stats)
	- L'import de:
		* `enum.Enum` (classe)
		* `enum.auto()` (fonction)
+ [UI.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/UI.py) contient:
	- Des fonctions relatives à la GUI (notament l'écran titre).
	- Quleques fonctions qui dessine l'écran
+ [variables_globales.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/variables_globales.py) contient:
	- Toutes les variables globales
	- Les alias de types
	- Tous les imports externes (sauf les imports du module `enum`).

## Les entités
Une entité est un personnage indépendant en stats, attaques, … pouvant intervenir pendant les combat.  
Toutes les entités sont enregistrées dans la liste globale `entites_vivantes[]` (leurs IDs étant leurs index dans celle-ci).

Les entités ont un comportement personnalisé pour l'opérateur:
+ `del()`: Enlève l'entité de `entites_vivantes[]`. <!--Pas vraiment un opérateur mais restons simple.-->

Chaque entité est attendue d'avoir des méthodes avec ces signatures et respectant les descriptions:
>```Python
> def attaquer(self, id_cible : int, attaque : Attaque) -> bool
>```
Attaque l'entité avec l'ID `id_cible` avec `attaque`, renvoie `True` si l'attaque est un coup critique.

>```Python
> def subir_attaque(self, attaque : Attaque, stats_attaquant : Stat) -> bool
>```
Applique les effets de `attaque` sur l'entité courante, renvoie si l'entité est morte.

> ```Python
> def dessiner(self, surface : pygame.Surface, pos_x : int, pos_y : int) -> None
> ```
Dessine l'objet sur `surface` aux positions indiquées.

>```Python
> def dessiner_attaque(self, surface : pygame.Surface, clef_attaque : str|Attaque) -> None
>```
Dessine l'attaque avec pour clef `clef_attaque` (peut-être une attaque dans sa liste d'attaque, dans ce cas ce sera une `Attaque`).

>```Python
> def dessiner_barre_de_vie(self, surface : pygame.Surface, pos_x : int, pos_y : int) -> None
>```
Dessine la barre de vie à la position demandée.
___
Il est aussi attendu que les entités aient des propriétés `id` et `stats` au moins accessible en lecture.

### `Joueur`
Les fonctions concernant la classe `Joueur` sont séparées dans 2 fichiers [Joueur.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Joueur.py) et [fonction_combat.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/fonction_combat.py), celles étant dans le second fichiers le sont car elles s'appuient sur la fonction `rafraichir_ecran()` qui à besoin de beaucoup d'autres choses pour fonctionner.

Il n'y a qu'un seul objet joueur, c'est la variable `joueur` (déclarée dans [Joueur.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Joueur.py)).  
Il n'y a pas besion d'appeler de fonction pour l'ajouter ou l'enlever de `entites_vivantes[]` car le constructeur et le destructeur (`__init__()` et `__del__()`) s'en chargent automatiquement.

### `Monstre`
Toutes les fonctions concernant les monstres sont dans [Monstre.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Monstre.py).  
Tous les monstres sont automatiquement ajoutés à la liste `Monstre.monstres_en_vie[]` et à `entites_vivantes[]`.

Les monstres fonctionnent par types, un type de monstre est un monstre préfait: il aura ses stats et ses attaques propres. Les types sont gérés par l'énumération `TypeMonstre` (définie dans [Monstre.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Monstre.py)).  
Voici les types implémentés:
+ Blob (attaques physiques)
+ Sorcier (attaques magiques)

Il est préférable de créer les nouveaux monstres par `Monstre.nouveau_monstre()` pour initialiser l'instance à un type plutôt que des stats précises.  
Il faut effacer les monstres morts nous même avec `del()`.

## Les stats
Pour représenter les stats d'une entités, on utilise une instance de `Stat` (classe définie dans [Stat.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Stat.py)).

Pour le moment il y a sept stats:
- `vie`: La vie restante à l'entité détenant l'objet.
- `vie_max`: La valeur maximum que la vie puisse avoir.
- `force`: La puissance d'attaque physique.
- `defense`: La défense pour les attaques physiques.
- `magie`: La puissance d'attaque magiques.
- `defense_magique`: La défense pour les attaques magiques.
- `vitesse`: influera sur l'ordre des attaques (non implémenté).
- `crit_puissance`: Une valeur ajoutée au coups critiques.
- `crit_resistance`: Une résitance aux dégats critiques.

Chaque objets à en plus un attribut:
- `est_initialise`: Si l'objet à des valeurs pouvant être lues. Si `False` il faut considérer les valeurs des autres attributs comme incorrectes.

Les objets `Stat` ont un comportement personnalisé pour les opérateurs:
+ `==`: Renvoie `True` si les deux objets ne sont **pas** initialisés ou si leurs autres variables membres sont les mêmes.
+ `!=`: Renvoie l'opposé de l'opérateur `==`.
+ `str()`: Renvoie une string de débogage informant sur les attributs de l'objet.
+ `copy()` (du module `copy`): Copie tous les attributs de l'objet.

Je considère que la classe `Stat` est une _structure_ (terme inexistant pour le Python mais je n'ai rien de mieux), c'est-à-dire que la classe ne respecte pas l'[encapsulation](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/guides/Python.md#lencapsulation) et ses membres sont prévus pour n'être accédés que par une classe contenant un objet `Stat` qui lui sera privé.

## Les attaques
Chaque attaque est représentée par un objet `Attaque` (classe définie dans [Attaque.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Attaque.py)).  
Une attaque constituée des variables membres:
+ `_nom`: Le nom de l'attaque.
+ `_desc`: Une courte description.
+ `_puissance`: La puissance de l'attaque, sera utilisé pour calculer les dégats causés par l'attaque avec les stats du lanceur et de la victime.
+ `_type_attaque`: Le type de dommages causés par l'attaque (sera détaillé plus en bas.)
+ `_effet`: Le ou les effet.s causé.s de l'attaque (sera détaillé plus tard) (non utilisé).
+ `_crit_prob`: La chance de faire un coup critique, doit être sur $[0; 1]$.
+ `_friendly_fire`: Si l'attaque peut toucher le lanceur ou ses alliés.
+ `_ennemy_fire`: Si l'attaque peut toucher l'adversaire au lanceur ou ses alliés.
+ `_nom_surf`: Une surface contenantle nom de l'attaque rendered pour être dessiné à l'écran.
+ `_couleur`: La couleur dans laquelle l'attaque sera déssinée une fois lancée, changera sûrement en `Sprite` dans le futur.

Il y a aussi les attributs statiques:
+ `toujours_crits`: Outil de déboggage, permet de garantir un crit à chaque attaque.
+ `_PUISSANCE_CRIT`: Comment un crit devrait monter les dégats.
+ `_CRIT_IMG`: Une surface avec l'icône de crit déjà chargée.

Les objets `Attaque` ont un comportement personnalisé pour les opérateurs:
+ `==`: Compare les noms des attaques.
+ `!=`: Renvoie l'inverse de l'opérateur `==`.
+ `str()`: Renvoie une string de débogage informant sur les attributs de l'objet.

Les attaques ne se chargent pas d'infliger les dégats, elles sont chargées de seulement calculer les dégats infligés avec `Attaque.calculer_degats()`.  
Toutes les attaques prédéfinies sont dans le dictionnaire `ATTAQUES_DISPONIBLES[]` (défini dans [Attaque.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Attaque.py)).

Les attaques ont des types et des effets.  
les types sont membres de l'énumeration `TypeAttaque` (définie dans [Attaque.py](https://github.com/Lecodeurenretard/Trophee-NSI/tree/master/sources/combats/Attaque.py)) et dirigent la façon dont les dégats seront calculés et comment doit être traité.  
Les effets seront les modifications de statut appliqués au destinataire, ils ne sont pas encore implémentés.