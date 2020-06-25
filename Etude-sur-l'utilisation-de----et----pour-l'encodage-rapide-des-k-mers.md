## Méthode de la fonction successorTranslator
_successorTranslator_ fonctionne conjointement avec _successors_ : elle doit renvoyer un vector de **uint64_t** qui correspondra aux successeurs stockés dans l'entier 8 bits généré par _successors_<br>
## Explication par un exemple
L'example sera le k-mer **AACA**<br>
Supposons que l'on a déjà décomposé l'entier 8 bits en un tableau de 0 et de 1 composé de 8 cases.<br>
Les 4 premiers éléments (de 0 à 3) seront de la forme _XAAC_, les éléments suivants de la forme _ACAX_
### Recomposition de la forme XAAC
En partant de _AACA_, nous voulons obtenir des formes _XAAC_. Chaques lettres coûte 2 bits.<br>
On observe que 
``
AACA >> 2 <=> AAAC
``
<br> On obtient une première forme où _X = A_.<br>
Pour obtenir les autres, il va falloir se déplacer à l'emplacement de _X_ et le modifier en fonction de l'encodage (ACGT ou ACTG).<br>
On remarque la chose suivante : **X <- +2bits -- A <- +2bits -- A <- +2bits -- C**<br>
Avec C à l'emplacement 0.<br>
Pour l'exemple, il nous faut donc nous déplacer de _2 + 2 + 2 = 6_ bits pour atteindre X.<br>
On pourra poser 
``
uint64_t numberOfBitToShift((size-1) << 1); // <=> (size-1)*2
``
qui va permettre ici un déplacement de (4-1) * 2 = 3 * 2 = 6 bits<br>
On déplace alors le numéro de la lettre qui nous intéresse (par exemple, pour ACGT A=0, C=1, G=2, T=3)<br>
Extrait du code : <br>
```
...
if(i < 4){  //First fourth (from 0 to 3) are previous
                    compressedSucc.push_back((compressedKMer >> 2) + (((format)?i:((i%2 == 0)?i+1:i-1)) << numberOfBitToShift));
} ...
```
### Recomposition de la forme AACX
On se déplace dans le sens inverse, à savoir 
``
AACA << 2 <=> AACAA
``
<br> On sort de la limite de l'exemple (tous les 4-mers peuvent être contenu dans 256 valeur différentes, de 0 à 255).<br>
Avant de continuer, il faut se replacer dans la limite. On la calcule comme suit : 
``
uint64_t limit = pow(4, size); //Avec size la taille du k-mer, 4 pour l'exemple
``
<br>On récupère le reste de la division par _limit_ (nous sommes donc entre 0 et 255 inclus pour l'exemple), soit : 
``
(AACA << 2)%limit <=> ACAA
``
<br> On ajoute enfin le nombre correspondant à la lettre qu'on cherche.<br>
Extrait du code : <br>
```
 ... }else{ // from 4 to 7 are next
                    int nexI = i-4;
                    compressedSucc.push_back(((compressedKMer << 2)%limit) + ((format)?nexI:((nexI%2 == 0)?nexI+1:nexI-1)));

          } ...
```
On n'aura pas besoin de rappeler __numberOfbitToShift__ car l'élément à modifier (donc X) se trouve en position 0.
### Remarque
On n'applique cette démarche pour reconstituer uniquement les éléments du tableau de 8 cases qui sont à 1.<br>
Il n'y aura donc pas besoin de toujours reconstruire la totalité des successeurs
