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
Nous obtenons la série de graphes suivantes : 
 