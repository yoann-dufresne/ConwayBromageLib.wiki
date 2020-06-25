# Code
Voici le code de isThisKmerHere : <br>
**Remarque** : La même méthode est utilisé dans la fonction **successors**. La seule différence est l'utilisation d'une boucle **for** dans cette dernière.
```
bool isThisKMerHere(uint64_t Kmer, sd_vector<> const& compressedSeq, bool encodingIsACGT){
    int PmerSize = (int)(log(compressedSeq.size())/log(4));
    int KmerSize = PmerSize-1;
    uint64_t limit = compressedSeq.size() >> 2;
    if(Kmer >= limit) { //we must have nonCompressedKmer < 4^(P-1)
        cout << "The value of the kmer must be strictly inferior to 4^(P-1) i.e " << limit << endl;
        return false; 
    }  
    
    uint64_t KmerRevComp = (encodingIsACGT)?reverseComplementLexico(Kmer, KmerSize):reverseComplementGATBLibEcoli(Kmer, KmerSize);
    int numberOfBitsToShift = KmerSize << 1;
    uint64_t one = 1 << numberOfBitsToShift;
    uint64_t nextForward = Kmer << 2;
    uint64_t nextRevComp;
    
    nextRevComp = KmerRevComp + (((encodingIsACGT)?3:2) << numberOfBitsToShift);
    if(compressedSeq[(nextForward < nextRevComp)?nextForward:nextRevComp]) return true;
    
    nextForward++;
    nextRevComp = KmerRevComp + (((encodingIsACGT)?2:3) << numberOfBitsToShift);
    if(compressedSeq[(nextForward < nextRevComp)?nextForward:nextRevComp]) return true;
    
    nextForward++;
    nextRevComp = KmerRevComp + (((encodingIsACGT)?1:0) << numberOfBitsToShift);
    if(compressedSeq[(nextForward < nextRevComp)?nextForward:nextRevComp]) return true;
    
    nextForward++;
    nextRevComp = KmerRevComp + (((encodingIsACGT)?0:1) << numberOfBitsToShift);
    if(compressedSeq[(nextForward < nextRevComp)?nextForward:nextRevComp]) return true;
    
    uint64_t prevForward = Kmer;
    uint64_t prevRevComp = KmerRevComp << 2; //AAC -> AACA
    
    prevRevComp = KmerRevComp + ((encodingIsACGT)?3:2);
    if(compressedSeq[(prevForward < prevRevComp)?prevForward:prevRevComp]) return true;
    
    prevForward += one;
    prevRevComp = KmerRevComp + ((encodingIsACGT)?2:3);
    if(compressedSeq[(prevForward < prevRevComp)?prevForward:prevRevComp]) return true;
    
    prevForward += one;
    prevRevComp = KmerRevComp + ((encodingIsACGT)?1:0);
    if(compressedSeq[(prevForward < prevRevComp)?prevForward:prevRevComp]) return true;
    
    prevForward += one;
    prevRevComp = KmerRevComp + ((encodingIsACGT)?0:1);
    if(compressedSeq[(prevForward < prevRevComp)?prevForward:prevRevComp]) return true;
    
    return false;
}
```
# Explication de la méthode
Supposons qu'on veut obtenir les 8 p-mers canoniques générés à partir du k-mer GTT dont on veut savoir la présence/absence dans le sd_vector.
Pour ce faire, nous allons d'abord générer les 4 edges "next" et les 4 "previous", comme suit:
//edges next
GTTA
GTTC
GTTG
GTTT
//edges previous
AGTT
CGTT
GGTT
TGTT
On remarque que les edges next est toujours composé du Kmer initiale (à gauche) suivi de soit la lettre A, C, G ou T.
Au niveau du code on peut résumer ça à : 
nextForward = Kmer << 2 + 0; //GTTA
nextForward = Kmer << 2 + 1; //GTTC
nextForward = Kmer << 2 + 2; //GTTG
nextForward = Kmer << 2 + 3; //GTTT
Pour les edges previous, on remarque que c'est l'inverse et on peut résumer ça à :
prevForward = Kmer + (0 << 2*KmerSize); //AGTT
prevForward = Kmer + (0 << 2*KmerSize); //AGTT
