# CMake pour le C++
## Pourquoi l'utiliser ?
CMake crée des scripts de compilation avec un fichier génériques, **il n'y a pas de dépendance au système**<br>
Logiciels similaires à CMake : _autotools, scons, jam ..._<br>
## Installation de CMake
``
$ sudo apt-get install cmake
``
### Vérifier la version et upgrade au besoin
``
$ cmake --version
``
Si vous besoin d'upgrade, aller chercher la dernière version sur le site : _https://cmake.org/download/_
puis faire :<br>
``
$ ./configure
``
### Cas où openSSL est introuvable<br>

``
$ apt install libssl-dev
``
puis<br>
``
$ make
``
## La syntaxe
Les commentaires : **#**<br>
**tout est fonction**<br>
On peut utiliser **if()**, **else()** et **elseif()**, comme des fonctions<br>
Utilisations de variables : **set()**, toutes les variables sont de type string<br>
## Composition minimum de CMakeLists.txt

``
cmake_minimum_required() #version minimum de cmake requise
project() #le nom du projet
target_include_directories() #les dépendances à ajouter
target_link_directories()
add_executable() #le binaire à produire
add_library()
``
## Autres éléments utiles
### Donner le chemin vers les .cpp d'une librairie externe au projet :

``
link_directories()
``
## Appeler une commande depuis le CMakeLists.txt

``
 EXECUTE_PROCESS()
``
Attributs utiles : <br>
_COMMAND_ suivit de l'instruction à effectuer<br>
_WORKING_DIRECTORY_ suivit du nom du répertoire dans lequel on va effectuer la commande<br>
_OUTPUT_QUIET_ Permet d'ignorer la sortie standard ou les erreurs en sorties<br>
Exemple d'utilisation : <br>

``
 EXECUTE_PROCESS(COMMAND git submodule update --init external/sdsl-lite  #Verify updates of the submodule
            WORKING_DIRECTORY ${CMAKE_CURRENT_LIST_DIR}/..
            OUTPUT_QUIET
            )
``
## Gérer un élément comme un sous répertoire
``
add_subdirectory(nom du répertoire)
``

## Exemple complet

```
cmake_minimum_required(VERSION 3.16)    #The minimal version of cmake we need
                                        #Here we need 3.16 or higher version
project(ConwayBromageLib)               #The name of the projet, it will be the executable name

add_compile_options(-Wall -Wextra)      #basic compiler options
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11 -Dlest_FEATURE_AUTO_REGISTER=1 -Dlest_FEATURE_COLOURISE=1 -O3 -DNDEBUG") #Compilation flag
#Variables which represents compilation elements
#One for .cpp elements
set(SRCS
        Tests.cpp
        ConwayBromageLib.cpp)
#One for .h
set(HEADERS
        ConwayBromageLib.h)
link_directories(ConwayBromageLib ~/lib)    #Where we put .cpp from sdsl library : can change according to users
add_executable(ConwayBromageLib ${SRCS} ${HEADERS}) #Create executable ConwayBromageLib
target_include_directories(ConwayBromageLib PUBLIC ~/include)   #Where we put .h from sdsl and lest libraries : It needs to be after add_executable !!!
target_link_libraries(ConwayBromageLib sdsl divsufsort divsufsort64)    #Specific flags from sdsdl library
```