# Qu'est ce que c'est ?

**Valgrind** est une VM qui gère une suite de logiciels. Un des logiciels est **callgrind** qui permet de "profiler" càd faire des analyses de performances sur des programmes. Quant à **qcachegrind**, c'est un outil qui permet de visualiser graphiquement les analyses faîtes par callgrind. <br>

# Comment l'utiliser ? 

Après avoir installé Valgrind et qcachegrind Il suffit d'exécuter deux commandes :
```
//on suppose qu'on a compilé notre code et l'exécutable généré est nommé 'exec'
valgrind --tool=callgrind ./exec // produit un fichier comportant ses analyse sous le nom de 'callgrind.out.x' avec x un nombre
qcachegrind callgrind.out.x
```
**Remarque** : Pas besoin d'installer callgrind. Normalement, il est présent dans Valgrind. <br>

Après avoir effectué ses deux commandes, une fenêtre apparaît dans l'application qcachegrind. Il présente des informations intéressantes tels que : <br>
- "Self cost" : indique le pourcentage de temps passé dans une certaine fonction X, ce pourcentage est par rapport au temps d’exécution total du programme.
- "Inclusive cost" (abv. 'incl') : indique le pourcentage de temps passé dans les sous-fonctions (qu'appellent notre fonction X) par rapport au temps d’exécution total du programme.
- "Called" : indique le nombre de fois que la fonction X a été appelée.
- Pour voir le code source lié à une fonction, cliquer sur la fonction et en haut à droite cliquer sur l’onglet « source code ». Cet onglet montre chaque instruction de la fonction ainsi que différentes informations relatifs aux appels de fonctions à l'intérieur.
- Pour voir l'arbre des appels d'une fonction, cliquer sur la fonction et en bas à droite cliquer sur l’onglet « Callgraph ». Chaque appel de fonction comporte sous son nom le "inclusive cost" cad le pourcentage de temps consacré à l'appel des fonctions suivantes par rapport au temps d'exécution total du programme.
- Callers (onglet en haut à droite) : une fois cliqué sur la fonction X, dans l'onglet callers on peut voir les fonctions qui ont appelés la fonction X

Si self est haut, il faut chercher à optimiser la fonction elle-même.
Si self est bas et incl. est haut, mieux vaut chercher à optimiser une des sous-fonctions appelées.
