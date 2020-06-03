
**Remarque : sd_array n’existe pas. On s’est rabattu sur l’étude de sd_vector.** <br>

Nous avons étudiés 4 points différent :  <br>
 - bit_vector <br>
 - sd_vector <br>
 - rank <br>
 - select <br>

# I - Bit vector

Pour manipuler cet objet, il faut ajouter : #include <sdsl/bit_vectors.hpp> <br>

Un bit vector est un objet qui permet de stocker dans un vecteur des séries de 1 et de 0. <br>
Voici les moyens de déclarer et initialiser un bit_vector : <br>
<span style="font-family:Courier New;">
bit_vector b = {1,1,0,1,0,0,1}; <br>
bit_vector b(len); <br>
bit_vector b(len, 0); <br>
</span>


On peut accéder aux élément par leur indice : b[0] <br>
Sa taille : b.size() <br>

# II - Sd vector

Pour manipuler cette objet, il faut ajouter : #include <sdsl/bit_vectors.hpp> <br>

Un sd vector est un objet qui permet de compresser une autre structure de données. <br>
Voici les moyens de déclarer et initialiser un sd_vector : <br>

b est un bit_vector <br>

sd_vector<> s = b; //par défaut, si on précise rien entre chevrons, l’objet comprend qu’on comprime un bit_vector. <br>

**Remarque : on a l’impression que sd_vector attend obligatoirement un autre objet déjà rempli et qu’il n’est pas possible de le remplir soi-même. De plus, on a passé du temps à essayer de concaténer des objets sd_vector en eux. Mais malheureusement, nous avons pas trouvé de moyens de le faire. On a l’impression que ce n’est pas réalisable. On va tout de même continuer à étudier ce point pour essayer de trouver une solution.** <br>

On peut accéder aux élément par leur indice : s[0] <br>
Sa taille : s.size() <br>

# III - Rank

Il n’existe pas une fonction rank unique mais une série de fonctions pour différentes structures de données. Pour un objet de type bit_vector, on utilise rank de la façon suivante : <br>

bit_vector b = bit_vector(8000, 0); <br>
for (size_t i=0; i < b.size(); i+=100) <br>
    b[i] = 1; <br>
rank_support_v<1> b_rank(&b); // <- pointer to b <br>
for (size_t i=0; i<=b.size(); i+= b.size()/4)  <br>
&nbsp; cout << "(" << i << ", " << b_rank(i) << ") ";  <br>
Pour faire l’opération rank sur un sd_vector, il nous faut uniquement l’import : #include <sdsl/sd_vector.hpp> <br>

Voici un exemple, on effectue l’opération rank sur des 1 : <br>
sd_vector<> sdb(b); <br>
sd_vector<>::rank_1_type sdb_rank(&sdb); <br>
for (size_t i=0; i<=b.size(); i+= b.size()/4)  <br>
&nbsp; cout << "(" << i << ", " << sdb_rank(i) << ") "; <br>
cout << endl; <br>

# IV - Select

Voici un exemple qui permet d’effectuer une série d’opérations select sur un sd_vector : <br>
size_t len = sd_vector<>::rank_1_type (&sd_b)(sd_b.size()); //count the number of ones in the sd_vector <br>
cout << "There are " << len << " ones" << endl; <br>
sd_vector<>::select_1_type  sd_b_select(&sd_b); //select for 1, can work for 0 or others <br>
for(size_t i = 1 ; i <= len ; i++){ <br>
&nbsp; cout << "One " << i << " : " << sd_b_select(i) << endl; <br>
} <br>

On utilise len pour éviter d’essayer d’accéder à un indice de 1 qui n’existe pas et éviter ainsi une erreur. <br>