# Projets de R&D autour d'Arbalet
Ce fichier regroupe quelques propositions de sujets de R&D à explorer pour les makers, étudiants et professionnels intéressés par le développement d'Arbalet.

##1. R&D autour d'Arbalet for Home
En tant que plateforme de développement, Arbalet est plutôt connectée à un poste de travail ; en revanche, pour des utilisateurs grands publics, il convient plutôt de la rendre indépendante, et pilotable depuis une interface graphique. Cette utilisation nécessite des développements en électronique et en informatique qui peuvent aboutir à deux projets :

###1a. Portage du protocole WS2812B sur Raspberry Pi 2 [**électronique/informatique**]
WS2812B est un composant intégrant une LED RGB et un dispositif de contrôle qui rend la LED adressable (1 wire). Arbalet utilise des rubans de WS2812B, dont le protocole est spécifique.
Actuellement, Arbalet fonctionne avec un Arduino, dont le rôle est seulement d'encoder la matrice de pixels envoyée par le poste de travail. Sur une table autonome, l'utilisation d'une Raspberry Pi comme "poste de travail" rend redondant le rôle de l'Arduino alors que la Raspberry Pi dispose déjà de ports GPIO. Il s'agirait donc d'étudier la faisabilité et de porter le protocole WS2812B sur Raspberry Pi pour générer directement un signal compatible via l'UART ou les sorties PWM.

[Au moins une bibliothèque](https://github.com/jgarff/rpi_ws281x) existe déjà, mais elle n'est compatible que Raspberry Pi 1 et bruite la sortie sonore. Le développement pour Raspberry Pi 2 pourra cependant se baser sur celle-ci et la porter.
Les technologies qui conviennent seront certainement le C ou l'assembleur, mais un wrapper python sera également nécessaire à terme pour communiquer avec l'ensemble du SDK python.

###1.b. Interface graphique Django [**informatique**]
Il est nécessaire qu'Arbalet se dote d'une interface graphique qui permette de la contrôler, de lancer des apps Arbalet. Django parait une technologie adéquate étant donné que l'ensemble du projet fonctionne sous Python, mais d'autres frameworks encore plus au niveau sont possibles. L'idée est de ce concentrer sur le fond plutôt que sur la forme, en utilisant un framework Web haut niveau déjà prévu pour créer des interfaces graphique sans tout refaire de zéro en PHP ou autre.

Dans l'idéal l'application détermine au runtime quelles sont les applications présentes sur cette Arbalet, les liste, et permet de :
* Les lancer et les arrêter directement
* Les paramétrer en fonction des arguments acceptés par chaque app telle que renvoyés par l'argparser python, avec un widget graphique adapté pour chaque type (string = champs libre, choix = liste déroulante, float = slider, bool, etc)
* Les planifier (en quelque sorte une interface graphique pour Arbaloop)

Un système de log sera également à réfléchir, à intégrer d'abord au SDK Arbalet puisqu'inexistant avant de créer sa surcouche graphique.

##2. Développement d'un ruban RGB + capteurs IR [**électronique**]
Seuls, les rubans à base de WS2812B qui constituent les pixels de la table ne permettent pas une évolution essentielle : une interface tactile. Dans la mesure où la granularité nécessaire pour la fonction tactile est un pixel de la table (i.e. 3.33 cm x 3.33 cm), il est inutile d'utiliser des solutions tactiles comme celles de nos écrans, trop coûteuses et trop précises, qui plus est ne détectent que le contact physique. Un développement intéressant en ce sens serait d'inclure un couple émetteur/récepteur IR associé à chaque LED. En plus de simuler la fonction tactile, ce couple pourrait plus généralement détecter des mouvements de mains ou d'objets au dessus de la table sans contact physique, et de retourner une grossière estimation de la distance.

Une première étape consisterait à choisir et tester les composants nécessaires, qui, comme les LEDs, devront plutôt être adressables pour diminuer le nombre de fils, et à développer le protocole bas niveau pour Arduino et Raspberry Pi.
La question d'inclure ces composants sur un ruban, avec un procédé de fabrication accessible pour un fablab, se pose ou se posera également. La réalisation d'un ruban custom, avec WS2812B + capteurs IR permettra d'être plus flexible sur la taille des pixels, qui, actuellement, est contrainte par la distance inter-LED du ruban.

La société Octopus Electronics ayant préalablement manifesté un intérêt à ce type d'études, elle pourrait peut-être proposer de la maîtrise d’œuvre pour ce projet (à déterminer avec tous les acteurs).

##3. R&D autour de dalles Arbalet géantes [**mécanique/électronique**]
Arbalet se cantonne pour l'instant à de petits pixels. L'idée de cette proposition est d'étudier la faisabilité, les coûts et les technologies à employer pour construire de grosses dalles d'extérieur 40x40 cm de faible épaisseur (1 à 3 cm), chaque dalle étant un unique Arbapixel. Une dalle comportera plusieurs LEDs, et donnera un retour de pression via des capteurs de pression, les technologies et la disposition de ces éléments étant également à étudier et à tester. Le matériau devra être résistant aux chocs, le public pouvant sauter dessus, suffisamment trouble pour diffuser la lumière produite mais non complètement opaque pour ne pas dénaturer le sol sur lequel elle est posée. Etant donné leur grande taille, un système de connexion/déconnexion électronico-mécanique sera à étudier pour faciliter le montage/démontage sans pour autant favoriser les larcins faciles de dalles !

Côté logiciel, un système de groupage de pixels tel qu'il est déjà décrit dans la TODO list devrait permettre d'adresser correctement un tel montage avec des rubans adressables.

##4. Arbalet for Education


###4a. Connexion au langage visual Snap! [**informatique**]
La programmation Python étant inaccessible pour un jeune public, le module Arbasnap est dédié à créer une interface plus haut niveau pour programmer Arbalet avec le lange de programmation visuel Snap!. Mais l'implémentation Arbasnap actuelle est très basique, et ne permet exclusivement que de spécifier la couleur d'un unique pixel. Le sujet vise à enrichir l'interface Snap! pour lui inclure des primitives de dessin (par ex dessiner un cercle de couleur C, de centre X, Y et de rayon R, une ligne, un rectangle, etc), voire d'exécuter des actions concurrentes. Snap! possède la notion de "sprite", un avatar qu'on fait bouger à l'écran (avancer, tourner, détecter les collisions, etc) lors de la séance de programmation, il serait très intéressant que les précédentes primitives de dessins soient vues comme un sprite Snap!.

L'objectif, par exemple, serait de pouvoir programmer un jeu simple (style pong ou casse-brique), à l'aide d'une quarantaine ou cinquantaine de blocs Snap! à définir.

### 4b. Serveur réseau et son interface graphique Python [informatique]
Arbaserver permet de transférer un flux d'image Arbalet sur le réseau local, retranscrits en listes JSON sur un modèle publieur/souscripteur de la bibliothèque réseau haut niveau [ZMQ](http://zeromq.org/). La version actuelle d'Arbaserver ne permet pas de connecter plusieurs clients à la fois, qui génère une concurrence d'accès au matériel et donc un comportement erratique. Cette proposition de projet vise à améliorer Arbaserver pour qu'il permette de recevoir tous les flux de clients et de sélectionner celui qui est effectivement transmis au matériel.

Le serveur doit posséder une interface en ligne de commande, qui s'actualise à chaque nouvelle connexion/déconnexion d'un client (qui seront très fréquentes pendant que les clients déboguent et testent leur application), et doit permettre d'en sélectionner un précis. Sa surcouche graphique, dont la technologie est à choisir (pygame, kivy, etc...),  serait par exemple à destination d'un professeur qui observe le rendu graphique des programmes de ses élèves en projets.

Plus intéressant encore, le code Python en cours d'élaboration, peut également être transmis sur le réseau et accessible au serveur, via un plug-in intégré à un IDE Python dont l'API permettrait ce fonctionnement.

##5. R&D autour d'un écran TFT additionnel [**électronique/informatique**]
La matrice de LEDs Arbalet permet en théorie d'afficher du texte en le faisant défiler. Cette fonctionnalité est prévue dans la TODO list logicielle. Cependant en pratique, un petit écran TFT additionnel permettrait d'afficher directement des informations annexes au programme (consignes d'un jeu, score, ou explication sur la visualisation lumineuse en cours).

Côté logiciel, la présence ou non d'un écran doit être décrite dans le fichier de configuration (config150.json) et renvoyer ses spécificités (nombre de lignes, couleurs, etc). Le programmeur de l'app doit pouvoir jouer sur ces paramètres mais le modèle peut également écrire automatiquement un texte qui lui est envoyé avec une. Le protocole (Arbalink) devra s'adapter à la présence ou non d'un écran TFT.

Il sera nécessaire de prendre soin au préalable, de faire toutes les recherches documentaires nécessaires afin d'utiliser les technologies les plus compatibles possibles. Il ne s'agit pas d'imposer un type d'écran précis mais d'être autant générique que possible (dans la limite du raisonnable). S'il existe un protocole bas niveau plus standard que les autres pour parler avec un écran TFT, celui-ci doit être préféré. Arbalink est toujours le thread qui aura pour rôle de transformer le modèle haut niveau en éléments acceptables pour le protocole bas niveau accordement au fichier de configuration, tout comme Arbalink transforme déjà une matrice en adresses linéaires).

L'écran TFT peut, tout comme la matrice de LEDs être simulé (simulation active par défaut sauf paramètre -ng). Dans ce cas la valeur du texte sera directement superposée à la matrice de LED simulée, similairement à l'état de la simulation [running].

## 6. Arbalet multiforme [informatique]
Une surface plane et rectangulaire c'est bien mais assez commun. Pourquoi ne pas profiter de la flexibilité des rubans à LEDs pour créer des surfaces Arbalet (qui ne seront donc plus des tables) aux formes incongrues ?

Le modèle *Arbamodel* doit évoluer, et être typé, tout comme la classe Application *Arbapp* qui doit d'adapter à la forme du modèle lorsque c'est possible ou bien refuser de fonctionner sur des formes non adaptées.

Voici un début de réflexion : les modèles "plat rectangulaire", "plat quelconque", "circulaire", "cubique" devraient permettre de couvrir un bon nombre d'applications.
Arbamodel.type = [FLAT_RECTANGULAR, FLAT_ANY, CIRCULAR, CUBIC]

### Modèle plat rectangulaire `FLAT_RECTANGULAR`
C'est le modèle actuel et qui doit rester le modèle par défaut, le plus simple à utiliser.

### Modèle plat quelconque `FLAT_ANY`
Ce modèle est toujours plat, mais plus rectangulaire. L'idée est de proposer dans ce cas deux interfaces de remplissage du modèle :
* Par son plus grand rectangle circonscrit, avec une propriété pour chaque pixel qui indique s'il existe ou non. 
* Par son plus grand rectangle inclus, ce qui permettra aux applications non adaptées aux formes quelconques de fonctionner malgré tout

### Modèle circulaire `CIRCULAR`
Le modèle circulaire doit pouvoir être parcouru par des coordonnées polaires, mais à titre occasionnel seulement. Si une table circulaire laisse suggérer un modèle circulaire, certaines applications (e.g. Tetris) préféreront certainement un modèle plat quelconque.

### Modèle cubique `CUBIC`
Le modèle cubique permet d'adresser une Arbalet cubique à 5 ou 6 faces. L'intérieur du cube [peut être](https://www.youtube.com/watch?v=3K8i0JQzx2w) ou ne pas être rempli de pixels. 


## 7. Examples de support multilanguage [informatique, projet court]
Le SDK Arbalet est en Python 2.7. Chaque développeur ayant généralement un language favori, il est important d'assurer une compatibilité avec d'autres languages, quitte à perdre de la performance. Un début de mode client/serveur est déjà possible via l'interface publieur/souscripteur de [ZMQ](http://zeromq.org/) et implémenté via l'application Arbaserver et la classe Arbaclient. Pour assurer un support multilangages, il est possible d'exécuter Arbaserver écrit en Python et de lui connecter un client écrit en X Y ou Z qui transmet le modèle au serveur en JSON. Les seules conditions pour que cela fonctionne sont que :
* Le client soit capable d'encoder un flux JSON. Ce qui, au mieux, existe forcément dans une bibliothèque pour ce language ou au pire, s'encode facilement à la main en composant une unique chaîne de caractères.
* Le client dispose d'un publieur compatible avec ZMQ. Etant donné le nombre conséquent de languages avec lesquels ZMQ est compatibles, cela laisse un énorme choix.

Le projet consiste à développer plusieurs petits clients triviaux (exemple : affichage de la roue des couleurs) dans des languages différents. Java, C++, Julia, Ruby, C#, ... le but est de fournir un petit ensemble de clients bien différents pour illustrer comment assurer la compatibilité avec d'autres languages.

Ce projet peut être très court, à partir de 1 mois.