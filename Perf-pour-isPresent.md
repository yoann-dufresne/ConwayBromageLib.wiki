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
# AVX pour améliorer les performances
## Introduction d'_AVX_
AVX est un jeu d'instructions des processeurs _Intel_ et _AMD_. L'utilisation de ces instructions dans notre code va nous permettre d'utiliser une "fausse" parallélisation, ce qui devrait théoriquement améliorer les performances.<br>
Dans notre cas, _AVX2_ est particulièrement intéressant puisqu'il élargit les instructions d'_AVX_ et de _SSE_ en 256 bits. Comme nous utilisons des _uint64_t_, cela nous permettra de paralléliser les actions sur 4 variables.
### Utiliser les instructions d'_AVX_
Dans le code : 
``
#include<immintrin.h>
``
<br> Dans la ligne de compilation : 
``
-mavx2 //pour les instructions AVX et AVX2
``
### Les instructions utiles
Pour les moment, nous avons observé quelques instructions que nous pensons utiles pour _isPresent_ :<br>
L'instruction 
``
__m256i x;
``
 permet de déclarer un vecteur de 256 bits qui contient des _int_ (en l'occurrence des _long long int_).<br>
Cette déclaration est particulièrement intéressante car nous ne manipulons que des nombres entiers, notamment pour se déplacer dans les _sd_vector_. La version pour déclarer les _float_ est : 
``
__256 x;
``
<br>
Il y a plusieurs fonctions intéressantes pour l'initialisation :<br>
``
__m256i x = _m256_set_epi64x(0, 1, 2, 3)
``
 va permettre d'initialiser le vecteur avec les _int_ en paramètre, sous forme de _long long int_.<br>
**Remarque : ** avec cette fonction, le vecteur sera composé comme suit : _x = [3, 2, 1, 0]_<br>
Pour avoir un vecteur de la forme _x = [0, 1, 2, 3]_, il faut utiliser : 
``
__m256i x = _m256_setr_epi64x(0, 1, 2, 3)
``
<br> Si l'on veut un vecteur composé que d'un unique nombre : 
``
__m256i x = _m256_set1_epi64x(2) //remplis le vecteur de 4 long long int 2
``
<br>Si l'on veut remplacer un élément dans le ___m256i_ : 
``
x = _mm256_insert_epi64(x, 3, 2); //dans x, je remplace par 3 l'élément à l'emplacement 2
``
## Application d'AVX pour _isPresent_
_isPresent_ appelle _getCanonical_ qui elle-même appelle _reverseComplement_. On a vu dans _perf_ que _getCanonical_ est un point chaud. On a donc procédé à des modifications dans _isPresent_ et _getCanonical_ afin d'introduire _AVX_.<br>
Nouvelle version de _isPresent_ : 
```
bool ConwayBromage::isPresentSSE(uint64_t Kmer){
    int KmerSize = m_kmerSize-1;
    uint64_t next = Kmer << 2; //next contains XA where X is the Kmer
    int numberOfBitsToShift = KmerSize << 1;
    __m256i canon = m_kmerManipulator->getCanonicalSSE(_mm256_setr_epi64x(next, next+1, next+2, next+3));
    __m256i canop = m_kmerManipulator->getCanonicalSSE(_mm256_setr_epi64x(Kmer, (Kmer + (1 << numberOfBitsToShift)), (Kmer + (2 << numberOfBitsToShift)), (Kmer + (3 << numberOfBitsToShift))));
    if(m_sequence[canon[0]])   return true;
    if(m_sequence[canop[0]])   return true;
    if(m_sequence[canon[1]])   return true;
    if(m_sequence[canop[1]])   return true;
    if(m_sequence[canon[2]])   return true;
    if(m_sequence[canop[2]])   return true;
    if(m_sequence[canon[3]])   return true;
    if(m_sequence[canop[3]])   return true;
    return false;
}
```
Nouvelle version de _getCanonical_, exemple sur _ACGT_ : 
```
__m256i KmerManipulatorACGT::getCanonicalSSE(const __m256i kmer) {
    __m256i tab = kmer;
    uint64_t reverseCompl = reverseComplement(kmer[0]);
    if(reverseCompl < kmer[0]) tab = _mm256_insert_epi64(tab, reverseCompl, 0);
    reverseCompl = reverseComplement(kmer[1]);
    if(reverseCompl < kmer[1]) tab = _mm256_insert_epi64(tab, reverseCompl, 1);
    reverseCompl = reverseComplement(kmer[2]);
    if(reverseCompl < kmer[2]) tab = _mm256_insert_epi64(tab, reverseCompl, 2);
    reverseCompl = reverseComplement(kmer[3]);
    if(reverseCompl < kmer[3]) tab = _mm256_insert_epi64(tab, reverseCompl, 3);
    return tab;
}
```
On observe sur _perf_ (les version _AVX_ prennent le suffixe _SSE_): 
[[images/perfIsPresentAVX.PNG]]
La version de _getCanonical_ avec _AVX_ à un coût moins élevé. Cependant, on observe que la version _AVX_ de _isPresent_ coûte plus chère que la version classique, ce qui est probablement dus aux déclarations supplémentaires qu'imposent _AVX_.<br>
## Pistes d'améliorations
Plusieurs solutions d'optimisations s'offrent à nous :<br>
Nous pouvons revoir la structure de _isPresent_ afin d'implémenter _AVX_ dans _m_sequence_ pour rechercher les emplacements des vecteurs _AVX_ et non plus l'emplacement des éléments un par un.<br>
Nous pouvons également tenter d'implémenter _AVX_ dans _reverseComplement_. Cela pourrait être bénéfique puisque la fonction effectue de nombreux calculs. De plus, on appelle également _reverseComplement_ pour chaque élément, il pourrait être utile de l'appeler pour le vecteur ___m256_ entier.
## Etude des pistes
### Implémentation de _AVX_ dans _reverseComplement_
Comme énoncé plus haut, il peut être utile d'implémenter _AVX_ dans _reverseComplement_ pour voir si l'ont obtient de meilleurs résultats.
Nous nous servons des nouveaux éléments suivants :<br>
``
_mm256_or_si256(r1, r2)
``
 : Applique un _OU_ entre les 2 éléments ___m256_ r1 et r2.<br>
``
_mm256_and_si256(r1, r2)
``
 : Applique un _AND_ entres les 2 éléments.<br>
``
_mm256_srli_epi64(r1, x)
``
 : Applique un déplacement de x bits vers la droite sur r1. C'est l'équivalent de 
``
r1 >> x
``
<br>
``
_mm256_slli_epi64(r1, x)
``
 : La même chose à gauche : 
``
r1 << x
``
<br>
``
_mm256_andnot_si256(r1, r2)
``
 : Applique un _NAND_ entres r1 et r2.<br>
**Nous allons faire tous les tests de réécriture avec les instructions _AVX_ pour l'encodage _ACGT_.**<br>
Nouvelle version de _reverseComplement_ : <br>
```
__m256i KmerManipulatorACTG::reverseComplementAVX(const __m256i kmer) {
    __m256i allAtOne = _mm256_set1_epi64x(0xFFFFFFFFFFFFFFFF);
    __m256i val1 = _mm256_set1_epi64x(0x3333333333333333);
    __m256i val2 = _mm256_set1_epi64x(0x0F0F0F0F0F0F0F0F);
    __m256i val3 = _mm256_set1_epi64x(0x00FF00FF00FF00FF);
    __m256i val4 = _mm256_set1_epi64x(0x0000FFFF0000FFFF);
    __m256i val5 = _mm256_set1_epi64x(0x00000000FFFFFFFF);
    __m256i res = _mm256_andnot_si256(kmer, allAtOne);  // res = ~kmer
    res = (_mm256_or_si256(_mm256_and_si256(_mm256_srli_epi64(res, 2), val1), _mm256_slli_epi64(_mm256_and_si256(res, val1), 2))); \\res = ((res>> 2 & 0x3333333333333333) | (res & 0x3333333333333333) <<  2);
    res = (_mm256_or_si256(_mm256_and_si256(_mm256_srli_epi64(res, 4), val2), _mm256_slli_epi64(_mm256_and_si256(res, val2), 4)));
    res = (_mm256_or_si256(_mm256_and_si256(_mm256_srli_epi64(res, 8), val3), _mm256_slli_epi64(_mm256_and_si256(res, val3), 8)));
    res = (_mm256_or_si256(_mm256_and_si256(_mm256_srli_epi64(res, 16), val4), _mm256_slli_epi64(_mm256_and_si256(res, val4), 16)));
    res = (_mm256_or_si256(_mm256_and_si256(_mm256_srli_epi64(res, 32), val5), _mm256_slli_epi64(_mm256_and_si256(res, val5), 32)));
    res = _mm256_srli_epi64(res, (2 * (32 - m_size)));
    return res;
}
```
Tests avec _perf_ et graphe temporel :<br>
[[images/perfIsPresent/reverseComplementAVX.PNG]]
[[images/perfIsPresent/timePerfReverseComplementAVX.png]]
La version avec les instructions _AVX_ est bien plus performante : On observe une diminution par quasiment 3 du coût sur _perf_ ainsi qu'une diminution très notable du temps d'exécution, ce qui est logique.<br>
### Réécriture de la version AVX de _getCanonical_
On a revu la version déjà modifiée de _getCanonical_ afin de pouvoir y utiliser la nouvelle version de _reverseComplement_.<br>
Nouvelle version de _getCanonical_ :<br>
```
__m256i KmerManipulatorACGT::getCanonicalSSE(const __m256i kmer) {
    __m256i tab = kmer;
    __m256i reverseCompl = reverseComplementAVX(kmer);
    if(reverseCompl[0] < kmer[0]) tab = _mm256_insert_epi64(tab, reverseCompl[0], 0);
    if(reverseCompl[1] < kmer[1]) tab = _mm256_insert_epi64(tab, reverseCompl[1], 1);
    if(reverseCompl[2] < kmer[2]) tab = _mm256_insert_epi64(tab, reverseCompl[2], 2);
    if(reverseCompl[3] < kmer[3]) tab = _mm256_insert_epi64(tab, reverseCompl[3], 3);
    return tab;
}
```
Tests avec _perf_ et graphe temporel :<br>
[[images/perfIsPresent/getCanonicalAVX.PNG]]
[[images/perfIsPresent/timePerfGetCanonicalAVX.png]]
Encore une fois, on observe que la version _AVX_ de _getCanonical_ faisant appel à la version de _reverseComplement_ présentée plus haut, est plus performante. Même si elle reste encore un point chaud dans les informations de _perf_, on remarque que son coût a réduit de plus de moitié.<br>
On suppose que le coût s'est un peu élevé par rapport à celui de _reverseComplement_ car on n'utilise pas les instructions de comparaisons d'_AVX_.
### Nouvelle écriture de _isPresent_ et nouvel opérateur
On décide d'écrire un nouvel opérateur qui pourra directement utiliser les éléments ___m256_ et faire la recherche dans le _sd_vector_<br>
Nouvel opérateur : 
```
bool ConwayBromage::operator[](__m256i i) const {
    if(m_sequence[i[0]]) return true;
    if(m_sequence[i[1]]) return true;
    if(m_sequence[i[2]]) return true;
    if(m_sequence[i[3]]) return true;
    return false;
}
```
On réécrit une nouvelle version de _isPresent_ qui va pouvoir utiliser l'opérateur et le nouveau _getCanonical_ : 
```
bool ConwayBromage::isPresentSSE(uint64_t Kmer) const {
    int KmerSize = m_kmerSize-1;
    uint64_t next = Kmer << 2;
    int numberOfBitsToShift = KmerSize << 1;
    if(operator[](m_kmerManipulator->getCanonicalSSE(_mm256_setr_epi64x(next, next+1, next+2, next+3)))) return true;
    if(operator[](m_kmerManipulator->getCanonicalSSE(_mm256_setr_epi64x(Kmer, (Kmer + (1 << numberOfBitsToShift)),
                                                    (Kmer + (2 << numberOfBitsToShift)), (Kmer + (3 << numberOfBitsToShift)))))) return true;
    return false;
}
```
Tests avec _perf_ et graphe temporel (de comparaison et pour 1 million d'éléments) :<br>
[[images/perfIsPresent/isPresentReverseComplementAVX.PNG]]
[[images/perfIsPresent/ComparaisonIsPresentAVX.png]]
On se rend compte que la version _AVX_ n'est pas la plus performante du point de vue de _perf_.<br>
Si on se réfère au graphe de comparaison temporelle, on observe que la version _AVX_ est plus rapide jusqu'à un pourcentage de présence de 70%. On a observé des variations de ce seuil entres 60% et 70%.
[[images/perfIsPresent/timePerfisPresent1M.png]]
De même pour 1 million d'éléments aléatoires, le temps d'exécution de la version _AVX_ est plus long. 
### Nouvelles pistes
Nous pensons que le problème réside dans le fait que nous cherchons les emplacements dans le _sd_vector_ un à un avec les éléments du ___m256i_, ce qui n'est pas très optimisé et risque de devenir très coûteux. Il s'agit en fait de la même observation que celle que l'on a fait dans _getCanonical_ pour expliquer que la fonction était plus coûteuse que _reverseComplement_.<br>
Une nouvelle piste serait de voir s'il est possible d'utiliser les éléments de comparaison des instructions _AVX_ commme 
``
_mm256_cmpeq_epi64(__m256i s1, __m256i s2);
``
 qui va comparer les éléments de s1 et s2 entres eux.<br>
On pourrait appliquer cette instruction dans le _getCanonical_ puis voir si c'est appliquable dans le _isPresent_ ou dans le nouvel opérateur.
### Utilisation des comparateurs
On a fait une nouvelle version de _getCanonical_ qui va utiliser les comparateurs d'AVX.<br>
```
__m256i KmerManipulatorACGT::getCanonicalVX(const __m256i kmer) {
    __m256i reverseCompl = reverseComplementAVX(kmer);
    __m256i cmp1 = _mm256_cmpgt_epi64(kmer, reverseCompl);
    __m256i cmp2 = _mm256_cmpgt_epi64(reverseCompl, kmer);
    __m256i and1 = _mm256_and_si256(cmp2, kmer);
    __m256i and2 = _mm256_and_si256(cmp1, reverseCompl);
    __m256i ult = _mm256_or_si256(and1, and2);
    return ult;
}
```
On observe les performances suivantes : 
[[images/timePerfGetCanonicalCompareInstruction.png]]
Nous allons maintenant tester le tout dans _isPresent_ pour voir si le gain est significatif : <br>
[[images/isPresentCompareInstruction.PNG]]
[[images/isPresentCompareInstru.png]]
Grâce à la nouvelle version de _getCanonical_, on observe que l'utilisation des instructions de comparaisons de _AVX_ a permis un gain important de rapidité.
### Recherche sur une version plus rapide sans AVX
Murat a travaillé en parallèle sur une façon d'optimiser les fonctions sans l'utilisation de AVX. Sa fonction, qui supprime l'utilisation de _getCanonical_, est plus rapide que l'actuelle version _AVX_ de _isPresent_ présentée ci-dessus.<br>
On a implémenté _AVX_ dans cette version du code afin de voir si ça nous faisait gagner en efficacité :<br>
La version _AVX_ du code de _isPresent_ proposé par Murat :<br>
```
...
if(Kmer > m_limit) { //we must have nonCompressedKmer < 4^(P-1)
        cout << "The value of the kmer must be strictly inferior to 4^(P-1) i.e " << m_limit << endl;
        return false;
    }
    uint64_t RC_Kmer = m_kmerManipulator->reverseComplement(Kmer) >> 2;
    uint64_t RC_Kmer_ShiftedOf2Bits = RC_Kmer << 2;
    uint64_t next = Kmer << 2;

    __m256i PmerNext = _mm256_setr_epi64x(next, next+1, next+2, next+3);
    __m256i RC_PmerNext = _mm256_setr_epi64x(RC_Kmer + m_RC_shifted[0], RC_Kmer + m_RC_shifted[1],
                                            RC_Kmer + m_RC_shifted[2], RC_Kmer + m_RC_shifted[3]);
    __m256i cmp1 = _mm256_cmpgt_epi64(PmerNext, RC_PmerNext);
    __m256i cmp2 = _mm256_cmpgt_epi64(RC_PmerNext, PmerNext);
    __m256i and1 = _mm256_and_si256(cmp2, PmerNext);
    __m256i and2 = _mm256_and_si256(cmp1, RC_PmerNext);
    __m256i ultN = _mm256_or_si256(and1, and2);
    if(operator[](ultN)) return true;
    __m256i PmerPrev = _mm256_setr_epi64x(Kmer + m_nucleotides_shifted[0], Kmer + m_nucleotides_shifted[1],
                                         Kmer + m_nucleotides_shifted[2], Kmer + m_nucleotides_shifted[3]);
    __m256i RC_PmerPrev = _mm256_setr_epi64x(RC_Kmer_ShiftedOf2Bits + m_RC[0], RC_Kmer_ShiftedOf2Bits + m_RC[1],
                                            RC_Kmer_ShiftedOf2Bits + m_RC[2], RC_Kmer_ShiftedOf2Bits + m_RC[3]);
    cmp1 = _mm256_cmpgt_epi64(PmerPrev, RC_PmerPrev);
    cmp2 = _mm256_cmpgt_epi64(RC_PmerPrev, PmerPrev);
    and1 = _mm256_and_si256(cmp2, PmerPrev);
    and2 = _mm256_and_si256(cmp1, RC_PmerPrev);
    __m256i ultP = _mm256_or_si256(and1, and2);
    if(operator[](ultP)) return true;
    return false; ...
```
[[images/implemnouvelleversAVX.png]]
[[images/nouvelleversionIsPresent.PNG]]
L'utilisation d'_AVX_ rend la fonction plus lente, mais réduit son coût sur _perf_
