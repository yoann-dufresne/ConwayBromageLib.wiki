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
Le problème vient de la forme des fichiers (pour l'instant .txt) qui nous traitons :<br>
Ils sont de la forme : _k-mer\tnombre d'apparition_. Pour faire la lecture mot à mot, on utilise 2 fois ``kmerFlux >> word;`` pour sauter le nombre d'apparition. Le fait d'avoir besoin de faire 2 appels nous empêche de directement entrer _word_ dans le __m256i_. On a donc fait une petite fonction qui va renvoyer le bon string pour directement faire appel à _encode_ dans le __m256_ :<br>
```
string rightWord(istream& kmer){
    string word("");
    kmer >> word;  //Skip the number of apparition
    kmer >> word; //the word we want to encode
    return word;
}
```
Extrait des modifications du code du constructeur : <br>
```
...
kmerFlux >> word;
while(j < numberOfKmer){
        __m256i kmerVec;
        if(j < 4){ //For the first loop, we need to call "kmerFlux >> word" only one time
            kmerVec = _mm256_setr_epi64x(m_kmerManipulator->encode(word), m_kmerManipulator->encode(rightWord(kmerFlux)), //call encode directly in kmerVec
                                         m_kmerManipulator->encode(rightWord(kmerFlux)), m_kmerManipulator->encode(rightWord(kmerFlux)));
        }else{ //Need to call 2 times for every other loops
            kmerVec = _mm256_setr_epi64x(m_kmerManipulator->encode(rightWord(kmerFlux)), m_kmerManipulator->encode(rightWord(kmerFlux)),
                                         m_kmerManipulator->encode(rightWord(kmerFlux)), m_kmerManipulator->encode(rightWord(kmerFlux)));
        }
        __m256i verif = m_kmerManipulator->getCanonicalAVX(kmerVec);  //verifying __m256
        if(_mm256_testc_si256(verif, kmerVec) == 0){
            cout << "The file is not completely canonical" << endl;
            exit(1); //EXIT_FAILURE
        } ...
```
On observe les performances suivantes : <br>
[[images/AddRightWordCBConstructor.png]]
[[images/ConstructAVX+rightWord.PNG]]
On gagne encore un peu de rapidité par rapport à la version précédente.