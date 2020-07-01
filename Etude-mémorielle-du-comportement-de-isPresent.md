# Etude mémorielle de isPresent en vu des tests de performance
## Création du jeu de données et procédé
Nous allons nous servir du dernier jeu de données dont nous parlons dans [l'étude temporelle de isPresent](https://github.com/yoann-dufresne/ConwayBromageLib/wiki/Etude-temporelle-du-comportement-de-isPresent), à savoir 10000000 de données avec un pourcentage de présence qui variera de 0 à 100% par pallier de 10.<br>
L'outils _memory_profiler_ va nous permettre d'afficher un graphe correspondant à la mémoire utilisée par le programme au cours du temps. Nous allons donc tester les 11 différents pourcentage de présence un à un dans un premier temps, puis tous supperposés ensuite.
## Lecture du graphe 
Pour lire le graphe, nous allons prendre l'exemple d'un jeu de _10 millions de données avec un pourcentage de présence de 40 %, encodage ACGT_.<br>
Comme on ne peut pas tester la fonction _isPresent()_ seule (Il faut au minimum créer les objets _ConwayBromage_ et _KmerManipulator_ ainsi que le jeu de données de test), nous allons tester le corps de programme suivant : 
```
...
ifstream f("./plageTestACGT.txt", ios::in);
KmerManipulatorACGT k(11);
ConwayBromage cb(f, &k);
int_vector<> ratio = ratioForIsPresent(40, 10000000, cb);  //Construction du jeu de données
for(int i = 0 ; i < ratio.size() ; i++){
        cb.isPresent(ratio[i]);
} ...
``` 
Nous allons d'abord visualiser la première partie du code (de _ifstream_ à _int_vector<>ratio_) afin de pouvoir traiter la partie qui nous intéresse, à savoir celle contenant _isPresent()_ : <br>
[[images/ratio40+CBKmer.png]]
<br>
Puis le graphe total du code :<br>
[[images/Complete40.png]]
<br>On aperçoit clairement la figure du premier graphe dans le graphe total, ce qui va nous permettre de séparer les éléments pour n'analyser que ce qui concerne la fonction _isPresent()_. Nous pouvons présenter les éléments comme suit, il faut noter que cette observation sera vraie pour toutes les autres analyses de pourcentage individuelle : 
[[images/AnalyseComplete40ACGT.png]]
## Observations
### La mémoire utilisée pour _isPresent_
En nous servant des graphes précédents, on observe que l'utilisation mémoire ne varie pas sur la partie concernant _isPresent_.<br>
En observant tous les graphes, on se rend compte que peu importe le pourcentage de présence de départ, l'utilisation mémoire est toujours la même.<br> Les **80,8 MiB** proviennent de la création du _int_vector_, _isPresent()_ ne consome donc presque rien.
### Le temps d'utilisation de la mémoire
On peut observer les 2 extrêmes pour regarder s'il y a une variation notable (toujours avec l'encodage _ACGT_).<br>
Pour un pourcentage de présence de 0% : 
[[images/complete0.png]]
Pour un pourcentage de présence de 100% : 
[[images/complete100.png]]
Tout d'abord, on remarque que le temps d'utilisation mémoire de la première partie ne varie quasiment pas entre les 2 graphes (**entre 0,94 et 0,96 secondes**).<br>
On observe que **plus le pourcentage de présence est élevé, plus le temps d'utilisation mémoire est faible**. Cette observation était souhaitée puisqu'elle vient appuyer les observations déjà faites pour la partie temporelle.<br>
On en déduit donc que, pour un jeu de 10000000 de données, on utilisera de la mémoire **pendant environs 2 secondes pour le cas le plus favorable** (tous les éléments sont présents) et **pendant environs 6 à 6,5 secondes pour le cas le plus défavorable** (aucuns éléments ne sont présents).
### Les encodages _ACGT_ et _ACTG_
Comme pour l'étude temporelle, on va regarder si les encodages influencent l'utilisation mémoire. On prend pour exemple les tracés pour un pourcentage de présence de 70.<br>
Graphe pour ACGT : 
[[images/Complete70ACGT.png]]
Graphe pour ACTG :
[[images/Complete70ACTG.png]]
On remarque que la première partie dure légèrement plus longtemps dans le cas _ACTG_, mais ça ne devrait pas influencer l'étude de la consommation mémoire de _isPresent()_.<br>
On s'aperçoit que la consommation mémoire dans les 2 cas pour _isPresent()_ dure environs 3 secondes. On observe des variations très minimes pour tous les graphes. On peut donc en conclure que, premièrement **la consommation mémoire n'est pas influencée par l'encodage** et deuxièmement que **le temps de consommation de la mémoire est quasiment identique**.
## Explications
### La mémoire utilisée
On n'observe aucuns pics d'utilisation mémoire, ce qui est une bonne chose. Cela signifie qu'il n'y a pas d'appels dans _isPresent()_ qui provoque une consommation excessive. Cependant, il ne nous est pas non plus possible de détecter facilement où faire des améliorations de performances.
### La durée d'utilisation mémoire
L'explication de la durée est détaillée dans l'étude temporelle. Si le programme met plus de temps à s'exécuter, il est normal que sa consommation mémoire se poursuive pendant tous le temps d'exécution. La réduction du temps d'exécution entraînera donc forcément une baisse de la consommation mémoire sur la durée.
### _ACGT_ et _ACTG_
Le fait que le mémoire utilisée soit la même et qu'il y ait peu de différences entres les graphes signifie que l'encodage n'influence pas ou peu la fonction _isPresent()_, ce qui était une caractéristique souhaitée.
## Graphe tout en un
On représente également un graphe où tous les pourcentages de présence sont représentés pour les 2 encodages. On se rend compte que les 2 graphes sont quasiment identiques.<br>
Pour ACTG : 
[[images/AnalyseAllACTG.png]]
Pour ACGT : 
[[images/AllACGT.png]]  
_Remarque : _ Les chutes d'utilisation mémoire sont dues à la fonction qui construit les tests (_ratioForIsPresent()_) et sont indépendantes de l'analyse de _isPresent()_.
## Annexe de graphe
Encodage _ACGT_ de 0 à 100% : 
[[images/ratioACGTisPresent/Complete0.png]]
[[images/ratioACGTisPresent/Complete10.png]]
[[images/ratioACGTisPresent/Complete20.png]]
[[images/ratioACGTisPresent/Complete30.png]]
[[images/ratioACGTisPresent/Complete40.png]]
[[images/ratioACGTisPresent/Complete50.png]]
[[images/ratioACGTisPresent/Complete60.png]]
[[images/ratioACGTisPresent/Complete70.png]]
[[images/ratioACGTisPresent/Complete80.png]]
[[images/ratioACGTisPresent/Complete90.png]]
[[images/ratioACGTisPresent/Complete100.png]]
Encodage _ACTG_ de 0 à 100% : 
[[images/ratioACTGisPresent/Complete0.png]]
[[images/ratioACTGisPresent/Complete10.png]]
[[images/ratioACTGisPresent/Complete20.png]]
[[images/ratioACTGisPresent/Complete30.png]]
[[images/ratioACTGisPresent/Complete40.png]]
[[images/ratioACTGisPresent/Complete50.png]]
[[images/ratioACTGisPresent/Complete60.png]]
[[images/ratioACTGisPresent/Complete70.png]]
[[images/ratioACTGisPresent/Complete80.png]]
[[images/ratioACTGisPresent/Complete90.png]]
[[images/ratioACTGisPresent/Complete100.png]]