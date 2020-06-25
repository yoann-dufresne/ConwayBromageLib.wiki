# Code
Voici le code de isThisKmerHere : <br>
**Remarque** : La même méthode est utilisée dans la fonction **successors**. La seule différence est l'utilisation d'une boucle **for** dans cette dernière pour compacter le code.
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
**Remarque** : l'explication suivante est adapté à l'encodage ACGT<br>
Supposons qu'on veut obtenir les 8 p-mers canoniques générés à partir du k-mer GTT dont on veut savoir la présence/absence dans le sd_vector.
Pour ce faire, nous allons d'abord générer les 4 edges "next" et les 4 "previous", comme suit:<br>
<br>
//edges next<br>
GTTA<br>
GTTC<br>
GTTG<br>
GTTT<br>
//edges previous<br>
AGTT<br>
CGTT<br>
GGTT<br>
TGTT<br>
<br>
On remarque que les edges next est toujours composé du Kmer initiale (à gauche) suivi de soit la lettre A, C, G ou T.<br>
Au niveau du code on peut résumer ça à : <br>
nextForward = Kmer << 2 + 0; //GTTA<br>
nextForward = Kmer << 2 + 1; //GTTC<br>
nextForward = Kmer << 2 + 2; //GTTG<br>
nextForward = Kmer << 2 + 3; //GTTT<br>
Pour les edges previous, on remarque que c'est l'inverse et on peut résumer ça à :<br>
prevForward = Kmer + (0 << 2*KmerSize); //AGTT<br>
prevForward = Kmer + (1 << 2*KmerSize); //CGTT<br>
prevForward = Kmer + (2 << 2*KmerSize); //GGTT<br>
prevForward = Kmer + (3 << 2*KmerSize); //TGTT<br>
Maintenant il nous faut les reverse complements qui sont les suivants:<br>
<br>
//edges next<br>
TAAC<br>
GAAC<br>
CAAC<br>
AAAC<br>
//edges previous<br>
AACT<br>
AACG<br>
AACC<br>
AACA<br>
<br>
On remarque que pour les edges nexts, le reverse complement du edge est toujours composé du reverse complement du Kmer initial (GTT) càd AAC précédé de A, C, G ou T. De même pour les edges previous, le reverse complement du edge est toujours composé du reverse complement AAC suivi de A, C, G ou T. Pour ces reverses complements, on applique la même méthode qu'au dessus. Dans le code, le reverse complement des edges next est appelé nextRevComp tandis que le reverse complement des edges previous est appelé prevRevComp.<br>

**Pour l'encodage ACTG, il faudra appliquer la même méthode mais adapter l'ajout/décalage d'entiers en fonction des nouvelles valeurs encodées des nucléotides.**<br>


