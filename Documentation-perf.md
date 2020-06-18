# Documentation sur perf
## Record
_Perf_ va montrer les fonctions qui prennent le plus de temps en terme de pourcentage.<br>
Effectuer le record d'un programme : <br>
``
$ perf record ./myprog
``
<br> Cela va créer un fichier _perf.data_ qui va contenir : <br>
- Combien de fois _perf_ est appelé pour écrire des données<br>
- Le nombre d'échantillons<br>
- La taille du fichier perf<br>
## Report
Le **Overhead** de _report_ montre le pourcentage de temps passé dans un élément (par exemple une fonction)<br>
Appeler report après l'appel ci-dessus :<br>
``
$ perf report
``
<br>Appeler le callgraph : <br>
```
$ perf record -g ./myprog
perf report
```
### Les colonnes _children_ et _self_ 
_children :_ Indique le coût des appels ultérieurs<br>
_self : _Indique le coût de la fonction elle-même<br>
### Lecture des éléments 
- Coût _children_ haut et coût _self_ bas : **La fonction fait un appel qui coûte cher**
- Coût _children_ bas et coût _self_ haut : **La fonction en elle-même coûte cher**
- les _"+"_ : **La fonction fait un appel qui nous est accessible**, c'est à dire que l'on peut aller voir ce qui se passe à l'intérieur.<br>
