# Description :

42lux est un système capable d'afficher un flux d'image sur un mur de LEDs autour de 42. Le système devra également récupérer des inputs de téléphone via le wifi (potentiellement plusieurs en même temps). Le système fera tourner un ensemble minimaliste de librairies type SDL2 pour exécuter des jeux. Le système pourra également jouer une vidéo. Dans l’idéal, il rediffuserait un flux audio via le wifi sur des téléphones.

## Caractéristique globale :

| Caractéristique | Valeur |
|--- |---|
| Fréquence de rafraîchissement | 111 Hz |
| Espacement des leds | 10 cm |
| Dimensions hauteur | 10 m |
| Dimensions longueur | 140 m |
| Nombre de leds | 140 000 |
| Puissance lux de 1 led | ?? |
| Puissance W de 1 led | 0.92W ou 1.85|
|  |  |

## Composants:
| Fonction | Référence |  Performance  | Nombres |
|---|---|---|---|
| led 1  |   |   |   |
| led 2  |   |   |   |
| serveur  |   |   |   |
| switch  |   |   |   |
| structure  |   |   |   |
|   |   |   |   |
| ...  | ...  | ...  | ...  |
|   |   |   |   |
| Boitier d'alimentation  |   |   |   |
| Microcontrôleur  |   |   |   |
|   |   |   |   |

***

# adressage DMX des LED:

...
# tram DMX

![trame DMX part 1](https://imgdb.net/images/6367.png)
![trame DMX part 2](https://imgdb.net/images/6368.png)

Toute la séquence d'initialisation de la trame DMX fait donc 38 bits:

|Break |MAB|start bit|octet nul|bits de stop|MTBF|
|---   |---|---      |---      |---         |--- |
| 22   | 2 |   1     | 8       |   2        |  1 |

Puis chaque channel fait 12 bit:

|Start Bit |data |bits de stop|MTBF|
|---       |---  |---         |--- |
|   1      | 8   |   2        |  1 |

Nous avons 4 channel de 8 bits par led (RVB + White). Donc, dans un univers, nous mettrons 50 leds ce qui donne :
> 38bit(initialisation)  + 50 led * 4 channel * 12bit(data) = 638 bits par frame pour 1 univers



***

# trame art-net

***

# programmation/paramétrage des switch réseaux

***
# Dimensionnements:

## Electrique:
* led:
* boitier ethernet->DMX
* switch

L=> [tableau] |composant|nombre| volt|ampere|puissance unitaire|puissance total|

***

# biblio :
projet:
* [les switch peuvent être une interface de vitesse entre une entré rapide et plusieurs sortie lente](https://networkengineering.stackexchange.com/questions/28810/switching-mix-of-ethernet-speeds)
* [présentation des différentes catégories de switch et leurs fonctionnalités/utilités respective](https://www.cisco.com/c/en/us/solutions/small-business/resource-center/networking/understanding-the-different-types-of-network-switches.html)
* [doc d'intro pour les tram dmx](https://www.erm-automatismes.com/d0000C5-presentation-du-bus-dmx.pdf)
* [autre doc sur le dmx](https://www.lelectronique.com/ressource/dossier/le-protocole-dmx512-9.html)
[analyse d'une trame artnet](http://bac.sen.avp.st-gab.over-blog.com/article-analyse-de-la-trame-artnet-98857585.html)
* [spécification de l'art-net](http://artisticlicence.com/WebSiteMaster/User%20Guides/art-net.pdf)

documentation:
* [générateur de tableau en markdown](https://www.tablesgenerator.com/markdown_tables#)
* [hébergement d'image](https://fr.imgbb.com/)

Outils :
* [Correcteur orthographique](http://www.reverso.net/orthographe/correcteur-francais)
* [Correcteur orgthographe + grammaire + ponctuation](https://www.scribens.fr/)
