# Sujets de projets Enseirb 2016
Le projet Arbalet (initialement Arduino-based LED table) est un projet de table à LEDs open source et open hardware pour les geeks et le plaisir des yeux.
Mais plus qu’une table lumineuse, le projet se veut plutôt une plateforme de développement originale ouverte et flexible.
Avec un nombre limité de pixels, Arbalet revisite les jeux d’arcade des années 80, sous forme d’un dispositif moderne, tendance et hackable.
Quelques applications ont déjà été développées mais la porte est ouverte aux makers pour enrichir l’intéraction avec de nouveaux capteurs, sources de données, et programmes, et pour décliner Arbalet sous de multiples formes et de multiples tailles.

[![Arbalet video trailer](https://raw.githubusercontent.com/arbalet-project/arbadoc/master/pics/vimeo_snapshot.jpeg)](https://vimeo.com/arbalet/1)

Cette page propose des sujets de projets à destination des étudiants de l'Enseirb pour l'année universitaire 2015/2016. Le projet Arbalet étant un projet communautaire sans but commercial ou ligne directive stricte, de la motivation et de la proactivité pour le [DIY](https://fr.wikipedia.org/wiki/Do_it_yourself) sont **très très très** appréciées. Tout autre sujet d'électronique ou d'informatique qui émergerait lors de la lecture de la documentation est possible.

Sauf les prérequis mentionnés, la maîtrise des technologies utilisées n'est pas nécessaire pour ces projets, se renseigner et apprendre de nouvelles compétences faisant partie du travail. En revanche cela requiert de la part des étudiants de l'autonomie et une capacité d'aller chercher l'information inconnue inhérente au métier (Tutoriels, [OpenClassRooms](https://openclassrooms.com/courses/), [Stackoverflow](http://stackoverflow.com/), forums communautaires, IRC, ...).

## Projets d'informatique
### INFO1. Connexion au langage de programmation visuel Snap!
* Durée : 2/3 mois
* Niveau : 1ère année (L3)
* Prérequis : environnement Linux

La programmation Python étant inaccessible pour un jeune public, le module [Arbasnap](https://github.com/arbalet-project/arbadoc/wiki/Meta-applications#arbasnap) est dédié à créer un pont pour programmer Arbalet avec le [lange de programmation visuel Snap!](http://snap.berkeley.edu/). Mais l'implémentation Arbasnap actuelle est très basique, et ne permet exclusivement que de spécifier la couleur d'un unique pixel. Le sujet vise à enrichir l'interface Snap! pour lui inclure des primitives de dessin (par ex dessiner un cercle de couleur C, de centre X, Y et de rayon R, une ligne, un rectangle, etc), voire d'exécuter des actions concurrentes. Snap! possède la notion de "sprite", un avatar qu'on fait bouger à l'écran (avancer, tourner, détecter les collisions, etc), il serait très intéressant que les précédentes primitives de dessin soient vues comme un sprite Snap!.

Le projet consistera à imaginer des blocs Snap! simplistes à utiliser pour un public débutant (Entre 8 et 15 ans) et d'implémenter les primitives correspondantes côté Python. L'objectif, par exemple, serait de pouvoir programmer un jeu simple (style pong ou casse-brique), à l'aide d'une quarantaine ou cinquantaine de blocs Snap! à définir.

On pourra s'inspirer de [Gleamcode](http://www.code-decode.net/gleamcode/) qui partage une philosophie similaire de Pixel Art, en simplifiant encore l'intéraction avec des primitives de dessin et l'utilisation des sprites.

### INFO2. API REST et exemples multi-langages
* Durée : 2/3 mois
* Niveau : 1ère année (L3)
* Prérequis : environnement Linux

Le projet s'articule autour d'un SDK python et diverses applications indépendantes les unes des autres qui utilisent le SDK pour communiquer avec une table à LEDs réelle ou bien une simulation. Le SDK Arbalet est en Python 2.7. Chaque développeur ayant généralement un langage favori, il est important d'assurer une compatibilité avec d'autres langages, quitte à perdre de la performance.

Une [API REST](https://fr.wikipedia.org/wiki/Representational_State_Transfer) permettra par exemple à un client Java de contrôler le serveur Python d'Arbalet via des requêtes GET :
* `/get/width` retourne la largueur de la table au runtime
* `/set/simulation/1` permet d'activer la simulation
* `set/pixel/5/6/255/128/255` permet d'allumer le pixel de coordonées (5, 6) à la couleur RGB (255, 128, 255)

Le projet consiste à développer plusieurs petits clients triviaux (exemple : affichage de la roue des couleurs) dans des langages différents. Java, C++, Julia, Ruby, C#, ... le but est de fournir un petit ensemble de clients bien différents pour illustrer comment assurer la compatibilité avec d'autres langages. Il sera nécessaire de trouver pour chaque langage client une bibliothèque permettant d'effectuer des requêtes GET, et, côté serveur, d'implémenter les traitements des requêtes qui seront les mêmes quels que soient les langages. La maitrise des langages en question n'est évidemment pas un prérequis, prendre ses marques avec des langages inconnus faisant partie du projet.

### INFO3. Interface graphique Django et simulateur de matrice de LEDs
* Durée : 3/4 mois
* Niveau : 2ème année (M1)
* Prérequis : environnement Linux, expérience avec les technologies Web 2.0 (HTML5, AJAX)
* Mots-clés : Front-end framework, Web UI, HTML 5, Django, ZMQ.

Le projet s'articule autour d'un SDK python et diverses applications indépendantes les unes des autres qui utilisent le SDK pour communiquer avec une table à LEDs réelle ou bien une simulation. Lancer ces applications et leur passer des arguments se fait actuellement en ligne de commande. Par exemple `Arbalet/arbapps/SpectrumAnalyzer/SpectrumAnalyzer.py --hardware --no-gui --input files/file.wav --vertical --brightness 0.1` permet de lancer un analyseur de spectre du fichier WAVE passé en argument (`--input`), au format portait (`--vertical`), en l'affichant sur le matériel réel (`--hardware`), sans activer la simulation (`--no-gui`), et avec une faible luminosité (`--brightness`).

Il est nécessaire qu'Arbalet se dote d'une interface graphique qui permette de la contrôler, et de lancer/paramétrer/terminer des applications. Dans l'idéal l'interface graphique détermine au runtime quelles sont les applications présentes sur cette Arbalet, les liste, et permet de :
* Les lancer et les arrêter directement
* Les paramétrer en fonction des arguments acceptés par chaque app telle que renvoyés par l'argparser python, avec un widget graphique adapté pour chaque type (string = champs libre, choix = liste déroulante, float = slider, bool = case à cocher, etc). Si nécessaire un fichier XML accompagnera chaque application pour décrire ses arguments acceptés ainsi que leurs valeurs min/max.
* Les planifier (en quelque sorte une interface graphique pour [Arbaloop](https://github.com/arbalet-project/arbadoc/wiki/Meta-applications#arbaloop) qui est déjà un planificateur mais en ligne de commande)

D'autre part, le simulateur actuel étant une fenêtre pygame basique, l'interface Web pourra se substituer à lui et simuler Arbalet dans le navigateur, il faut donc qu'elle soit en mesure de dessiner de la 2D facilement. Etre 3D-ready serait également un plus pour les évolutions d'Arbalet en 3D.

Afin de développer l'interface graphique qui sert ces deux objectifs (Lancement d'applications et simulation de la surface de LEDs) on prendra soin de choisir le framework Web opensource le plus pertinent pour cet usage. Il devra permettre de designer l'interface Web le plus facilement possible et avec un minimum de lignes de code. Il existe énormément de frameworks front-end très efficaces, on commencera donc par [rechercher et les comparer](http://lmgtfy.com/?q=front+end+framework+web) en détail en n'oubliant pas qu'il faudra l'interfacer avec Python ensuite (Pour cela Django possède donc un avantage).

### INFO4. Arbalet multiforme
* Durée : 3/4 mois
* Niveau : 2ème année (M1)
* Prérequis : environnement Linux, programmation orientée objet

Une surface plane et rectangulaire c'est bien mais assez commun. Pourquoi ne pas profiter de la flexibilité des rubans à LEDs pour créer des surfaces Arbalet (qui ne seront donc plus des tables) aux formes incongrues ?

Chaque image Arbalet est représentée sur un modèle nommé *Arbamodel*. Pour l'instant il s'agit dimplement d'une matrice de pixels à deux dimensions (hauteur, largeur) contenant chacun une couleur ("noir" signifie "éteint" par exemple). Pour s'adapter à d'autres formes que des surfaces rectangulaires, le modèle doit évoluer et être typé, tout comme la classe Application *Arbapp* qui doit, au runtime, s'adapter à la forme du modèle lorsque c'est possible ou bien refuser de fonctionner sur des formes non adaptées.

Un champs du modèle indique son type :
```
Arbamodel.type = [RECTANGULAR, CUSTOM]
```
#### Modèle plat rectangulaire `RECTANGULAR`
C'est le modèle actuel et qui doit rester le modèle par défaut, le plus simple à utiliser. Toutes les applications existantes utilisent cette forme de modèle.

#### Modèle quelconque `CUSTOM`
Si, en interne, on représentera toujours le modèle par son plus petit rectangle circonscrit, il devra inclure un masque de booléens par exemple qui indique quels sont les pixels existants ou inexistants.

Des méthodes d'accès spécifiques seront à développer dans le SDK pour simplifier le travail du développeur d'applications sur les formes quelconques. Par exemple :
* `Arbamodel.get_bound()` renvoie la liste de toutes les pixels qui délimitent la bordure du modèle
* `Arbamodel.get_pixel_from_ratio(ratio_x, ratio_y)` renvoie le pixel situé à ratio_x% en hauteur et ratio_y% en largeur, par exemple la position initiale d'une pièce de Tetris sera `Arbamodel.get_pixel_from_ratio(0, 0.5)` c'est à dire en haut (0) au milieu (0.5), le centre d'un cercle sera `Arbamodel.get_pixel_from_ratio(0.5, 0.5)` 
* `Arbamodel.is_inside(h, w)` renvoie vrai si le pixel aux coordonnées  (h, w) existe dans le modèle.
* etc ...

Ce sujet est assez expérimental et requiert de la part des étudiants une grande force de proposition et probablement le test de différentes méthodes pour représenter des formes quelconques sur une méthode essai-erreur. Pour éviter de se perdre, le sujet se concentrera sur l'adaptation de Tetris et Pong pour qu'ils fonctionnent sur un modèle circulaire, [facultatif: et un modèle en escaliers]. Le SDK sera à modifier parrallèlement aux applications elles-mêmes. Il est conseillé de s'intéresser aux [générateurs python](https://openclassrooms.com/courses/pratiques-avancees-et-meconnues-en-python) qui seront certainement un excellent outil pour implémenter ce sujet.

## Projets d'électronique
### ELEC1. Portage du protocole WS2812B sur Raspberry Pi 2
WS2812B est un composant intégrant une LED RGB et un dispositif de contrôle qui rend la LED adressable (1 wire). Arbalet utilise des rubans de WS2812B, dont le protocole est spécifique.
Actuellement, Arbalet fonctionne avec un Arduino, dont le rôle est seulement d'encoder la matrice de pixels envoyée par le poste de travail. Sur une table autonome, l'utilisation d'une Raspberry Pi comme "poste de travail" rend redondant le rôle de l'Arduino alors que la Raspberry Pi dispose déjà de ports GPIO. Il s'agirait donc d'étudier la faisabilité et de porter le protocole WS2812B sur Raspberry Pi pour générer directement un signal compatible via l'UART ou les sorties PWM.

[Au moins une bibliothèque](https://github.com/jgarff/rpi_ws281x) existe déjà, mais elle n'est compatible que Raspberry Pi 1 et bruite la sortie sonore. Le développement pour Raspberry Pi 2 pourra cependant se baser sur celle-ci et la porter.
Les technologies qui conviennent seront certainement le C ou l'assembleur, mais un wrapper python sera également nécessaire à terme pour communiquer avec l'ensemble du SDK python.

### ELEC2. Benchmark de technologies tactiles pour le DIY
Ce sujet consiste à essayer voire combiner diverses technologies Do It Yourself pour apporter une fonctionnalité tactile à Arbalet avec la granularité aussi fine que possible et à réaliser un benchmark de différentes méthodes pour lister leurs avantages et leurs inconvénients. La granularité idéale est le pixel, c'est à dire qu'on doit pouvoir différencier chaque pixel qui a été touché par le biais de l'interface tactile. Dans l'idéal toujours l'équipement tactile sera le moins visible possible depuis l'extérieur.

Le benchmark devra garder dans l'esprit que ces solutions techniques s'adresseront à des makers et doivent être peu chères et simples à mettre en oeuvre avec les outils courants d'un fablab.

Quelques exemples à compléter :
* Capteurs capacitifs avec film ITO
* Capteurs de pression disposés tout autour de la vitre avec calcul du barycentre
* Emetteur/Récepteur infrarouges sous la vitre
* Anneau infrarouge au dessus de la vitre
* ... beaucoup de recherche à faire sur d'autres technologies tactiles DIY ...

Ce sujet ne requiert pas la compréhension du SDK python ni des applications Arbalet existantes, les développements logiciels se feront plutôt sur le microcontrolleur.

## Projets mécanique
### MECA1. Développement de dalles géantes
Arbalet se cantonne pour l'instant à de petits pixels. L'idée de ce sujet est d'étudier la faisabilité, les coûts et les technologies à employer pour construire de grosses dalles d'extérieur 40x40 cm de faible épaisseur (1 à 3 cm), chaque dalle étant un unique pixel de couleur uniforme. Une dalle comportera plusieurs LEDs, et donnera un retour de pression via des capteurs de pression, les technologies et la disposition de ces éléments étant également à étudier et à tester. Le matériau devra être résistant aux chocs, le public pouvant sauter dessus, suffisamment trouble pour diffuser la lumière produite mais non complètement opaque pour ne pas dénaturer le sol sur lequel elle est posée. Etant donné leur grande taille, un système de connexion/déconnexion électronico-mécanique sera à étudier pour faciliter le montage/démontage sans pour autant favoriser les larcins faciles de dalles !

Côté logiciel, un système de groupage de pixels tel qu'il est déjà décrit dans la TODO list devrait permettre d'adresser correctement un tel montage avec des rubans adressables.

A nouveau cette idée s'inspire des années 80 et nottamment des [Dancefloors des nights clubs, toujours commercialisés par des fabriquants chinois](http://www.gdgavin.com.cn/productgrouplist-209530494/LED_floor_panels_dance_floor.html), mais avec l'intention de les enrichir avec de l'intéraction physique via des capteurs de force et la possibilité de les programmer.

## Informations utiles
### Gestionnaire de version
Le projet utilise le gestionnaire de version git avec github, les étudiants devront donc créer un compte github à leur nom pour dupliquer le code et le cas échéant proposer leurs modifications sur les dépôts du projet. Il est conseillé de suivre un tuto sur les fonctionnalités de base de git avant de s'embarquer dans le projet et de comprendre ce que sont les branches et les commandes commit, pull, push. Attention : pour les habitués de svn, le commit git est exclusivement un commit local, seul push l'envoie au serveur, donc `commit svn = commit git + push git`.

### Python et programmation orientée objet
[à écrire si nécessaire]

### OS de développement
Les dépendances du projet s'installent facilement sous Linux et MacOS, cependant la facilité est moins garantie sous Windows. Il est déconseillé d'utiliser Windows pour éviter de perdre du temps sur la compatibilité avec l'OS hôte pour l'instant.

### Communauté
Plus qu'un projet scolaire c'est avant tout un projet de passionnés, les étudiants motivés sont vivement encouragés à prendre part au projet, le faire évoluer selon leurs propres envies même hors du contexte universitaire, communiquer autout du projet via les réseaux sociaux et les évènements de makers type Robot Makers Day, Open Bidouille Camp et Maker Faire, etc ...

### Prêt ? Par où commencer ?
Pour s'imprégner du projet, de sa philosophie, de l'existant et de quelques idées sur tout ce qui peut être fait, il est conseillé de lire [la documentation](https://github.com/arbalet-project/arbadoc/wiki) dans l'ordre, télécharger le logiciel, essayer d'exécuter les différentes applications existantes en simulation et suivre les 3 tutoriels de base.