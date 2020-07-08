Il y a ci-dessous le code de la fonction successors. Le code de la fonction isPresent est identique mis-à-part le fait que on fait un return true si on trouve un pmer.
```
uint8_t ConwayBromage::successors(uint64_t Kmer) const{
    if(Kmer > m_limit) { //we must have nonCompressedKmer < 4^(P-1)
        cout << "The value of the kmer must be equal or inferior to 4^(P-1) i.e " << m_limit << endl;
        return 0; //empty
    }
    uint8_t res = 0;
    //we build the eight possible successors 
    //RC means reverse complement
    uint64_t PmerPrev, RC_PmerNext, RC_PmerPrev;
    uint64_t PmerNext = Kmer << 2; //<-> XA where X is the Kmer
    uint64_t RC_Kmer = m_kmerManipulator->reverseComplement(Kmer) >> 2;
    uint64_t RC_Kmer_ShiftedOf2Bits = RC_Kmer << 2;

    for(int i = 0; i < 4; i++){ 
        //next
        RC_PmerNext = RC_Kmer + m_RC_shifted[i]; //YX where X is the reverse complement of the kmer and Y is the reverse complement of the last nucleotide of the pmer
        if(m_sequence[(PmerNext < RC_PmerNext)?PmerNext:RC_PmerNext]){ //if the pmer is present 
            res ^= m_correspondingBitValueForNextPmers[i];
        }
        //previous
        PmerPrev = Kmer + m_nucleotides_shifted[i]; //equals to AX then CX then GX then TX where X is the Kmer
        RC_PmerPrev = RC_Kmer_ShiftedOf2Bits + m_RC[i];
        if(m_sequence[(PmerPrev < RC_PmerPrev)?PmerPrev:RC_PmerPrev]){
            res ^= m_correspondingBitValueForPrevPmers[i];
        }
        PmerNext++; //equals to XA then XC then XG then XT
    }
    
    return res;
}
```
Les principales variables utilisées sont : 
```
uint64_t PmerPrev; //contiendra successivement les 4 pmers previous dans la boucle for
uint64_t RC_PmerPrev; //contiendra le reverse complément du pmer previous courant (change à chaque tour de boucle)
uint64_t PmerNext; //contiendra d'abord le premier pmer next puis les suivants dans la boucle for
uint64_t RC_PmerNext; //contiendra le reverse complément du pmer next courant (change à chaque tour de boucle)
uint64_t RC_Kmer; //contiendra le reverse complément du kmer donnée en paramètre
uint64_t RC_Kmer_ShiftedOf2Bits; //contiendra RC_Kmer décalé de deux bits vers la gauche
```

# Pmers next

Pour générer les 4 pmers next, il suffit de décaler le Kmer initiale de 2 bits vers la gauche et d'ajouter soit 0, 1, 2 puis 3 aux 2 derniers bits.
exemple : Si le kmer est ATC et l'encodage est ACTG.
Les 4 pmers next obtenus avec cette méthode sont : ATCA, ATCC, ATCT, ATCG.

Pour obtenir leur reverse complément de manière optimisé (sans appel à la fonction getCanonical donc) il faut procéder ainsi :
1°) calculer le reverse complément du kmer initiale. Dans notre exemple, la fonction reverse complément appelée sur ATC va renvoyer GATA car l'objet kmer manipulator est paramétré sur des kmers de taille k+1 (=4). Il suffit donc de décaler le résultat de 2 bits vers la droite pour obtenir le reverse complément du k-mer initiale : 
```
uint64_t RC_Kmer = m_kmerManipulator->reverseComplement(Kmer) >> 2; //contient le reverse complément du kmer en paramètre de la fonction)
```
2) A partir du reverse complément du kmer on peut obtenir ceux des pmers next. Pour cela il suffit d'ajouter le reverse complément du nucléotide qui se trouve à gauche du pmer en question à gauche de RC_Kmer. Par exemple, si on veut obtenir le RC de ATCA, on prend le reverse complément de A (qui est T) et on l'ajoute à gauche du RC du kmer. Cela va nous donner : TGAT.
Si on procède ainsi pour tous les kmers, on obtiendra : TGAT, CGAT, TGAT, GGAT. Le code correspondant est :
```
RC_PmerNext = RC_Kmer + m_RC_shifted[i]; //YX where X is the reverse complement of the kmer and Y is the reverse complement of the last nucleotide of the pmer
```
m_RC_shifted contient à chaque case l'indice i décalé de 2*(m_kmerSize-1) bits vers la gauche. Cet attribut est initialisé dans le constructeur de la façon suivante :
```
m_RC_shifted[0] = m_RC[0] << nbOfBitsToShift;
m_RC_shifted[1] = m_RC[1] << nbOfBitsToShift;
m_RC_shifted[2] = m_RC[2] << nbOfBitsToShift;
m_RC_shifted[3] = m_RC[3] << nbOfBitsToShift;
```

# Pmers previous

Pour générer les 4 pmers previous, il suffit de placer 0, 1, 2 puis 3 à gauche du kmer initiale.
Exemple : Si le kmer est ATC et l'encodage est ACTG. Les 4 pmers previous obtenus avec cette méthode sont : AATC, CATC, TATC, GATC.
Pour obtenir le premier, il faut faire ```PmerPrev = Kmer + m_nucleotides_shifted[i]``` (qui va etre égal à AATC).
Le contenu de m_nucleotides_shifted est créé dans les constructeurs. Il vaut ceci :
```
m_nucleotides_shifted[0] = 0 << nbOfBitsToShift; //avec nbOfBitsToShift = 2*(m_kmerSize-1)
m_nucleotides_shifted[1] = 1 << nbOfBitsToShift;
m_nucleotides_shifted[2] = 2 << nbOfBitsToShift;
m_nucleotides_shifted[3] = 3 << nbOfBitsToShift;
``` 
Pour obtenir leur 4 reverse complément, j'applique ce code : 
```
RC_PmerPrev = RC_Kmer_ShiftedOf2Bits + m_RC[i]; //avec RC_Kmer_ShiftedOf2Bits = RC_Kmer << 2; il contient le kmer initiale décalé de 2 bits vers la gauche
```
Quant à m_RC, il est initialisé dans les constructeurs de la façon suivante: (chaque case contient le reverse complement de i)
```
m_RC[0] = km->reverseComplementOfNucleotide(0);
m_RC[1] = km->reverseComplementOfNucleotide(1);
m_RC[2] = km->reverseComplementOfNucleotide(2);
m_RC[3] = km->reverseComplementOfNucleotide(3);
```

# Avantages de cette méthode par rapport à la version utilisant getCanonical

1) On remarque que pour une même instance de ConwayBromage certains calculs effectués dans isPresent et successors produisent toujours les mêmes résultats. On pourrait donc éviter de les re-calculer à chaque fois en faisant le calcul ***une fois** dans le constructeur et en stockant le résultat dans des attributs. Ceci permet de gagner beaucoup de temps d'exécution.
2) La version utilisant getCanonical, fait 8 appels à getCanonical. Si on analyse l'exécution de cette version avec l'outil perf on constate que getCanonical est un ***point chaud**. On peut éviter de l'utiliser à partir du reverse complément du kmer et en faisant certaines opérations de décalages de bits et des additions. Ceci permet également de gagner en rapidité.

# Comparaison des performances des deux versions

Pour tester les différences de vitesses, j'ai effectué 10 millions d'appels sur les deux versions de isPresent et successors avec différents taux de présence des k-mers. On constate que c'est globalement beaucoup plus rapide. Dans la réalité, les taux de présence vont je pense être proche de zéro, càd un gain d'environ 20% par rapport aux deux anciennes versions.

[[images/perf_murat/ComparisonOldVsNewMethods.png]]
