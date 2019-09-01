### Description :

42lux est un système capable d'afficher un flux d'image sur un mur de LEDs autour de 42. Le système devra également récupérer des inputs de téléphone via le wifi (potentiellement plusieurs en même temps). Le système fera tourner un ensemble minimaliste de librairies type SDL2 pour exécuter des jeux. Le système pourra également jouer une vidéo. Dans l’idéal, il rediffuserait un flux audio via le wifi sur des téléphones.

### caractéristique globale :

| caractéristique | valeur |
|--- |---|
| fréquence de rafraichissement | 111 Hz |
| espassement des leds | 10 cm |
| dimentions heuteur | 10 m |
| dimentions longeur | 140 m |
| nombre de leds | 140 000 |
| puissance lux de 1 led | ?? |
| puissance W de 1 led | 1 W |
|  |  |

### composants:
| fonction | reference |  performance  | nombres |
|---|---|---|---|
| led 1  |   |   |   |
| led 2  |   |   |   |
| serveur  |   |   |   |
| switch  |   |   |   |
| structure  |   |   |   |
|   |   |   |   |
| ...  | ...  | ...  | ...  |
|   |   |   |   |
| boitier alimentation  |   |   |   |
| microcontroler  |   |   |   |
|   |   |   |   |

***

### addressage DMX

...
### tram DMX

![trame dmx part 1](https://imgdb.net/images/6367.png)
![trame dmx part 2](https://imgdb.net/images/6368.png)

toute la sequence d'initialisation de la trame dmx fait donc 38 bits:

|Break |MAB|start bit|octet nul|bits de stop|MTBF|
|---   |---|---      |---      |---         |--- |
| 22   | 2 |   1     | 8       |   2        |  1 |

puis chaque channel fait 12 bit:

|Start Bit |data |bits de stop|MTBF|
|---       |---  |---         |--- |
|   1      | 8   |   2        |  1 |

Nous avons 4 channel de 8 bits par led. Donc dans un univers nous metterons 50 led ce qui donne:
> 38bit(initialiation)  + 50 led * 4 chanel * 12bit(data) = 638 bits par frame

***

### tram art-net

***

### programation/parmetrage des switch reseaux

***


***

### biblio :
projet:
* [les switch peuvent etre une interface de vitesse entre une entré rapide et plusieurs sortie lente](https://networkengineering.stackexchange.com/questions/28810/switching-mix-of-ethernet-speeds)
* [presentation des differentes categorie de switch et leurs fonctionalité/utilité respective](https://www.cisco.com/c/en/us/solutions/small-business/resource-center/networking/understanding-the-different-types-of-network-switches.html)
* [doc d'intro pour les tram dmx](https://www.erm-automatismes.com/d0000C5-presentation-du-bus-dmx.pdf)
* [autre doc sur le dmx](https://www.lelectronique.com/ressource/dossier/le-protocole-dmx512-9.html)
[annalyse d'une trame artnet](http://bac.sen.avp.st-gab.over-blog.com/article-analyse-de-la-trame-artnet-98857585.html)
* [specification de l'art-net](http://artisticlicence.com/WebSiteMaster/User%20Guides/art-net.pdf)

documentation:
* [generateur de tableau en markdown](https://www.tablesgenerator.com/markdown_tables#)
* [hebergement d'image](https://fr.imgbb.com/)
