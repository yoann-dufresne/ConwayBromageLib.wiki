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
## Pistes de réflexion 
Il faudrait voir s'il n'est pas possible de manipuler les string avec _AVX_. Deplus les fonctions comme _reverseComplementOfNucleotide_ et son homologue ont l'air de pouvoir être adaptées à _AVX_