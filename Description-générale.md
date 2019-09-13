

## Composants
| Fonction | Référence |  Performance  | Nombres |
|---|---|---|---|
| LED 1  |   |   |   |
| LED 2  |   |   |   |
| Serveur  |   |   |   |
| Switch  |   |   |   |
| Structure  |   |   |   |
|   |   |   |   |
| ...  | ...  | ...  | ...  |
|   |   |   |   |
| Boîtier d'alimentation  |   |   |   |
| Microcontrôleur  |   |   |   |
|   |   |   |   |

***

# Adressage DMX des LEDs

...
# Trame DMX

![trame DMX part 1](https://imgdb.net/images/6367.png)
![trame DMX part 2](https://imgdb.net/images/6368.png)

La séquence entière d'initialisation de la trame DMX fait 38 bits :

|Break |MAB|Start Bit|Octet nul|Stops Bits  |MTBF|
|---   |---|---      |---      |---         |--- |
| 22   | 2 |   1     | 8       |   2        |  1 |

Chaque channel fait 12 bits :

|Start Bit |Data |Stops Bits  |MTBF|
|---       |---  |---         |--- |
|   1      | 8   |   2        |  1 |

Nous avons 4 channels de 8 bits / LED (RVB + White).  
Nous mettrons 50 LEDs, ce qui, pour un univers, donne :
> 38 bits (initialisation)  + 50 LEDs * 4 channels * 12 bits (data) = 638 bits / frame



***

# Trame Art-Net

***

# Programmation / paramétrage des switchs réseaux

***
# Dimensionnements

## Electrique
* LEDs
* Boîtier ethernet -> DMX
* Switchs

L=> [Tableau] | Composant | Nombre | Volt | Ampère | Puissance unitaire | Puissance totale |

***

# Bibliographie
Projet
* [Les switchs peuvent être une interface de vitesse entre une entrée rapide et plusieurs sorties lentes](https://networkengineering.stackexchange.com/questions/28810/switching-mix-of-ethernet-speeds)
* [Présentation des différentes catégories de switchs et de leurs fonctionnalités / utilités respectives](https://www.cisco.com/c/en/us/solutions/small-business/resource-center/networking/understanding-the-different-types-of-network-switches.html)
* [Documentation d'introduction pour les trames DMX](https://www.erm-automatismes.com/d0000C5-presentation-du-bus-dmx.pdf)
* [Documentation complémentaire sur le DMX](https://www.lelectronique.com/ressource/dossier/le-protocole-dmx512-9.html)
* [Analyse d'une trame Art-Net](http://bac.sen.avp.st-gab.over-blog.com/article-analyse-de-la-trame-artnet-98857585.html)
* [Spécification de l'Art-Net](http://artisticlicence.com/WebSiteMaster/User%20Guides/art-net.pdf)

Documentation
* [Générateur de tableaux en Markdown](https://www.tablesgenerator.com/markdown_tables#)
* [Hébergement d'images](https://fr.imgbb.com/)

Outils
* [Correcteur orthographique](http://www.reverso.net/orthographe/correcteur-francais)
* [Correcteur orthographe / grammaire / ponctuation](https://www.scribens.fr/)
