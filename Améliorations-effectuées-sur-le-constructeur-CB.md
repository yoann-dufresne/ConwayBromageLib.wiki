# Amélioration du constructeur de CB

Dans la première version, le constructeur construit l'objet pour le fichier ecoli_count.txt en **53 secondes** sur mon ordinateur. Divers tests ont été effectués pour l'améliorer.
La première version du constructeur est pour rappel :
```
ConwayBromage::ConwayBromage(istream& kmerFlux, KmerManipulator* km){
    m_kmerManipulator = km;
    string word;
    string line("");
    kmerFlux >> word;   //Take the first word to analyze size of one k-mer
    kmerFlux.seekg(0, ios::beg);    //Return to the beginning of the file
    int KmerSize(word.size()); //Size of k_mer, it is the 'k'
    int numberOfKmer = 0;
    while(getline(kmerFlux, line)) //Counts the number of k-mer in the file
        numberOfKmer++;
 
    kmerFlux.clear();
    kmerFlux.seekg(0, ios::beg);    //Return to the beginning of the file
    //cout << "K-MER SIZE      : " << KmerSize << endl;
    //cout << "NUMBER OF K-MER : " << numberOfKmer << endl;
    uint64_t sdvSize(pow(4,KmerSize));//1 << (2*KmerSize));//pow(4,KmerSize);   //Creation of the total length to create the sd_vector_builder
    //cout << "SD VECTOR SIZE  : " << sdvSize;
    
    sd_vector_builder builder(sdvSize, numberOfKmer);
    //slow part which consists to read kmers and store them in the builder
    while (kmerFlux >> word){
        uint64_t kmer = m_kmerManipulator->encode(word);
        if(m_kmerManipulator->getCanonical(kmer) != kmer){
            cout << "The file is not completely canonical" << endl;
            cout << "Pmer : " << m_kmerManipulator->decode(kmer) << " but canonical form is " << m_kmerManipulator->decode(m_kmerManipulator->getCanonical(kmer));
            exit(1); //EXIT_FAILURE
        }
        builder.set(kmer);
        kmerFlux >> word;
    }
    ...(initialisation du cache)
```
Une analyse sur perf révèle le constat suivant : environ 40% du temps est passé dans la fonction encode.
[[images/perf_murat/CB_old_ecoli.png]]

 Aussi (ce qui n'est pas montré), c'est que la lecture mot par mot (avec flux >> word) est très lente. Après plusieurs tentatives  d'améliorations, je suis arrivé à la version suivante du constructeur :
```
ConwayBromage::ConwayBromage(istream& kmerFlux, KmerManipulator* km){
    m_kmerManipulator = km;
    m_kmerSize = m_kmerManipulator->getSize(); //Size of k_mer, it is the 'k'

    string line("");
    int numberOfKmer = 0;
    while(getline(kmerFlux, line)) //Counts the number of k-mer in the file
        numberOfKmer++;
 
    kmerFlux.clear();
    kmerFlux.seekg(0, ios::beg);    //Return to the beginning of the file
    uint64_t one = 1;
    uint64_t sdvSize = one << (2*m_kmerSize); //pow(4, m_kmerSize);  //Creation of the total length to create the sd_vector_builder
    //cout << "K-MER SIZE      : " << KmerSize << endl;
    //cout << "NUMBER OF K-MER : " << numberOfKmer << endl;
    //cout << "SD VECTOR SIZE  : " << sdvSize;
    
    sd_vector_builder builder(sdvSize, numberOfKmer);
    while(getline(kmerFlux, line)){
        uint64_t k = m_kmerManipulator->encode(line);
        if(k >  m_kmerManipulator->reverseComplement(k)){
            cout << "The file is not completely canonical" << endl;
            exit(1);
        }
        builder.set(k);   
    }
    ...(initialisation du cache)
```

La fonction s'exécute cette fois en **13 secondes** sur l'analyse du fichier ecoli_count.txt. Soit une amélioration d'environ **80%** en temps d'exécution.

# Ce qui a été modifié
1) Désormais on ne lit plus mot par mot mais ligne par ligne avec la fonction getline. 
2) On donne le résultat de la lecture de la ligne DIRECTEMENT à la fonction encode. Comme cette fonction encode seulement les K premiers caractères, nous n'avons nullement besoin de traiter la ligne pour récupérer uniquement le kmer (avec un ligne.substr((0, K)) par exemple) ce qui permet un gain en vitesse considèrable. 
3) Les fonctions **encode** (et decode) ont été modifiées pour être plus rapide. Voici le code de l'ancienne version de encode pour les kmers en format ACTG :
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

La nouvelle version est :
```
uint64_t KmerManipulatorACTG::encode(const string &word) {
    //A = 65 : 0100 0001 (value of the caracter) <-> 0 (encoded value)
    //C = 67 : 0100 0011 <-> 1  
    //T = 84 : 0101 0100 <-> 2 
    //G = 71 : 0100 0111 <-> 3 
    static const uint64_t caracterToValue[8] = {0, 0, 0, 1, 2, 0, 0, 3}; //declared and initialized only during the first call to this method
    //some 0 values in the array are never used because (c & 0x7) will always produce one of the followind index : 1, 3, 4, or 7
    uint64_t res = 0;
    for(uint i = 0 ; i < m_size ; i++){   //We go through the sequence to encode each nucleotides
        res = (res << 2) + caracterToValue[word[i] & 0x7];    //creation of the hash for the given sequence
    }
    return res;    //return the final hash of the sequence
}
```
La nouvelle version va plus rapidement. C'est dû au fait qu'on ne fait plus de tests (if), on déduit directement la valeur associée au caractère à l'aide d'un **tableau** et de la valeur des **3 premiers bits** de chaque caractère du kmer. Aussi, on fait un passage par **référence** du string contrairement à la précédente version ce qui évite la copie. Par exemple, dans le fichier ecoli_count (un fichier de 3 Go) on va copier chaque ligne avec la précédente version ce qui n'est clairement pas optimal. En effet, si je modifie le passage par référence en passage par copie. Le temps de traitement du fichier ecoli passe de **13 secondes à 18**.

Sur l'analyse perf de la dernière version du constructeur, on constate clairement une grande diminution de la consommation de la fonction encode :
[[images/perf_murat/CB_new_ecoli.png]]