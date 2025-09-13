# Les bonnes pratiques
Voici les bonnes pratiques que je suis pour avoir un code compréhensible.

## La beauté du code
Évidemment la [PEP 8](https://peps.python.org/pep-0008/) est la référence en Python mais ici, nous parlerons que de ce qui n'est pas dit ou ce que j'évite délibérément. 

### Indentation et caractères blancs
1. 1 niveau d'indentation doit toujours être 4 espaces. 
1. On indente les lignes vides au plus petits nombres de tabs possible. Comme nous travaillons en Python, il n'y a aucun caractère pour signaler la fin d'un block de code, on indique alors par ne pas indenter la ligne:
```Python
for i in range(10):
    if i == 1:    
        print("J'aime bien", end='')
        # accepté mais pas bon
    print("le nombre 5")
```
```Python
for i in range(10):
    if i == 1:    
        print("J'aime bien", end='')
    # accepté et bon
    print("le nombre 5")
```

## Les types
2. On indique au maximum le type des variables, "les types sont [la forme] la plus simple ainsi que la meilleure documentation " comme disaient les [guidelines C++](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i4-make-interfaces-precisely-and-strongly-typed).
4. On indique le maximum sauf pour les méthodes magiques et self. Les types de retour des méthodes magiques (`.__init__()`, `.__del__()`, `.__copy__()`, etc...) et le type de self ne sont pas indiqués car ils sont évidents et nous n'avons jamais à les appeler par nous même ce qui évite les erreurs de types.
3. Les types doivent être le plus descriptifs possible, quitte à créer des alias. Quand les annotations sont utilisées, elles sont aussi importantes que les noms des variables.

## La POO
8. Les dictionnaires sont biens jusqu'à ce que l'on puisse en faire des classes. Dès que les clefs sont constantes (comme pour [les stats avant refactorisation](https://github.com/Lecodeurenretard/Trophee-NSI/blob/1e88f1e97a25131e1fdea62c31379e96d40324a9/main.py)), il faut en faire une classe. Les classes sont pour cette utilisation meilleures que les dictionnaires car 1 elles sont un type à part entière (pratique pour les annotations) et 2 on peut y lier des fonctions dédiées qui peuvent être inaccessible à l'utilisateur.
3. Un membre d'une classe est non publique, à moins qu'une autre partie du code en aie besoin. On respecte le principe de l'encapsulation.
4. Les classe ne respectant pas l'encapsulation doivent être des dataclass. Une classe peut s'affranchir de l'encapsulation n'est qu'un dictionnaire avancé, si l'on a pas besoin de plus, la classe voudrait sûrement des méthodes automatiquement générées. 
5. Les classes doivent suivre cette ordre pour la définition de leurs membres:
     1. Attributs statiques constants (non publics puis publics)
     1. Attributs statiques variables (non publics puis publics)
     2. `.__init__()` et `.__del__()`
     3. Conversions vers d'autres types (`.__bool__()`, `.__str__()`, ...)
     4. `.__iter__()`
     8. Opérateurs
         1. `.__eq__()` puis `.__ne__()` (correspondants à `==` et `!=`)
         2. `.__lt__()` puis `.__gt__()` (correspondants à `<` et `>`)
         3. `.__le__()` puis `.__ge__()` (correspondants à `<=` et `>=`)
         4. `.__pos__()` puis `.__neg__()` (correspondants à `+` et `-` unaires*)
         5. `.__add__()` puis `.__sub__()` (correspondants à `+` et `-` binaires*)
         6. `.__mul__()`, `.__truediv__()` puis `.__floordiv__()` (correspondants à `*`, `/` et `//`)
         7. `.__mod__()` (correspondant à `%`)
         8. `.__pow__()` (correspondant à `**`)
         9. Opérateurs bitwise (ordre non précisé car ils ne serons pas utilisés)
     5. Autres méthodes magiques
     7. Méthodes statiques (non publiques puis publiques)
     6. Propriétés
         1. getters (`@property`) (non publiques puis publiques)
         2. setters (`@property.setter`) (non publiques puis publiques)
         3. deleters (`@property.deleter`) (non publiques puis publiques)
     7. Méthodes non statiques (non publiques puis publiques)

\*Opérateurs **unaires** et **binaires**: Un opérateur unaire ne prend qu'un seul objet en argument (ex: `+1`, `-6`, `~True`); les opérateurs binaires en prennent deux (ex: `1 + 2`, `9 - 6`, `True and False`).
<!--## Logique-->
<!--1. Si vous pensez à quelque chose, peut-être que la bibliothèque standard l'a mieux implémenté.-->
