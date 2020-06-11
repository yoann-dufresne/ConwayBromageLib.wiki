# A quoi sert-il ?

Travis CI est un outil d'intégration continu. Une fois mis en place, il va lancer des tests pré-établies à chaque commit et signaler si ces tests ont échoués/réussies. Cela nous permet de vérifier si le code que l'on publie passe bien les tests de bon fonctionnement.

# Comment mettre en place l'outil ?

Pour le mettre en place, il faut procéder en plusieurs étapes. <br>
1°) Se rendre sur https://travis-ci.com/ et se connecter avec son compte GitHub. Les repository de ce dernier seront synchronisés sur le compte travis. Il nous sera alors possible d'activer l'outil sur chacun des projets. <br>
2°) Une fois activé sur le projet en question, et que les tests ont bien été codées dans un fichier (que l'on nommera Tests.cpp), il faudra mettre dans le repository du projet un fichier du nom de .travis.yml. <br>
3°) A cette étape, Travis CI est en place. Pour vérifier si à chaque commit les tests sont réussies ou non, il faudra se rendre sur votre compte travis. A chaque commit, un processus (un peu lent) se lance. On peut visualiser dans sa fenêtre associé comment se déroule les tests.<br>

# Que mettre dans le fichier .travis.yml ?

```
language: #permet de spécifier les langages que l'on utilise
  - cpp
  - python

cpp: c++11 #on précise la version de c++ utilisée

python: "3.6" #on précise la version de python utilisée

compiler: g++ #on précise le compilateur utilisée

install:    #ici, on met toutes les commandes d'installations à effectuer 
  #installation de sdsl et lest puis on les place dans un dossier include/
  install:
  - cd ~/
  - mkdir include
  - git clone https://github.com/simongog/sdsl-lite.git
  - git clone https://github.com/martinmoene/lest.git
  - cd sdsl-lite
  - ./install.sh
  - cd ../
  - cp -r ./sdsl-lite/include/sdsl ./include
  - cp -r ./lest/include/lest ./include

script: #ici, on met les commandes nécessaires aux tests
  - cd $TRAVIS_BUILD_DIR #on se place dans le dossier où est contenu notre code
  - python3 gen.py -k 2 -n 16 | sort > sorted_kmers.txt
  - g++ -std=c++11 -Dlest_FEATURE_AUTO_REGISTER=1 -Dlest_FEATURE_COLOURISE=1 -O3 -DNDEBUG -I ~/include -L ~/lib -o Tests.exe Tests.cpp ConwayBromageLib.cpp -lsdsl -ldivsufsort -ldivsufsort64
  - ./Tests.exe 

```

# Remarques

1°) Contrairement à ce qu'on attend, une fois Travis CI mis en place sur le projet. Si on effectue un commit et que les tests échouent, le commit est quand même **effectué**. Il faudra donc faire attention à regarder le résultat des tests.

2°) Les tests effectués par Travis sont un peu lent pour plusieurs raisons. Une des raisons est que à chaque commit il réinstalle la librairie **sdsl-lite**. Une fois que l'installation a été effectué une première fois, il faudrait mettre en cache la librairie pour éviter de le réinstaller la prochaine fois. Des tests ont été effectués dans ce but mais malheureusement sans succès. Voici la partie du code utilisé pour tenter de régler ce problème : <br>
```
before_install: |
  if ! [ -f sdsl-lite/ ]; then
    git clone https://github.com/simongog/sdsl-lite.git;
    cd sdsl-lite/;
    ./install.sh;
  fi

cache:
  directories:
    - sdsl-lite/
```