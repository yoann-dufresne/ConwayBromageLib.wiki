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

## Précisions d'utilisations
### Point sur les _hot spots_ et les _events_
Le but de l'utilisation de _perf_ va être de trouver les _hot spots_, c'est-à-dire les régions du programme avec le temps d'exécution le plus long. Si on arrive à optimiser ces régions, le gain de rapidité sera remarquable.<br>
Pour voir les _hot spots_, on va se servir du flag **cpu-clock**<br>
Ensuite, on va regarder le nombre _d'events_ avec le flag **page-faults**.<br>
On doit au préalable savoir si le prog est _CPU-bound_ (il fait beaucoup de calculs) ou _memory_bound_ (il écrit/lit beaucoup de données en mémoire).<br>
En regardant où se situe les _events_ dans le programme et si ils ont un rapport correlé avec un_hot spot_, cela signifiera qu'il y a un problème de performance à régler.
### Collecter les données
On va collecter les données avec les flags qui nous intéressent, à savoir _cpu-clock_ et _page_faults_ :
``
sudo perf record -e cpu-clock,faults ./monprog
``
<br>
### Profiler avec _stdio_
Le flag _stdio_ va permettre d'envoyer le _profile_ sur l'entrée standard. Ca va nous permettre entres autres de récupérer le _profile_ dans un fichier pour ensuite faire des comparaisons : 
``
sudo perf report --stdio --sort comm,dso
``
<br> Avec cette commande, on va pouvoir voir les éléments les plus lents, où sont les faults, etc.<br>
Dans notre cas, nous ne sommes intéressés que par les éléments sur lesquels on peut avoir de l'influence (par exemple, pas le _kernel_). Si on veut les éléments uniquement relatifs à ntore programme : 
``
sudo perf report --stdio --dsos=myprog
``