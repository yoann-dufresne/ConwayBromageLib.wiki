# Mise en place de AVX
Pour mettre en place _AVX_ dans le constructeur de _conwayBromage_, on va d'abord s'intéresser aux éléments facilement transformables (par exemple, qui utilise des fonctions que l'on a déjà passé sous _AVX_
## Vérifier que les éléments sont triés dans l'ordre canonique avec _getCanonicalAVX_
Extrait du code original :<br>
```
...
sd_vector_builder builder(sdvSize, numberOfKmer);  //to build the future sd_vector
    while(kmerFlux >> word){  //work while there are words in the istream
        uint64_t kmer = m_kmerManipulator->encode(word);  //encode the word in a uint64_t
        if(m_kmerManipulator->getCanonical(kmer) != kmer){ //verify if it is canonic k-mer
            cout << "The file is not completely canonical" << endl;
            exit(1); //EXIT_FAILURE
        }
        builder.set(kmer);  //Set the k-mer in the builder
        kmerFlux >> word;  //Step the number of the given word
    } ...
```
Nous allons pour théoriquement améliorer cet extrait en regroupant les éléments encodés 4 par 4 pour faire le test de _getCanonical_. Comme l'appel à la fonction sera divisé par 4, on devrait obtenir une amélioration de la rapidité.<br>
Extrait avec implémentation d'_AVX_, premier essai : 
```
...
sd_vector_builder builder(sdvSize, numberOfKmer);
    uint64_t encodeList[4];  //We will store uint64_t encode k-mers here
    uint64_t j(0);
    kmerFlux >> word;  //Position on the first word
    while(j < numberOfKmer){
        for(int i = 0 ; i < 4 ; i++){
            encodeList[i] =  m_kmerManipulator->encode(word); //set in the encodeList
            kmerFlux >> word;  //Skip the number of the given word
            kmerFlux >> word;  //The next word
        }
        __m256i kmerVec = _mm256_setr_epi64x(encodeList[0], encodeList[1],  //__m256i construction
                encodeList[2], encodeList[3]);
        __m256i verif = m_kmerManipulator->getCanonicalAVX(kmerVec);  //Call to gerCanonicalAVX
        if(_mm256_testc_si256(verif, kmerVec) == 0){  //Verify if the two __m256i are equals
            cout << "The file is not completely canonical" << endl;
            exit(1); //EXIT_FAILURE
        }
        builder.set(kmerVec[0]); //Set elements in the builder
        builder.set(kmerVec[1]);
        builder.set(kmerVec[2]);
        builder.set(kmerVec[3]);
        j = j + 4;
    } ...
```
En comparant les 2 codes, on obtient les résultats suivants pour des k-mers de taille 11 :<br>
[[images/conwayBromageConstructAVX.png]]
Version _AVX_ : <br>
[[images/conwayBromageConstructAVX.PNG]]
Version sans _AVX_ : <br>
[[images/conwayBromageConstructClassique.PNG]]
On observe un léger gain de temps pour la version _AVX_. On peut essayer de faire encore mieux
## Version _AVX_ de _reverseComplementOfNucleotide_
On code une version de _reverseComplementOfNucleotide_ utilisant _AVX_ : <br>
```
__m256i KmerManipulatorACGT::reverseComplementOfNucleotide(const __m256i nucleotide){
    __m256i rev0 = _mm256_and_si256(_mm256_cmpeq_epi64(nucleotide, _mm256_set1_epi64x(0)), _mm256_set1_epi64x(3));  //Calculation of the reverse of A
    __m256i rev1 = _mm256_and_si256(_mm256_cmpeq_epi64(nucleotide, _mm256_set1_epi64x(1)), _mm256_set1_epi64x(2));  //Calculation of the reverse of C
    __m256i rev2 = _mm256_and_si256(_mm256_cmpeq_epi64(nucleotide, _mm256_set1_epi64x(2)), _mm256_set1_epi64x(1));  //Calculation of the reverse of G
    __m256i rev3 = _mm256_and_si256(_mm256_cmpeq_epi64(nucleotide, _mm256_set1_epi64x(3)), _mm256_set1_epi64x(0));  //Calculation of the reverse of T

    __m256i ulti = _mm256_or_si256(rev0, rev1);  //Assembly to create one single __m256i
    ulti = _mm256_or_si256(ulti, rev2);
    ulti = _mm256_or_si256(ulti, rev3);
    return ulti;
}
```
Même si cette version est plus efficace que son homologue sans _AVX_, le fait que l'ont ait besoin de remplir les éléments un à un dans le constructeur ne rend pas l'utilisation d'_AVX_ efficace ici. Ca va être le cas pour toutes les fonctions du même type.<br>
[[images/TestreverseOfNucleotides.png]]
## Pistes de réflexion 
Il faudrait voir s'il n'est pas possible de manipuler les string avec _AVX_. Il serait aussi intéressant de pouvoir supprimer le tableau pour pouvoir directement mettre les élements dans le créateur de ___m256i_
## Etude des pistes 
### Manipuler des strings avec _AVX_
Il n'est pas possible de directement manipuler des strings. En revanche, on peut les décomposer en char et gérer ces char avec 
``
_mm256_setr_epi8()
``
 qui prendra en paramètre 32 chars. Cela veut dire que l'on peut avoir au maximum un **32-mers** stocké dans 
``
_mm256_setr_epi8()
``
. On peut également avoir 2 **16-mers** et ainsi de suite.<br>
### Disparition du tableau de gestion
Dans la version _AVX_ actuelle, on gère l'encodage en stockant les k-mers encodés dans un tableau de 4 _uint64_t_ et ensuite on envoie les éléments du tableau dans un __m256i_.<br>
Le but est de rentrer directement les éléments dans le __m256i_, ce qui devrait théoriquement nous faire gagner un peu de rapidité.<br>
Après plusieurs essais, on se rend compte qu'il n'est pas possible de donner 4 éléments en même temps. Le parcours se fait de manière non concurrente, ce qui fait que les éléments ne se place pas nécessairement dans l'ordre dans le __m256_. Un vecteur en désordre sera inutilisable, il ne nous sera donc pas possible d'envisager cette possibilité.
## Conclusions sur l'utilisation d'_AVX_
Les tests précédents ont été effectués pour des __11-mers_. On se rend compte que lorsque l'on augmente k, la version AVX du constructeur devient de moins en moins intéressante par rapport à la version d'origine.
[[images/conwayBromageConstructAVX31mers.png]]
L'utilisation d'_AVX_ pour le constructeur semble être compliquée.<br>
On pourrait essayer de paralléliser l'utilisation de _encode_, mais cela impliquerait toujours l'utilisation d'un array pour d'abord stocker les mots, et ensuite les encoder (mettre tous les mots dans la version AVX de _encode_ risque de désordonner le tri, comme expliqué plus haut) ce qui risque de ne pas être plus rapide, mais au contraire de rajouter du temps d'exécution.
# Autres pistes d'améliorations
L'implémentation optimisée d'_AVX_ dans le constructeur semble difficile. Nous allons regarder s'il n'y a pas moyen d'améliorer les performances en modifiant certains aspects du code, sans pour autant faire appel au jeu d'instruction.
## Les appels successifs à ``>>``
Dans le code actuel, on fait appel à ``kmerFlux >> word`` pour pouvoir lire le fichier mot à mot. Un mot sur 2 est un chiffre (l'occurrence d'apparition), on utilise donc 2 appels à ``kmerFlux >> word`` pour un tour de boucle. SI on pouvait compresser ces appels, on devrait théoriquement pouvoir se déplacer plus vite.<br>
Extrait du code actuel :<br>
```
...
while(kmerFlux >> word) { //Read of a uncompressed k-mer
        uint64_t kmer = m_kmerManipulator->encode(word); 
        if (m_kmerManipulator->getCanonical(kmer) != kmer) {
            cout << "The file is not completely canonical" << endl;
            exit(1); //EXIT_FAILURE
        }
        kmerFlux >> word;  //Number of apparition of this k-mer in the sequence
        builder.set(kmer);
    }
...
```
Extrait du nouveau code :<br>
```
while(kmerFlux >> word >> numb) { //Read the k-mer and the number of apparition in the same line
        uint64_t kmer = m_kmerManipulator->encode(word);
        if (m_kmerManipulator->getCanonical(kmer) != kmer) {
            cout << "The file is not completely canonical" << endl;
            exit(1); //EXIT_FAILURE
        }
        builder.set(kmer);
    }
```
On obtient les performances suivantes en testant le constructeur sur le fichier **ecoli_count.txt** : 
[[images/testEcolidoublefleche.png]]
_perf_ pour le nouveau code du constructeur :<br>
[[images/constructorDoubleFleche.PNG]]
_perf_ pour l'original :<br>
[[images/constructorOriginal.PNG]]
Le gain de rapidité est visible à tous les niveaux. On s'aperçoit par ailleurs que la fonction _encode_ a un coput assez élevé, il pourrait être intéressant de regarder si on peut l'améliorer.
## La fonction _encode_
_encode_ prend en paramètre un _string_ et retourne un _uint64_t_, il va donc être difficile d'utiliser les instructions _AVX_ dessus. Après [quelques recherches](https://www.diego.assencio.com/?index=79a3928625303f53593f2112ebd8ac86), il semble que l'utilisation d'un _switch_ pourrait faire gagner du temps.
Nouvelle version de _encode_, pour _ACTG_ :<br>
```
uint64_t KmerManipulatorACTG::encode(const string word) {
    uint64_t hash = 0;
    uint64_t charval(0);
    for(uint i = 0 ; i < m_size ; i++){   //We go through the sequence to encode each nucleotides
        hash <<= 2; // We shift 2 bits to the right
        switch (word[i]) {
            case 'C':
                charval = 1;
                break;
            case 'T':
                charval = 2;
                break;
            case 'G':
                charval = 3;
                break;
            default:
                charval = 0;
        }
        hash += charval;
    }
    return hash;    //return the final hash of the sequence
}
```
 On obtient les résultats suivants :<br>
[[images/testEcolidoublefleche+swicthEncode.png]]
[[images/constructorDoubleFleche+switchencode.PNG]]
On observe que la consommation de _encode_ a baissé et qu'on a gagné du temps au niveau du constructeur.<br>
Avec les 2 modifications précédentes, on a gagné un peu moins de **14% de temps d'exécution**.
## Autres tentatives 
Comme on a observé un gain de temps grâce au _switch_ plus haut, on a essayé de l'implanter là où c'était possible dans le constructeur :<br>
Extrait du code original où l'on va implémenter le _switch_ :<br>
```
for(int i = 0; i < 4; i++){
        //for next and previous pmers
        char nucleotideOfI = m_kmerManipulator->decodeNucleotide(i);
        if(nucleotideOfI == 'A'){ 
            m_correspondingBitValueForNextPmers[i] = 128;
            m_correspondingBitValueForPrevPmers[i] = 8;  
        } else if(nucleotideOfI == 'C') {     
            m_correspondingBitValueForNextPmers[i] = 64; 
            m_correspondingBitValueForPrevPmers[i] = 4; 
        } else if(nucleotideOfI == 'G') {
            m_correspondingBitValueForNextPmers[i] = 32; 
            m_correspondingBitValueForPrevPmers[i] = 2; 
        } else {//'T'
            m_correspondingBitValueForNextPmers[i] = 16; 
            m_correspondingBitValueForPrevPmers[i] = 1; 
        }
    }
```
Les observations ne sont pas concluantes : 
[[images/testEcolidoublefleche_encodeNucleotidesTests.png]]
<br>
On a également cherché à minimiser le plus possible les boucles, notamment la boucle _while_ qui compte le nombres de k-mer contenus : 
```
 while(getline(kmerFlux, line)){
        numberOfKmer++;
    } 
```
On a pour cela utilisé la fonction _count_ afin de supprimer le _while_ :<br>
```
numberOfKmer=count(istreambuf_iterator<char>(kmerFlux),
                           istreambuf_iterator<char>(), '\n');
```
On observe une très légère diminution, mais pas assez importante pour qu'elle soit concluante :  
[[images/testEcolidoublefleche_algoCount.png]]
## Nouvelles pistes
Il faudrait voir s'il n'est pas possible d'encore améliorer _encode_. De plus, peut être que l'utilisation des _threads_ pourrait s'avérée utile dans une logique de distributeur-consommateur.