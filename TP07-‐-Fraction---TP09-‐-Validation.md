# TP07 - Fraction
L'implémentation de la classe Fraction peut être trouvée [ici](https://github.com/Sleeeee/t201-dev-II/blob/main/tp/tp07-09/tp07_fraction.py). Toutes les méthodes ont été implémentées, y compris des méthodes facultatives, telles que la surcharge des opérateurs `==`, `!=`, `<`, `>`, `>=`, `<=`.

NB : À noter qu'en plus des consignes indiquées, cette implémentation possède une méthode `ǵcd()` permettant de calculer le plus grand diviseur commun. Cette méthode est utilisée pour réduire la forme de la fraction (ex: `4/2 = 2/1`). La réduction est automatique, c'est-à-dire que la forme est réduite lorsqu'une instance de Fraction voit son numérateur ou dénominateur modifié (donc également à l'initialisation).

# TP09 - Validation
Lors de l'exécution du [script de validation](https://github.com/Sleeeee/t201-dev-II/blob/main/tp/tp07-09/tp09_testing.py), voici le résultat imprimé dans le terminal : 
```
Ran 24 tests in 0.034s
OK
```
En utilisant la fonctionnalité de code coverage de PyCharm, on obtient une couverture globale de 99% : 
![Coverage](https://github.com/Sleeeee/t201-dev-II/blob/main/tp/tp07-09/images/coverage.png)

Cette analyse nous indique que le code est très exhaustivement couvert par les tests. Attention, cela ne veut pas pour autant dire que tous les cas de figure ont été traités. C'est par un choix de paramètres réfléchi que ces possibilités peuvent être gérées par nos tests.

Ci-dessous se trouvent une retranscription des paramètres employés dans les tests ainsi que les valeurs retournées par le script.

| Méthode                 | Paramètres                                  | Valeur retour                            |
|-------------------------|---------------------------------------------|------------------------------------------|
| \_\_init()\_\_              | Fraction(7, 3)                              | Fraction(7, 3)                           |
|                         | Fraction(21, 6)                             | Fraction(7, 2)                           |
|                         | Fraction(1, 3.1)                            | TypeError                                |
|                         | Fraction(2.0, 4)                            | TypeError                                |
|                         | Fraction("hello", 5)                        | TypeError                                |
|                         | Fraction(2, "test")                         | TypeError                                |
|                         | Fraction(0, 5)                              | Fraction(0, 1)                           |
|                         | Fraction(12, 0)                             | ValueError                               |
|                         | Fraction(-6, 12)                            | Fraction(-1, 2)                          |
|                         | Fraction(7, -2)                             | Fraction(-7, 2)                          |
|                         | Fraction(-15, -10)                          | Fraction(3, 2)                           |
| gcd()                   | Fraction(1, 1).gcd(16, 4)                   | 4                                        |
|                         | Fraction(1, 1).gcd(24, 18)                  | 6                                        |
|                         | Fraction(1, 1).gcd(12, -8)                  | 4                                        |
|                         | Fraction(1, 1).gcd(-9, -6)                  | 3                                        |
| \_\_str()\_\_               | str(Fraction(8, 2))                         | "4"                                      |
|                         | str(Fraction(7, 2))                         | "7/2"                                    |
|                         | str(Fraction(18, 16))                       | "9/8"                                    |
| as_mixed_number()       | Fraction(7, 2).as_mixed_number()            | "3 and 1/2"                              |
|                         | Fraction(46, 16).as_mixed_number()          | "2 and 7/8"                              |
|                         | Fraction(9, 3).as_mixed_number()            | "3"                                      |
| \_\_add()\_\_               | Fraction(5, 3) + Fraction(12, 4)            | Fraction(14, 3)                          |
|                         | Fraction(5, 3) + 8                          | Fraction(29, 3)                          |
|                         | Fraction(12, 4) + 8                         | Fraction(11, 1)                          |
|                         | Fraction(5, 3) + 5.2                        | TypeError                                |
| \_\_sub()\_\_               | Fraction(4, 6) - Fraction(9, 4)             | Fraction(-19, 12)                        |
|                         | Fraction(9, 4) - Fraction(4, 6)             | Fraction(19, 12)                         |
|                         | Fraction(4, 6) - 2                          | Fraction(-4, 3)                          |
|                         | Fraction(9, 4) - 2                          | Fraction(1, 4)                           |
|                         | Fraction(4, 6) - 5.0                        | TypeError                                |
| \_\_mul()\_\_               | Fraction(6, 5) * Fraction(9, 34)            | Fraction(27, 85)                         |
|                         | Fraction(6, 5) * -3                         | Fraction(-18, 5)                         |
|                         | Fraction(9, 34) * -3                        | Fraction(-27, 34)                        |
|                         | Fraction(6, 5) * 1.1                        | TypeError                                |
| \_\_truediv()\_\_           | Fraction(9, 5) / Fraction(8, -2)            | Fraction(-9, 20)                         |
|                         | Fraction(8, -2) / Fraction(9, 5)            | Fraction(-20, 9)                         |
|                         | Fraction(9, 5) / 5                          | Fraction(9, 25)                          |
|                         | Fraction(8, -2) / 5                         | Fraction(-4, 5)                          |
|                         | Fraction(9, 5) / 0                          | ValueError                               |
|                         | Fraction(9, 5) / 2.1                        | TypeError                                |
| \_\_pow()\_\_               | Fraction(5, 4) ** 3                         | Fraction(125, 64)                        |
|                         | Fraction(5, 4) ** -5                        | Fraction(1024, 3125)                     |
|                         | Fraction(5, 4) ** Fraction(-4, 2)           | Fraction(16, 25)                         |
|                         | Fraction(-4, 2) ** 4                        | Fraction(16, 1)                          |
|                         | Fraction(-4, 2) ** -3                       | Fraction(-1, 8)                          |
|                         | Fraction(5, 4) ** 1.2                       | TypeError                                |
| \_\_eq()\_\_                | Fraction(-8, 4) == Fraction(18, 38)         | False                                    |
|                         | Fraction(-8, 4) == -2                       | True                                     |
|                         | Fraction(18, 38) == Fraction(9, 19)         | True                                     |
|                         | Fraction(-8, 4) == Fraction(9, 19)          | False                                    |
|                         | Fraction(-8, 4) == 5                        | False                                    |
|                         | Fraction(-8, 4) == -2.0                     | TypeError                                |
| \_\_float\_\_             | Fraction(5, 6)                             | 0.8333333333333334                       |
|                        | Fraction(93, 14)                           | 6.642857142857143                        |
|                        | Fraction(9, -32)                           | -0.28125                                 |
|                        | Fraction(-12, -35)                         | 0.34285714285714286                      |
| \_\_ne\_\_                | Fraction(5, 23) != Fraction(12, 6)         | True                                     |
|                        | Fraction(5, 23) != Fraction(15, 69)        | False                                    |
|                        | Fraction(12, 6) != Fraction(15, 69)        | True                                     |
|                        | Fraction(12, 6) != 2                       | False                                    |
|                        | Fraction(5, 23) != 0.8                     | TypeError                                |
| \_\_gt\_\_                | Fraction(35, 32) > Fraction(6, -10)        | True                                     |
|                        | Fraction(35, 32) > Fraction(-7, -5)        | False                                    |
|                        | Fraction(6, -10) > Fraction(-7, -5)        | False                                    |
|                        | Fraction(6, -10) > Fraction(35, 32)        | False                                    |
|                        | Fraction(-7, -5) > Fraction(35, 32)        | True                                     |
|                        | Fraction(-7, -5) > Fraction(6, -10)        | True                                     |
|                        | Fraction(35, 32) > 1                       | True                                     |
|                        | Fraction(6, -10) > 0                       | False                                    |
|                        | Fraction(-7, -5) > 2                       | False                                    |
|                        | Fraction(35, 32) > 9.3                     | TypeError                                |
| \_\_ge\_\_                | Fraction(9, 3) >= Fraction(18, 7)          | True                                     |
|                        | Fraction(9, 3) >= Fraction(36, 14)         | True                                     |
|                        | Fraction(18, 7) >= Fraction(36, 14)        | True                                     |
|                        | Fraction(18, 7) >= Fraction(9, 3)          | False                                    |
|                        | Fraction(36, 14) >= Fraction(9, 3)         | False                                    |
|                        | Fraction(36, 14) >= Fraction(18, 7)        | True                                     |
|                        | Fraction(9, 3) >= 3                        | True                                     |
|                        | Fraction(18, 7) >= 0                       | True                                     |
|                        | Fraction(36, 14) >= 6                      | False                                    |
|                        | Fraction(9, 3) >= 1.8                      | TypeError                                |
| \_\_lt\_\_                | Fraction(-3, -7) < Fraction(12, 9)         | True                                     |
|                        | Fraction(-3, -7) < Fraction(32, 19)        | True                                     |
|                        | Fraction(12, 9) < Fraction(32, 19)         | True                                     |
|                        | Fraction(12, 9) < Fraction(-3, -7)         | False                                    |
|                        | Fraction(32, 19) < Fraction(-3, -7)        | False                                    |
|                        | Fraction(32, 19) < Fraction(12, 9)         | False                                    |
|                        | Fraction(-3, -7) < 1                       | True                                     |
|                        | Fraction(12, 9) < 0                        | False                                    |
|                        | Fraction(32, 19) < 2                       | True                                     |
|                        | Fraction(-3, -7) < 3.7                     | TypeError                                |
| \_\_le\_\_                | Fraction(4, 2) <= Fraction(10, 5)          | True                                     |
|                        | Fraction(4, 2) <= Fraction(7, 4)           | False                                    |
|                        | Fraction(10, 5) <= Fraction(7, 4)          | False                                    |
|                        | Fraction(10, 5) <= Fraction(4, 2)          | True                                     |
|                        | Fraction(7, 4) <= Fraction(4, 2)           | True                                     |
|                        | Fraction(7, 4) <= Fraction(10, 5)          | True                                     |
|                        | Fraction(4, 2) <= 2                        | True                                     |
|                        | Fraction(10, 5) <= 1                       | False                                    |
|                        | Fraction(7, 4) <= 2                        | True                                     |
|                        | Fraction(4, 2) <= 1.2                      | TypeError                                |
| is_zero()           | Fraction(0, 7).is_zero()                   | True                                     |
|                        | Fraction(12, 9).is_zero()                  | False                                    |
|                        | Fraction(0, -5).is_zero()                  | True                                     |
| is_integer()        | Fraction(6, 3).is_integer()                | True                                     |
|                        | Fraction(15, 7).is_integer()               | False                                    |
|                        | Fraction(-8, 2).is_integer()               | True                                     |
| is_proper()         | Fraction(3, 7).is_proper()                 | True                                     |
|                        | Fraction(10, 3).is_proper()                | False                                    |
|                        | Fraction(-5, 9).is_proper()                | True                                     |
| is_unit()           | Fraction(1, 3).is_unit()                   | False                                    |
|                        | Fraction(1, 1).is_unit()                   | True                                     |
|                        | Fraction(-1, 1).is_unit()                  | False                                    |
| is_adjacent_to()    | Fraction(4, 2).is_adjacent_to(Fraction(7, 4)) | True                                   |
|                        | Fraction(4, 2).is_adjacent_to(Fraction(5, 2)) | True                                   |
|                        | Fraction(7, 4).is_adjacent_to(Fraction(5, 2)) | False                                  |
|                        | Fraction(7, 4).is_adjacent_to(Fraction(4, 2)) | True                                   |
|                        | Fraction(5, 2).is_adjacent_to(Fraction(4, 2)) | True                                   |
|                        | Fraction(5, 2).is_adjacent_to(Fraction(7, 4)) | False                                  |
|                        | Fraction(4, 2).is_adjacent_to(2)           | False                                    |
|                        | Fraction(7, 4).is_adjacent_to(2)           | True                                     |
|                        | Fraction(5, 2).is_adjacent_to(3)           | True                                     |
|                        | Fraction(4, 2).is_adjacent_to(4.2)         | TypeError                                |
