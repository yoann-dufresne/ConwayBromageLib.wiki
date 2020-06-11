# Documentation sur la librairie lest
## Installation
lest ne dépend que de la librairie standard<br>
cloner le repo :<br>
```
git clone https://github.com/martinmoene/lest.git
```
Les éléments de la librairie à inclure sont contenus dans _/lest/include/lest/_<br>

## Eléments utilisés pour construire les tests
Nous nous sommmes principalement servis des éléments ci-dessous pour faire les tests.<br>

### l'objet tests
_tests_ est un type d'objet qui va permettre de contrôler l'appel des tests (depuis les _CASE_).<br>
Il faut en déclarer au moins 1, mais on peut en déclarer plusieurs si besoin.<br>
Exemple : <br>
```
static  tests specification;
```
### CASE
_CASE_ permet de mettre en place une "zone de test".<br>
C'est cet élément que l'on peut mettre dans un objet de type _tests_<br>
Exemple : <br>
```
  CASE("previous : unexpected use : a non existant k-mer : "){
            vector<uint64_t> prev = previous(-404, totalLen);
                    EXPECT(prev.size() == 0);
        }
```
### EXPECT et EXPECT_NOT
Ils font partis des éléments qui vont permettre de savoir si le test est validé.<br>
Ils sont construit sous le forme : <br>
```
EXPECT(expression)
```
Avec _EXPECT_, on attend l'expression contenue dans les parenthèses. Si elle se réalise, le test est validé.<br>
_EXPECT_NOT_ fait le contraire : si l'expression se réalise, le test est invalide.
### run
_run_ s'utilise dans le main et permet de lancer un objet _tests_ afin de réaliser les _CASE_ qu'il contient.<br>
Exemple :<br>
```
int main(int argc, char* argv[]){
    if(int failures = run(specification, argc, argv)){
        return failures;
    }
    return cout << "All tests passed\n", EXIT_SUCCESS;
}
```
## Exemple complet
Exemple de test effectué avec la librairie _sdsl_<br>
```
#include <cstdlib>
#include <string>
#include "ConwayBromageLib.h"
#include <lest/lest.hpp> 
#include <sdsl/sd_vector.hpp>
#include <sdsl/vectors.hpp>

#define CASE(name) lest_CASE(specification, name)  

using namespace std;
using namespace sdsl;
using namespace lest;


static  tests specification; 


        //Tests of fromFileToSdVector :
        CASE("fromFileToSdVector : reading from a file : "){
                sd_vector<>res = fromFileToSdVector("../sorted_kmers.txt");
                EXPECT_NOT((res.size() == 1 && res[0] == 0)); 
        }

int main(int argc, char* argv[]){
    if(int failures = run(specification, argc, argv)){  //run all the test cases
        return failures;
    }
    return cout << "All tests passed\n", EXIT_SUCCESS;
}
```
## Compilation
Pour compiler, on utilise la ligne de commande suivante : 
```
g++ -Wall -Wextra -std=c++11 -Dlest_FEATURE_AUTO_REGISTER=1 -Dlest_FEATURE_COLOURISE=1 -O3 -DNDEBUG -I ~/include -L ~/lib -o Tests.exe Tests.cpp ConwayBromageLib.cpp -lsdsl -ldivsufsort -ldivsufsort64
```