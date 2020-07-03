# Analyse du temps d'exécution
## Explication du test

Le test consiste à appeler la fonction successors sur une liste de 10 millions de k-mers de taille 10. Ce test sera répété 9 fois : une première fois sur une liste avec 10% de k-mers présent, une seconde fois avec 20% de présent, ..., et une dernière fois avec 90% de présence.
Le sd_vector sur lequel on teste est à un sd_vector de taille (4^P) avec P=11. Il est rempli à 10% avec que des k-mers canoniques selon l'encodage approprié.
Ce test a été réalisé deux fois, une fois avec l'encodage ACGT et une deuxième fois avec ACTG, dans le but d'observer s'il y a une différence.

**Remarque** : Pour remplir le sd_vector à 10% on met à 1 les 10% premiers p-mers canoniques.

## Explication de la méthode

1) Avec la fonction buildSDVWithXPercentOfPresence, on génère un sd_vector de taille 4^P avec 10% de k-mers canoniques. On retourne ce sd_vector ainsi qu'un vector\<int\> qui contient 2 fois le nombre de pmers existant. Si par exemple, on a le p-mer AAAAAAAAAAC dans le sd_vector alors on va ajouter les deux k-mers suivants dans le vector\<int\> : AAAAAAAAAA, AAAAAAAAAC. <br>

2) Ensuite, avec la fonction generateTestList, on va générer un vector<int> de k-mers avec la taille et le pourcentage d'existence souhaité.
Pour faire cela, on utilise la classe uniform_int_distribution\<uint64_t\> qui permet de générer de très grande nombre. Plus précisément, on génère un nombre compris **entre 0 et allExistingKmers.size() * 100.0/percent** où **allExistingKmers** est le vector\<int\> générée par la fonction buildSDVWithXPercentOfPresence et **percent** est le pourcentage d'existence (exemple 10 pour 10%). Si le nombre généré est inférieur à la taille de allExistingKmers alors on prend l'élément à l'intérieur à cet indice sinon on génère un k-mer de taille 10 de manière aléatoire qui n'existe pas dans le sd_vector. <br>

3) Une fois cette liste de k-mers générée, on va lancer des appels de la fonction successors sur chacun des éléments. Ces derniers sont donc à chaque fois au nombre de 10 millions et représentant des k-mers de taille 10.

## Analyse

Voici le graphique obtenu en procédant ainsi :<br>

[[images/figureOfSuccessorsFunction.png]]

Dans un premier temps, on constate que quelque soit l'encodage, le temps d'exécution augmente linéairement en fonction du pourcentage de présence. Ceci est cohérent avec nos attentes car, d'après le code de la fonction successors, si un k-mer est présent on va effectuer des instructions pour stocker l'information dans un uint8_t (cf.extrait du code ci-dessous) et s'il n'est pas présent on fait rien. Donc logiquement, plus le pourcentage de présence est élevé plus on s'attend à effectuer ces instructions et donc plus le temps d'exécution augmente.

Dans un second temps, on remarque que la courbe avec l'encodage ACGT (en rouge) et celle avec l'encodage ACTG (en bleu) se superpose quasi-parfaitement. Ceci est très bon signe car cela signifie que la définition de l'encodage n'entre pas en compte dans le temps d'exécution. Ce qui est une chose souhaitée.

Extrait du code de successors :
```
uint64_t Pmer = Kmer << 2; //<-> XA where X is the Kmer
    for(int i = 0; i < 4; i++){
        if(m_sequence[m_kmerManipulator->getCanonical(Pmer)]){ //if the pmer is present 
            uint64_t successorKmer = Pmer%limit; //get the last KmerSize caracters
            nextSuccessors.push_back(successorKmer);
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
```
# Analyse de la consommation mémoire

## Méthode

Pour analyser la mémoire, on procède de la même manière. On utilise les commandes suivantes pour tracer la consommation mémoire du programme : <br>
- commande de compilation 
- mprof run ./executable
- mplot --flame

Les résultats obtenus nous font penser que le logiciel n'est pas adapté à notre étude car on pense que les résultats **sont faux** :
On pense cela car lorsqu'on transforme le fichier ecoli_count.txt en un objet sd_vector, on obtient le graphique suivant :
[[images/memory_figure_successors/ecoli_count_only_with_flame.png]]

**On constate que le maximum est aux alentours de 240 MiB (=251,658 MB) alors que la fonction sdsl::size_in_mega_bytes() appliqué sur le sd_vector nous renvoie 440 MB. Il y'a quasiment un rapport de deux entre la réalité et les données renvoyés par mprof.**
**EDIT: après vérification avec la commande linux htop il semble que mprof soit plus proche de la réalité que la fonction size_in_mega_byte**

Dans les deux parties suivantes vous trouverez les tests de consommations mémoire appliqué sur la fonction successors. <br>

On remarque, on observe à chaque fois une montée à 40 MiB. C'est la taille que prend le vector<int> de 10 millions d'éléments. La taille occupée par le sd_vector est de 0.3 MB d'après la fonction sdsl::size_in_mega_bytes(). Après cette montée, on effectue les appels à la fonction successors. On constate qu'il n'y a pas de variations (visible en tout cas) ce qui prouve que **la fonction successors ne consomme que très peu de mémoire**. Ceci était attendu car on stocke de très petites données dans cette fonction.

## Appels à successors en encodage ACGT

[[images/memory_figure_successors/successors_ACGT_10million_10percent.png]]
[[images/memory_figure_successors/successors_ACGT_10million_20percent.png]]
[[images/memory_figure_successors/successors_ACGT_10million_30percent.png]]
[[images/memory_figure_successors/successors_ACGT_10million_40percent.png]]
[[images/memory_figure_successors/successors_ACGT_10million_50percent.png]]
[[images/memory_figure_successors/successors_ACGT_10million_60percent.png]]
[[images/memory_figure_successors/successors_ACGT_10million_70percent.png]]
[[images/memory_figure_successors/successors_ACGT_10million_80percent.png]]
[[images/memory_figure_successors/successors_ACGT_10million_90percent.png]]
[[images/memory_figure_successors/successors_ACGT_10million_100percent.png]]

## Appels à successors en encodage ACTG

[[images/memory_figure_successors/successors_ACTG_10million_10percent.png]]
[[images/memory_figure_successors/successors_ACTG_10million_20percent.png]]
[[images/memory_figure_successors/successors_ACTG_10million_30percent.png]]
[[images/memory_figure_successors/successors_ACTG_10million_40percent.png]]
[[images/memory_figure_successors/successors_ACTG_10million_50percent.png]]
[[images/memory_figure_successors/successors_ACTG_10million_60percent.png]]
[[images/memory_figure_successors/successors_ACTG_10million_70percent.png]]
[[images/memory_figure_successors/successors_ACTG_10million_80percent.png]]
[[images/memory_figure_successors/successors_ACTG_10million_90percent.png]]
[[images/memory_figure_successors/successors_ACTG_10million_100percent.png]]