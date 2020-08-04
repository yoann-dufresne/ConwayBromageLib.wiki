# Prise en main de Jellyfish et Blight
## But
Le but est de comparer _Jellyfish_ et _Blight_ avec _ConwayBromageLib_.<br>
Il y a 4 facteurs de comparaisons : <br>
_Le temps de création des index_<br>
_La taille de la structure une fois qu'elle est crée_<br>
_Les pics de RAM observés durant la construction_<br>
_Le temps de requête de contains pour des k-mers aléatoires_ (c'est déjà ce qu'on a fait pour les tests de performances)<br>
_Le temps de requête de contains pour des k-mers génomiques_ (qui se suivent)<br>
## Différences notables
### les .fasta
_Jellyfish_ et _Blight_ utilisent en entrée des _.fasta_, alors que _ConwayBromageLib_ prend des _.txt_<br>
Il va donc falloir se servir de _dsk_ pour transformer le _.fasta_ en _.txt_. Cela va permettre de faire les tests sur les mêmes données, mais pas au même format.
## Le temps de création des index
### ConwayBromageLib
On peut faire comme pour les tests de performances :<br>
```
ifstream f("./file.txt", ios::in);
KmerManipulatorACTG k(31);
high_resolution_clock::time_point beg = high_resolution_clock::now();   //time measurement starting
ConwayBromage cb(f, &k); //index construction
high_resolution_clock::time_point en = high_resolution_clock::now();    //time measurement ending
auto durationmicro = duration_cast<microseconds>( en - beg ).count();   //Calculation of time in microseconds
cout << "Time of work : " << durationmicro << " microseconds " << endl;
```
### Jellyfish
Jellyfish est un outil similaire à BLight. Il qui permet de compter les k-mers (càd qu'il ecrit dans un fichier tous les k-mers existants pour une taille fixé avec leur nombre d'apparition) et donne la possibilité de vérifier la présence/absence d'un k-mer dans les données.
Il prend en entrée des fichiers fasta contenant des séquences ADN. Il produit en sortie un fichier binaire (.jf) qui contient les k-mers et leur nombre d'apparition. Pour compter les k-mers avec _Jellyfish_ :<br>
```
jellyfish count -m 31 -s 100M -t 10 -C reads.fasta -o mer_counts.jf
```
Il va compter tous les 31-mers (-m 31) canoniques (-C), en utilisant un hash avec 100 millions d'éléments (-s 100M) et 10 threads (-t 10), du fichier reads.fasta. La sortie sera le fichier binaire "mer_counts.jf". Ce fichier peut-être convertit en un fichier compréhensible par un être humain avec la commande "jellyfish dump"
```
jellyfish dump mer_counts.jf > mer_counts_dumps.fa

mer_counts_dump.fa contiendra par exemple :
>18
AAAAAAA
>8
ACACGGA
>3
ACATAGC
...
```

On utilise un _.fasta_. (Pour moi c'est indexé à partir du moment où on peut commencer à faire des opérations dessus).<br>
**-m** c'est pour la taille des _k-mers_ (le _k_)<br>
**-s** c'est le hachage, je crois que ça représente le nombre d'éléments que doit contenir la sortie de ``jellyfish count`` (le _mer_count.jf_)<br>
**-t** le nombre de _threads_ qui vont travailler<br>
**-C** si on veut la version canonique ou non<br>
Je n'ai pas vu de commande pour connaître le temps d'éxécution, je crois qu'il va falloir se servir de ``time`` : 
```
time jellyfish count -m 31 -s 100M -t 10 -C .file.fasta
```
### Blight
Pour indexer les données avec _Blight_ :<br>
```
./bench_blight -g file.fasta 
```
Les 3 options principaux sont :

-g <graph.fasta> : le graphe de de bruijn à indexer. Il est encodé dans un fichier en format fasta. Il est recommandé d'utiliser BCALM2(https://github.com/GATB/bcalm) pour construire un tel graphe depuis une liste de séquences.

-q <query_sequences.fasta> : liste de k-mers dont on aimerait savoir la présence/absence dans le graphe. Fichier sous format fasta aussi.

-k <nombre> : taille de k-mer utilisé pour le graphe, par défaut à 31.<br>

Il y a d'autres options plus tournées vers la performances, je ne sais pas si on en aura vraiment besoin.<br>
La commande donne des infos, dont le temps nécessaire pour créer l'index :<br>
```
Kmer in graph: 54,785
Super Kmer in graph: 6,276
Average size of Super Kmer: 8
Total size of the partitionned graph: 243,072
Largest MPHF: 324
Largest Bucket: 1,044
Size of the partitionned graph (MBytes): 0
Total Positions size (MBytes): 0
Size of the partitionned graph (bit per kmer): 8.87341
Total Positions size (bit per kmer): 3.02183
TOTAL Bits per kmer (without bbhash): 11.8952
TOTAL Bits per kmer (with bbhash): 15.8952
TOTAL Size estimated (MBytes): 0.10381
Indexes created: 0.590693 seconds.
The whole indexing took me 0.745792 seconds.
I am glad you are here with me. Here at the end of all things.
```
## La taille de la structure
### ConwayBromage
Il faudra utiliser mprof :<br>
```
mprof run ./myprog
mprof plot
```
La fonction de SDSL **size_in_mega_bytes()** appliqué sur **m_sequence** retourne des résultats différents de la réalité. J'ai testé sur htop et la consommation mémoire indiqué sur htop était plus proche de celle renvoyé par mprof.
### Jellyfish
On peut voir de combien de mémoire on va voir besoin avec la commande ``mem``. On peut penser que l'index stocké occupera approximativement cette espace.
```
jellyfish mem count -m 31 -s 100M -t 10 -C .file.fasta
```
Je ne crois pas qu'il indique explicitement si c'est en bytes, en MB, en GB...
### Blight
On peut lire la taille estimée juste avec l'appel à _./bench_blight_ (voir en haut)

## Les pics de RAM
### Tous
Je pense que le seul moyen de voir s'il y a des pics de RAM est d'appeler _mprof_ sur les 3 séparément, puis de comparer. Le seul moyen de voir le pic va être de tracer un graphe.

## Requête sur _contains_ pour des k-mers aléatoires
### ConwayBromageLib
On a déjà générer des k-mers aléatoires pour les tests de performances. Il faudra juste tirer le pourcentage de présence de manière aléatoire.
### Jellyfish
On peut chercher la présence d'un k-mer avec ``query``. En fait, il va compter le nombre d'apparition du k-mer, don si c'est supérieur à 0, c'est que le k-mer est présent, sinon non. Je ne crois pas que _Jellyfish possède d'autres moyen de trouver un k-mer_.
```
jellyfish query mer_counts.jf AACGTTG //we look for AACGTTG presence

La commande va retourner par exemple : AACGTTG 19
```
**==========================================================================**<br>
**==========================================================================**<br>
**Mise à jour : **<br>
```
elements_we_look_for.fastq : 
>my_one_fasta1
ACGTTCGA
>my_one_fasta2
CCCCCCCC
>my_one_fasta3
CGTTCGAG
```
et
```
sequence.fastq : 
>my_query_fasta
ACGTTCGAG
>my_query_fasta2
TTTTTTTTC
```
Rechercher les éléments avec _Jellyfish_ :
```
jellyfish count -m 8 -s 100M -t 10 -C sequence.fastq 
jellyfish query mer_counts.jf -s elements_we_look_for.fastq
```
**==========================================================================**<br>
**==========================================================================**
_Blight_
Je crois qu'on peut chercher dans les éléments du **-g** les éléments du **-q**, mais c'est vraiment pas sûr.<br>
Ca aurait la forme suivant : 
```
./bench_blight -g ./searching_file.fasta -q ./elements_we_look_for_file.fasta 
```
**==========================================================================**<br>
**==========================================================================**<br>
**Mise à jour : **<br>
Par exemple : 
```
elements_we_look_for.fastq : 
>my_one_fasta1
ACGTTCGA
>my_one_fasta2
CCCCCCCC
>my_one_fasta3
CGTTCGAG
```
et
```
sequence.fastq : 
>my_query_fasta
ACGTTCGAG
>my_query_fasta2
TTTTTTTTC
```
Rechercher les éléments avec _Blight_ : 
```
./bench_blight -g ../sequence.fastq -q ../elements_we_look_for.fastq -k 8 -m 5
```
**==========================================================================**<br>
**==========================================================================**
## Requête sur _contrains_ pour des k-mers génomiques
Il va falloir faire comme pour les tests de perf, sauf que cette fois les k-mers doivent se suivrent. Par exemple, si je veux une liste de 4-mers : 
```
ACGT
CGTT
GTTC
TTCA
...
```
Et on utilise la même méthode de rechercher que dans la section précédente.

