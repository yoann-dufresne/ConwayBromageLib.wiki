# But de l'étude

Le but de l'étude est d'analyser les performances de successors afin de trouver les points critiques de cette fonction dans le but de l'optimiser. Pour cela, on va effectuer un test sur un sd_vector rempli à 10% de p-mers canoniques. Pour le remplir, on met tout simplement à 1 les 10% premiers p-mers canoniques. Les p-mers sont de taille 11 et sont en encodage ACTG. On a choisi cette taille car elle permet d'effectuer 4^10 appels à la fonction successors soit environ 1 million. Ce qui est un nombre convenable et qui plus est ne prend pas trop de temps à être testé.

Une fois cela réalisé, on effectue donc 4^10 appels à la fonction successors.

Voici le code correspondant : 
```
int main(){

    //variables
    int PmerSize = 11;
    KmerManipulatorACTG km(PmerSize);
    int probabilityForSDV = 10;

    //construction of the sd_vector
    auto result = buildSDVWithXPercentOfPresence(pow(4, PmerSize), PmerSize, probabilityForSDV, &km);
    sd_vector<> sdv = get<0>(result);

    //construction of the ConwayBromage
    ConwayBromage cb(sdv, &km);    
    
    //test
    uint64_t limit = pow(4, PmerSize-1);
    cout << "Kmer Limit Value : " << limit << endl;
    auto b = std::chrono::high_resolution_clock::now();
    for(int i = 0; i < limit; i++){
        cb.successors(i);
    }
    auto e = std::chrono::high_resolution_clock::now();
    std::chrono::duration<double> elapsed = e - b;
    cout << "Time (ms): " << elapsed.count() << endl;
    
    return 0;
}
```

# Analyse de successors avec perf

En analysant ce code avec l'outil perf, la fenêtre suivante s'affiche :
les trois colonnes qui nous intéressent sont children, self, et symbol.
- Symbol indique le nom de la fonction.
- Self indique le pourcentage de temps passé dans une certaine fonction X, ce pourcentage est par rapport au temps d’exécution total du programme.
- Children indique le pourcentage de temps passé dans la fonction ET dans les sous-fonctions (qu'appellent notre fonction X) par rapport au temps d’exécution total du programme. La valeur dans children est donc toujours >= self.

[[images/perf_murat/test_perf_image1.png]]
[[images/perf_murat/test_perf_image2.png]]

On observe que la partie "self" du code de successors (partie qui n'appellent aucune fonction donc) occuppent 19.40% du temps d'exécution total du programme. Ceci est assez élevé et on peut essayer de réduire ce temps.

On remarque également que 42.70% du temps (une gros pourcentage donc) est passé dans la fonction select_support ce qui correspond à la fonction appelé lorsqu'on essaye 
d'accéder à un certain élément d'indice i dans le sd_vector. Il faudra donc principalement s'attarder de trouver une façon pour réduire ce temps.

De plus, on remarque, une dernière chose qui est que la fonction getCanonical occupe 8.25%, c'est assez petit mais non négligeable et sera donc un point sur lequel il faudra qu'on s'attarde aussi.

Avant de réfléchir à comment améliorer ces temps, il faut d'abord rappeler le fonctionnement de la fonction successors. (cf. partie suivante)

# Fonctionnement de successors

Voici, d'abord, le code de cette fonction :

```
uint8_t ConwayBromage::successors(uint64_t Kmer) const{
	//PARTIE1
    uint8_t res = 0;
    int KmerSize = m_kmerSize-1;
    uint64_t limit = m_sequence.size() >> 2;
    if(Kmer >= limit) { //we must have nonCompressedKmer < 4^(P-1)
        cout << "The value of the kmer must be strictly inferior to 4^(P-1) i.e " << limit << endl;
        return res; //empty
    }
    //we build the eight possible successors   

    //PÄRTIE2 
    //4 next pmers
    uint64_t Pmer = Kmer << 2; //<-> XA where X is the Kmer
    for(int i = 0; i < 4; i++){
        if(m_sequence[m_kmerManipulator->getCanonical(Pmer)]){ //if the pmer is present 
            //if compressedSeq.size() = 256 (P=4) then compressedSeq.size() >> 2 = 64 ==> AACA%64 ==> ACA (i_next_kmer)
            string PmerStr = m_kmerManipulator->decode(Pmer);
            char lastLetter = PmerStr[PmerStr.size()-1];
            //we set the concerned bit to 1
            if(lastLetter == 'A') 
                res = res ^ 128; 
            else if(lastLetter == 'C')      
                res = res ^ 64;
            else if(lastLetter == 'G') 
                res = res ^ 32;
            else if(lastLetter == 'T')
                res = res ^ 16;
        }
        Pmer++; //equals to XA then XC then XG then XT
    }

    //PARTIE3
    //4 predecessors
    int numberOfBitsToShift = KmerSize << 1;
    for(int i = 0; i < 4; i++){
        Pmer = Kmer + (i << numberOfBitsToShift); //equals to AX then CX then GX then TX where X is the Kmer
        if(m_sequence[m_kmerManipulator->getCanonical(Pmer)]){
            string PmerStr = m_kmerManipulator->decode(Pmer);
            char lastLetter = PmerStr[0];
            //we set the concerned bit to 1
            if(lastLetter == 'A')
                res = res ^ 8;
            else if(lastLetter == 'C')      
                res = res ^ 4;
            else if(lastLetter == 'G')
                res = res ^ 2;
            else if(lastLetter == 'T')
                res = res ^ 1;
            
        }
    }
    return res;
}
```

La fonction est divisé en 3 parties :
- Partie 1 : ici on teste si l'entrée de l'utilisateur est correcte
- Partie 2 : ici on génère les 8 pmers "next" canoniques et on teste s'ils existent dans le sd_vector. 
			 Si c'est bien le cas, on va effectuer des opérations pour stocker l'information dans un uint8_t (variable retourné par la fonction).
- Partie 3 : Même partie que la 2, mais ici on va générer des pmers "previous".

# Hypothèses d'améliorations

1) On remarque que dans la partie 1, on effectue tout le temps le calcul de la limit qui est :
uint64_t limit = m_sequence.size() >> 2; Le résultat de ce calcul est toujours le même
 fois que l'objet ConwayBromage est construit.
Pour éviter ce calcul, on peut donc stocker ce résultat dans un attribut lors de la creation de l'objet et faire appel à celui-ci.
Résultat : En faisant ceci, on observe une diminution de la valeur de self de la fonction successors de 1.16% ce qui est très appréciable pour une si petite modification.
Voir image ci-dessous : 
[[images/perf_murat/test_perf_image3_hypothese_limit.png]]

2) Dans la partie 2 et la partie 3, on effectue des accès à des cases de certain indice dans le sd_vector. POur la partie 2 les indices sont toujours [i, i+1, i+2, i+3]
De même pour la partie 3, c'est [j, j+(1\*2^K), j+(2\*2^K), j+(3\*2^K)]. Avec i!=j et K = taille du Kmer (Pas Pmer).
On pourrait se demander s'il n'existe pas une méthode dans la librairie sdsl qui permet de regarder en une seule fois dans une plage d'indice.
Après recherche, dans le fichier sd_vector.hpp, il existe bien une tel fonction :
```
 //! Get the integer value of the binary string of length len starting at position idx.
/*! \param idx Starting index of the binary representation of the integer.
 *  \param len Length of the binary representation of the integer. Default value is 64.
 *  \returns The integer value of the binary string of length len starting at position idx.
 *
 *  \pre idx+len-1 in [0..size()-1]
 *  \pre len in [1..64]
 */
uint64_t get_int(size_type idx, const uint8_t len=64) const
{
    uint64_t i = idx+len-1;
    uint64_t high_val = (i >> (m_wl));
    uint64_t sel_high = m_high_0_select(high_val + 1);
    uint64_t rank_low = sel_high - high_val;
    if (0 == rank_low)
        return 0;
    size_type val_low = i & bits::lo_set[ m_wl ]; // extract the low m_wl = log n -log m bits
    --sel_high; --rank_low;
    while (m_high[sel_high] and m_low[rank_low] > val_low) {
        if (sel_high > 0) {
            --sel_high; --rank_low;
        } else
            return 0;
    }
    uint64_t res = 0;
    while (true) {
        while (!m_high[sel_high]) {
            if (sel_high > 0 and(high_val << m_wl) >=idx) {
                --sel_high; --high_val;
            } else {
                return res;
            }
        }
        while (m_high[sel_high]) {
            uint64_t val = (high_val << m_wl) + m_low[rank_low];
            if (val >= idx) {
                res |= 1ULL<<(val-idx);
            } else {
                return res;
            }
            if (sel_high > 0) {
                --sel_high; --rank_low;
            } else {
                return res;
            }
        }
    }
}
```
Par exemple : 
```
sd_vector<> a = bit_vector{0, 1, 0, 0, 1};
uint64_t value = a.get_int(1, 4);
cout << value << endl; //affiche 9
```
On va tester la fonction sucessors qui utilisent cette fonction pour voir les éventuels améliorations.
On va tester sur un sd_vector entièrement rempli de 0 (pour voir uniquement les différences aux niveaux de l'utilisation des deux versions).
Le test consiste à effectuer 4^15 appels à la fonction successors.
Résultat : avec la version actuelle on effectue le test suivant en 127.68 secondes :
```
	int PmerSize = 16;
    KmerManipulatorACTG km(PmerSize);
    int probabilityForSDV = 10;

    //construction of the sd_vector
    sd_vector<> sdv = bit_vector(pow(4, PmerSize), 0);

    //construction of the ConwayBromage
    ConwayBromage cb(sdv, &km);
    cout << "Construction finished." << endl;

    uint64_t limit = pow(4, PmerSize-1);
    cout << "Kmer Limit Value : " << limit << endl;
    auto b = std::chrono::high_resolution_clock::now();
    for(int i = 0; i < limit; i++){
        cb.successors(i);
    }
    auto e = std::chrono::high_resolution_clock::now();
    std::chrono::duration<double> elapsed = e - b;
    cout << "Time (ms): " << elapsed.count() << endl;
```
Avec la nouvelle version en 135 secondes. Malheureusement c'est plus lent. Voici le code (j'ai appliqué seulement sur les edges next cette méthode. si on applique aussi
sur les edges previous ça devrait encore plus ralentir donc malheureusement on va devoir éviter cette fonction) :
```
uint8_t ConwayBromage::successors(uint64_t Kmer) const{
    uint8_t res = 0;
    int KmerSize = m_kmerSize-1;
    //uint64_t limit = m_sequence.size() >> 2;
    if(Kmer > m_limit) { //we must have nonCompressedKmer < 4^(P-1)
        cout << "The value of the kmer must be equal or inferior to 4^(P-1) i.e " << m_limit << endl;
        return res; //empty
    }
    //we build the eight possible successors    
    //4 next pmers
    uint64_t Pmer = Kmer << 2; //<-> XA where X is the Kmer
    uint64_t binary = m_sequence.get_int(Pmer, 4);
    uint64_t canonical;
    int take = 1;
    for(int i = 0; i < 4; i++){
        canonical = m_kmerManipulator->getCanonical(Pmer);
        //if reverse complement is canonical
        if(Pmer != canonical){
            if(m_sequence[canonical]){
                //if compressedSeq.size() = 256 (P=4) then compressedSeq.size() >> 2 = 64 ==> AACA%64 ==> ACA (i_next_kmer)
                string PmerStr = m_kmerManipulator->decode(Pmer);
                char lastLetter = PmerStr[PmerStr.size()-1];
                //we set the concerned bit to 1
                if(lastLetter == 'A') 
                    res = res ^ 128; 
                else if(lastLetter == 'C')      
                    res = res ^ 64;
                else if(lastLetter == 'G') 
                    res = res ^ 32;
                else if(lastLetter == 'T')
                    res = res ^ 16;
            }
        } else if(binary & take){
            string PmerStr = m_kmerManipulator->decode(Pmer);
            char lastLetter = PmerStr[PmerStr.size()-1];
            //we set the concerned bit to 1
            if(lastLetter == 'A') 
                res = res ^ 128; 
            else if(lastLetter == 'C')      
                res = res ^ 64;
            else if(lastLetter == 'G') 
                res = res ^ 32;
            else if(lastLetter == 'T')
                res = res ^ 16;
        }
        take = take << 1;
        Pmer++; //equals to XA then XC then XG then XT
    }
    //4 predecessors
    int numberOfBitsToShift = KmerSize << 1;
    for(int i = 0; i < 4; i++){
        Pmer = Kmer + (i << numberOfBitsToShift); //equals to AX then CX then GX then TX where X is the Kmer
        if(m_sequence[m_kmerManipulator->getCanonical(Pmer)]){
            string PmerStr = m_kmerManipulator->decode(Pmer);
            char lastLetter = PmerStr[0];
            //we set the concerned bit to 1
            if(lastLetter == 'A')
                res = res ^ 8;
            else if(lastLetter == 'C')      
                res = res ^ 4;
            else if(lastLetter == 'G')
                res = res ^ 2;
            else if(lastLetter == 'T')
                res = res ^ 1;
            
        }
    }
    return res;
}
```

## Parallélisation avec la librairie open mp

On a pensé que la fonction serait plus rapide si on parallélise les taches à l'intérieur. Sur mon PC, le nombre de thread optimal est 2.
Voici le code obtenu en parallélisant : 
```
uint8_t ConwayBromage::successors(uint64_t Kmer) const{
    uint8_t res = 0;
    if(Kmer > m_limit) { //we must have nonCompressedKmer < 4^(P-1)
        cout << "The value of the kmer must be equal or inferior to 4^(P-1) i.e " << m_limit << endl;
        return res; //empty
    }
    omp_set_dynamic(0); //evite que ompc change de lui-meme le nb de thread au cours du temps
    //we build the eight possible successors    
    //4 next pmers
    uint64_t Pmer = Kmer << 2; //<-> XA where X is the Kmer
    uint64_t next[4] = {Pmer, Pmer+1, Pmer+2, Pmer+3};//equals to XA then XC then XG then XT

    int numberOfBitsToShift = (m_kmerSize-1) << 1;
    uint64_t predecessors[4] = {Kmer, Kmer + (1 << numberOfBitsToShift), Kmer + (2 << numberOfBitsToShift), Kmer + (3 << numberOfBitsToShift)};
    //La directive parallel for est un raccourci pour une région parallel qui contient une seule directive for.
    int ones[8] = {0, 0, 0, 0, 0, 0, 0, 0};
    int i = 0;
    #pragma omp parallel for num_threads(2) private(i)
    for(i = 0; i < 4; i++){
        //cout << "nb de threads : " << omp_get_num_threads() << endl; 
        //omp_get_num_threads routine returns the number of threads in the team executing the parallel
        // region to which the routine region binds. If called from the sequential part of a program, this routine returns 1.
        if(m_sequence[m_kmerManipulator->getCanonical(next[i])]){ //if the pmer is present 
            //if compressedSeq.size() = 256 (P=4) then compressedSeq.size() >> 2 = 64 ==> AACA%64 ==> ACA (i_next_kmer)
            string PmerStr = m_kmerManipulator->decode(next[i]);
            char lastLetter = PmerStr[PmerStr.size()-1];
            //we set the concerned bit to 1
            if(lastLetter == 'A') 
                ones[0] = 1;
            else if(lastLetter == 'C')      
                ones[1] = 1;
            else if(lastLetter == 'G') 
                ones[2] = 1;
            else if(lastLetter == 'T')
                ones[3] = 1;
        }
        if(m_sequence[m_kmerManipulator->getCanonical(predecessors[i])]){
            string PmerStr = m_kmerManipulator->decode(predecessors[i]);
            char lastLetter = PmerStr[0];
            //we set the concerned bit to 1
            if(lastLetter == 'A')
                ones[4] = 1;
            else if(lastLetter == 'C')      
                ones[5] = 1;
            else if(lastLetter == 'G')
                ones[6] = 1;
            else if(lastLetter == 'T')
                ones[7] = 1;
        }
    }
    uint8_t take = 1;
    for(int i = 7; i >= 0; i--){
        if(ones[i]) 
            res = res ^ take;
        take = take << 1;
    }
    return res;
}
``` 
 Pour tester ce code, j'ai utilisé le code ci-dessous. Je fais 4^11 appels à la fonction successors sur un sd_vector de taille 4^12 entièrement vide.

 ```
    //test
	int PmerSize = 12;
    KmerManipulatorACTG km(PmerSize);
    int probabilityForSDV = 10;

    //construction of the sd_vector
    sd_vector<> sdv = bit_vector(pow(4, PmerSize), 0);

    //construction of the ConwayBromage
    ConwayBromage cb(sdv, &km);
    cout << "Construction finished." << endl;

    uint64_t limit = pow(4, PmerSize-1);
    cout << "Kmer Limit Value : " << limit << endl;
    auto b = std::chrono::high_resolution_clock::now();
    for(int i = 0; i < limit; i++){
        cb.successors(i);
    }
    auto e = std::chrono::high_resolution_clock::now();
    std::chrono::duration<double> elapsed = e - b;
    cout << "Time get_int (ms): " << elapsed.count() << endl;

 ```

 **Résultat** : le code avec la version qui utilise openMP exécute ce test en 6.5 secondes tandis que le même code sans parallélisation l'exécute en 0.5 secondes. 
**Conclusion**: Il faudra éviter l'utilisation des threads.
 C'est beaucoup plus lent. On pense que c'est le temps pour mettre en place les threads qui est long.
 Voici l'analyse perf associé avec threads:
 [[images/perf_murat/avec_thread.png]]
<br>
On constate que beaucoup de temps est alloué pour la gestion des threads.
 <br><br>Et sans threads :<br>
 [[images/perf_murat/sans_thread.png]]