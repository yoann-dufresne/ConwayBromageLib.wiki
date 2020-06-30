# Etude temporelle de isPresent en vu des tests de performance
## Avant l'étude : mise en place des scripts et fonctions de tests
Afin de tester efficacement le comportement temporel de isPresent, nous avons décidé de procéder de la manière suivante :<br>
Nous allons tester le comportement pour plusieurs jeux de données, chacuns impliquant un pourcentage de présence différent.<br>
Par présence, on entend un _k-mer_ pour lequel _isPresent_ renverra _true_.<br>
Par exemple, si l'on souhaite créer un jeu de données de _1000000_ d'éléments, avec un pourcentage de présence de _10_, il y aura _100000_ éléments pour lesquels _isPresent_ retournera _true_.<br>
Nous avons construit une fonction _ratioForIsPresent_ (dans **Performances.cpp**) qui prend en paramètre le _pourcentage de présence souhaitée_, le _nombre d'éléments souhaité_ pour le jeu de données et un objet _ConwayBromage_ pour pouvoir comparer les _k-mers_ du jeu aux éléments du _sd_vector_ et connaître l'encodage. _ratioForIsPresent_ va construire un jeu de données que nous allons tester avec _isPresent_.<br>
Nous effectuons ce test avec la fonction _metricForIsPresent_ qui va également remplir le fichier txt _perfIsPresent.txt_ avec les temps observés pour chaque pourcentage donné.<br>
Enfin, on utilise un script Python _graphsForIsPresent.py_ qui va nous permettre de générer des graphes pour observer le comportement.
## Détermination des jeux de données à utiliser
Nous avons décidé d'utiliser 11 jeux de données différents.<br>
Le but est de couvrir des poucentages de présence allant de _0_ à _100%_.<br>
Le jeu de données sera toujours constitué de _1000000_ d'éléments, qui vont varier en fonction du pourcentage de présence souhaité.<br>
Il faudra construire le jeu pour les encodages _ACGT_ et _ACTG_ afin de vérifier qu'il n'y a pas de différences notables.<br>
<br>
On va donc construire dans un premier temps la séquence qui composera le _sd_vector_ de l'objet _ConwayBromage_.<br>
Par exemple : 
``
python3 involveGenerate_counts.py -k 11 -n 1000000 -f ACGT | sort > plageTest.txt 
``
<br>On utilisera ensuite cette séquence afin de construire le jeu de données de test (pour l'exemple, le jeu sera ici constitué de 1000000 de 10-mers)<br>
## Observations
Nous obtenons la série de graphes suivantes : <br>
Pour un encodage _ACGT_ : <br>
[[images/Test_Metrique_1M_ACGT.png]]
Pour un encodage _ACTG_ : <br>
[[images/Test_Metrique_1M_ACTG.png]]
<br>
Tout d'abord, on remarque que **plus le pourcentage de présence est élevé, plus le temps d'exécution est faible** et ce, peu importe l'encodage.<br>
De plus, au vu des __diagrammes barres__, on observe que **le traitement de la présence pour l'encodage _ACGT_ est légèrement plus rapide que pour l'encodage _ACTG_**.<br>
Afin de vérifier la tendance, on va répéter les tests, mais cette fois pour un jeu de 10000000 de données.<br>
On obtient, pour _ACGT_ : <br>
[[images/Test_Metrique_10M_ACGT.png ]]
Pour _ACTG_ : <br>
[[images/Test_Metrique_10M_ACTG.png ]]
<br>
On observe toujours que l'encodage _ACGT_ a un traitement légèrement plus rapide, mais on ne voit pas d'augmentation significative de l'écart entres les 2 graphes. On peut en déduire que le problème ne semble pas venir du nombre d'éléments analysé.
## Explications
### Un pourcentage de présence plus élevé induit un temps d'exécution plus faible
Le fait qu'un pourcentage de présence élevé induise un temps d'exécution faible est logique et était attendu du fait de l'architecture de _isPresent_.<br>
Afin de savoir si un élément est présent ou non, la fonction passe par une série de condition à vérifier. Elle renverra _true_ dès qu'une des conditions se vérifie. Si aucunes des conditions n'est vérifiée, elle renverra _false_.<br>
Extrait de _isPresent_ :<br>
```
 uint64_t next = Kmer << 2; //next contains XA where X is the Kmer
    if(m_sequence[m_kmerManipulator->getCanonical(next)])   return true; //getCanonical(XA) where X is the Kmer
    if(m_sequence[m_kmerManipulator->getCanonical(next+1)]) return true; //getCanonical(XC)
    if(m_sequence[m_kmerManipulator->getCanonical(next+2)]) return true; //getCanonical(XG)
    if(m_sequence[m_kmerManipulator->getCanonical(next+3)]) return true; //getCanonical(XT)
    int numberOfBitsToShift = KmerSize << 1;  
    if(m_sequence[m_kmerManipulator->getCanonical(Kmer)])   return true; //getCanonical(AX) where X is the Kmer
    if(m_sequence[m_kmerManipulator->getCanonical(Kmer + (1 << numberOfBitsToShift))]) return true; //getCanonical(CX)
    if(m_sequence[m_kmerManipulator->getCanonical(Kmer + (2 << numberOfBitsToShift))]) return true; //getCanonical(GX)
    if(m_sequence[m_kmerManipulator->getCanonical(Kmer + (3 << numberOfBitsToShift))]) return true; //getCanonical(TX)
```
S'en suit l'effet suivant : **plus il y a d'éléments présents dans le jeu de tests, moins l'on parcourera de conditions puisque l'on s'arrête dès qu'il y en a une vraie**.<br>
Si on contraire, il y a peu d'éléments présents, le programme va plus souvent tester la totalité des conditions, ce qui lui fera perdre du temps.
### isPresent pour _ACGT_ semble légèrement plus rapide
Ce phénomène vient forcément du fait qu'il y a un traitement qui s'opère différemment pour _ACGT_ et _ACTG_.<br>
Dans _isPresent_, on fait appel à _getCanonical_ qui lui même fait appel à _reverseComplement_. _reverseComplement_ dépend de l'encodage choisi et on observe que les 2 versions ne sont pas identiques. En effet, la version de _reverseComplement_ pour _ACTG_ possède une ligne en plus : 
``
res = res ^ 0xAAAAAAAAAAAAAAAA;
``
<br> On peut supposer qu'une ligne en plus pourrait être responsable d'un temps légèrement plus long. Il faudra faire des tests de performance et regarder si on peut améliorer _reverseComplement_ pour _ACTG_.
 