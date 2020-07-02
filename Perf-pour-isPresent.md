# Utilisation de perf sur _isPresent_ en vu d'améliorer la fonction
## L'état actuel
_isPresent_ est actuellement composé de 8 conditions comme suit :<br>
```
...
 uint64_t next = Kmer << 2;
    if(m_sequence[m_kmerManipulator->getCanonical(next)])   return true;
    if(m_sequence[m_kmerManipulator->getCanonical(next+1)]) return true;
    if(m_sequence[m_kmerManipulator->getCanonical(next+2)]) return true;
    if(m_sequence[m_kmerManipulator->getCanonical(next+3)]) return true;
    int numberOfBitsToShift = KmerSize << 1;
    if(m_sequence[m_kmerManipulator->getCanonical(Kmer)])   return true;
    if(m_sequence[m_kmerManipulator->getCanonical(Kmer + (1 << numberOfBitsToShift))]) return true;
    if(m_sequence[m_kmerManipulator->getCanonical(Kmer + (2 << numberOfBitsToShift))]) return true;
    if(m_sequence[m_kmerManipulator->getCanonical(Kmer + (3 << numberOfBitsToShift))]) return true;
...
```
Nous sommes obligé d'appeler _getCanonical_ pour chaque éléments potentiellement capable de contenir le _k-mer_ que l'on étudie car la séquence ne stocke que des _k-mers canoniques_. Pour faire une rechercher dedans, nous devons nous assurer que l'élément est bien canonique.<br>
On obtient avec _perf_ les informations suivantes : 
[[images/perfIsPresent/perfIsPresentIf.PNG]]
_getCanonical_ est un point chaud selon _perf_, ça veut dire que la fonction va sûrement nécessiter des révisions.<br>
## isPresent avec boucle
Avant d'étudier directement _getCanonical_, nous aimerions observer s'il n'y a pas un moyen d'optimiser son utilisation dans _isPresent_ au moyen de boucle par exemple. Nous allons remplacer la succession de conditions par une boucle _for_ et observer le temps d'exécution ainsi que les données de _perf_.<br>
La boucle for :<br>
```
...
for(int i = 0 ; i < 4 ; i++){
    if(m_sequence[m_kmerManipulator->getCanonical(next+i)])   return true;
    if(m_sequence[m_kmerManipulator->getCanonical(Kmer + (i << numberOfBitsToShift))]) return true;
} ...
```
Nous observons les informations suivantes : <br>
Affichage de _perf_ pour la version _if_ et la version _for_ :<br>
[[images/perfIsPresent/perfIsPresentIf.PNG]]
[[images/perfIsPresent/perfIsPresentFor.PNG]]
Nous nous apercevons que le coût de la version avec boucle est beaucoup plus important.<br>
Paradoxalement, cette version semble légèrement plus rapide :<br>
[[images/perfIsPresent/Test_metrique_for_and_if.png]]
## Hiérarchisation des conditions
Dans la nature, on rencontre une prédominance de _A_. Cela signifie que les éléments seront plus susceptibles d'avoir des successeurs contenant des _A_ et donc d'être présent pour ces occurences.<br>
On décide de modifier la disposition des conditions afin de les hiérarchiser :<br>
```
...
if(m_sequence[m_kmerManipulator->getCanonical(next)])   return true; //getCanonical(XA) where X is the Kmer
if(m_sequence[m_kmerManipulator->getCanonical(Kmer)])   return true; //getCanonical(AX) where X is the Kmer
if(m_sequence[m_kmerManipulator->getCanonical(next+1)]) return true; //getCanonical(XC)
if(m_sequence[m_kmerManipulator->getCanonical(Kmer + (1 << numberOfBitsToShift))]) return true; //getCanonical(CX)
if(m_sequence[m_kmerManipulator->getCanonical(next+2)]) return true; //getCanonical(XG)
if(m_sequence[m_kmerManipulator->getCanonical(Kmer + (2 << numberOfBitsToShift))]) return true; //getCanonical(GX)
if(m_sequence[m_kmerManipulator->getCanonical(next+3)]) return true; //getCanonical(XT)
if(m_sequence[m_kmerManipulator->getCanonical(Kmer + (3 << numberOfBitsToShift))]) return true; //getCanonical(TX)
...
```
On obtient les informations suivantes :<br>
_perf_ pour les conditions triées (regarder l'élément isPresentFor) :
[[images/perfIsPresent/perfIsPresentSortedIf.PNG]]
Comparaison des temps d'exécution pour isPresent avec conditions triées et non triées : 
[[images/perfIsPresent/Test_metrique_sorted_unsorted.png]]
Le tri ne semble pas engendrer de changements significatifs. Il va falloir regarder s'il est possible d'améliorer le point chaud que représente _getCanonical_ plutôt que d'essayer de l'optimiser dans _isPresent_.
