# Les bonnes pratiques
Voici les bonnes pratiques que je suis pour avoir un code compréhensible.

## La beauté du code
Évidemment la [PEP 8](https://peps.python.org/pep-0008/) est la référence en Python mais ici, nous parlerons que de ce qui n'est pas dit ou ce que j'évite délibérément. 

### Indentation et caractère blancs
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
2. On indique au maximum le type des variables, "les types sont la plus simple et la meilleur documentation" comme disaient les [guidelines C++](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i4-make-interfaces-precisely-and-strongly-typed).
4. On indique le maximum sauf pour les méthodes magiques et self. Les types de retour des méthodes magiques (`.__init__()`, `.__del__()`, `.__copy__()`, etc...) et le type de self ne sont pas indiqués car ils sont évidents et nous n'avons jamais à les appeler par nous même ce qui évite les erreurs de types.
3. Les types doivent être le plus descriptifs possible, quitte à créer des alias. Quand les annotations sont utilisées, elles sont aussi importantes que les noms des variables.

## La POO
8. Les dictionnaires sont biens jusqu'à ce que l'on puisse en faire des classes. Une classe meilleure qu'un dictionnaire car elle a un type.
3. Un membre d'une classe est non publique, à moins qu'une autre partie du code en aie besoin. On respecte le principe de l'encapsulation.
4. Les classe ne respectant pas l'encapsulation doivent être des dataclass. Une classe peut s'affranchir de l'encapsulation n'est qu'un dictionnaire avancé, si l'on a pas besoin de plus, la classe voudrait sûrement des méthodes automatiquement générées. 

## Logique
1. Si vous pensez à quelque chose, peut-être que la bibliothèque standard l'a mieux implémenté. 
