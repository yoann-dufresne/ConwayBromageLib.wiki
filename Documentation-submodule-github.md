# Submodule
## A quoi cela sert ?
Le _submodule_ va nous permettre d'utiliser un autre projet en tant que dépendance du notre.<br>
Dans notre cas, l'on serait intéressé de faire en sorte que **sdsl** et **lest** deviennent des submodules de notre librairie.<br>
Cela va permettre d'éviter de faire installer à l'utilisateur de la bibliothèque ConwayBromage toutes les dépendances manuellement<br>
Le submodule peut être mis à jour indépendamment du projet<br>
## Ajouter un submodule dans un projet
``
$ git submodule add
``
<br>Cela permet d'ajouter un projet git en tant que sous module d'un autre projet.<br>
Exemple : on ajoute la librairie ConwayBromageLib au projet courant<br>
``
$ git submodule add https://github.com/yoann-dufresne/ConwayBromageLib.git
``
## Récupérer un projet avec ses submodules
``
$ git clone --recurse-submodules URL
``
<br>On peut également faire : <br>
```
$ git clone URL
$ git submodule init
$ git submodule update
```
## Autres éléments utiles
### Voir l'état du dépôt
``
$ git status
``
### Voir plus précisément ce qui se passe dans le submodule
``
$ git diff --submodule
``
