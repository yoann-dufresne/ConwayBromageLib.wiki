# Description collaborative de l'article de Conway et Bromage
## Abstract
L'article vise à présenter moyen de construire un graphe de De Bruijn de manière optimale, avec une consommation de mémoire efficace et une complexité minimum.
## Introduction
Il y a 2 méthodes pour l'assemblage des données : Overlap layout consensus model et de Bruijn graph model.
L'article parle du De Bruijn uniquement. 
Le modèle est populaire sur les séquences plus courtes, qui sont produites par les dernières technologies (surement plus efficace ?)
Le modèle de De Bruijn est plus efficace que le Overlap sur les petites séquences.
Il y a quand même des problèmes de consommation d'espace mémoire. 
Ce modèle permet un access efficace aux données ainsi qu'aux opérations sur le graphe.
Elles sont effectuées à temps constant, au pire de complexité logarithmique.
## Background
Les graphes de De Bruijn sont des graphes orientés.
Les k-mers représentent les noeuds (nodes)
Les p-mers représentent les arrêtes (edges)
Un node aura au plus 4 edges sortants (A, T, C ou G)
Plus un edge apparaît rarement, plus il est probable que ce soit une anomalie ou une erreur.
Les nodes sont définis par 2 ensembles : un ensemble de node vers lesquels sont dirigés les edges et un autre ensemble depuis lesquels les edges partent.
Le complément de Watson-Crick : A est lié à T, C est lié à G et on peut les interchanger.
**Il y a 2 façons de lire une séquence en terme de direction. Cette lecture se fait de manière aléatoire. On peut lire de manière classique ou en reverse (Watson-Crick).
Les 2 lectures doivent ensuite être combinées. Dans l'article, elles seront juste stockées séparément.**
Le graphe de De Bruijn est à la fois Eulérien et Hamiltonien.
Il est recommandé de représenter les nodes avec des struct, par exemple : 
struct kmer{
    int s; //chaine s : 64 bits
    struct* kmer1;    //64 bits
    int count_kmer1; //32 bits
    struct* kmer2;   //64 bits
    int count_kmer2;  //32 bits
    struct* kmer3;    //64 bits
    int count_kmer3;  //32 bits
    struct* kmer4;    //64 bits
    int count_kmer4;  //32 bits
}
Le nombre de faux edge est proportionnel au nombre de séquence et le nombre de vrai edge est proportionnel à la taille du génome.
Il faut faire attention au nombre de séquence lues en fonction de la taille, sinon il y a un risque très élevé de faux edge (figure 2)
On observe que beaucoup de place est dédiée au stockage des pointeurs et l'article s'interroge sur le fait de pouvoir les retirer.
Par exemple, les programmes velvet et ABySS les suppriment ce qui permet d'optimiser de l'espace.
## Approach
**L'article s'intéresse au nombre de bit réellement nécessaire au fonctionnement.
Il propose de créer une bitmap qui répertorie chaque edge possible. La case sera à 1 si le edge est apparu au moins 1 fois dans le graphe.**
Il y a 2 opérations qui permettent de se déplacer dans la bitmap.
rank permet de connaître le nombre de 1 à gauche de la position actuelle.
**select donne la position du ième élément.**
## Method
On va observer des problèmes d'espace mémoire mais les bitmap sont la plupart du temps clairsemées (sparse) (composées de beaucoup de 0).
L'article explique qu'il faut exploiter le fait qu'il y ait peu de 1.
Il propose la représentation succinte : permet d'utiliser les opérations avec une complexité faible. On compte le nombre d'apparition et on supprime les 0 (Figure 1.e)
Il y a 2 structures de données : sarray et darray en fonction de si les données sont sparse ou dense.
En pratique il est rare d'avoir besoin de plus de 16 bits pour stocker les edges.
## Result
Etape 1 : Extraction des edges (p-mers) + tri lexicographique
Création liste de couples p-mer/nombre d'apparition pour construction du sarray et de la représentation succinte.
**Etape 2 : Parcours de la liste + élimination des éléments susceptibles d'être des erreurs.**
**Etape 3 : étape du tip removal algorithm ** 
**Etape 4 : parcours en profondeur + contigs ?**
En comparaison avec ABySS, Conway et Bromage est plus efficace (Table 3)
## Discussion
Le nombre de bit par edge devrait décroître avec le nombre d'edge, ce n'est pas le cas.
La représentation dépend des propriétés du graphe de De Bruijn (relations nodes/edges) : il ne peut pas y avoir 2 nodes pour représenter le même k-mers.
Il y a possiblité d'augmenter la vitesse de tri lexicographique des edges.
Si une séquence est triée de manière lexicographique, on peut efficacement stocker le k-mer initial de chaque lecture.
Pour stocker la taille des lectures, on utilise une parse bitmap qui correspond à la concaténation de toutes les séquences avec la case à 1 pour le début de chaque séquence.

**explication figure 1d
zero order entropy
efficient random access
partie sur le split, fin partie 4**



