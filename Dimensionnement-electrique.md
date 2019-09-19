### sommaire de la page:
* [dimensionnement du réseau élèctrique](https://github.com/nipal/42lux_doc/wiki/Dimensionnement-electrique/_edit#dimensionnement-du-r%C3%A9seau-%C3%A9lectrique)
    * calcul de la consommation d'énergie
        * calcul du nombre de chaque élément 
        * conversion watt en ampère * volte
    * calcule de résistance d'un câble
    * étude des différentes alimentations
* formule de base
* liens de biblio
---


# dimensionnement du réseau électrique
Le but c'est de pouvoir définir tout le réseau électrique du projet. Donc d'evaluer la consomation, chsoir les alimentation en fonction, choisir la taille des cable, donner une estimation du coup
 ## calcul de la consommation d'énergie
   ### calcul du nombre de chaque élément 
   ### conversion watt en ampère * volte
 ## calcule de résistance d'un câble
 ## étude des différentes alimentations
# formule de base
# liens de biblio

****
****

# Dimensionnement électrique

## Dénombrement :
calcul des unités :
* La surface de la façade: 1600 m^2. Avec 100 LED par m^2 on obtient 160 000 LED en tout.
* Il y a 50 LED par univers et 8 univers DMX par boitier. Il y a 400 LED par boitier. Ça fait 400 boitiers
* Avec des Switch de 24 ports on a besoin de 17 Switch pour tout couvrir. Il faudra aussi un Switch pour les relier tous
* On ne va avoir qu’un seul serveur


|objet                    |unités   |consommation unitaire|consommation totale|
|---                      |---      |---                  |---                |
| LED                     | 160 000 | 1.6 W               | 256 000 W         |
| boitier Ethernet => DMX | 400     | 1.3 W               | 500 W             |
| Switch                  | 20      | 13 W                | 260 W             |
| serveur                 | 1       | 1000 W              | 1000 W            |

Les LED représente 99.93 % de l'énergie utiliser. Donc le reste sur le plan énergétique sera négligeable.

Pour dimensionner la taille des câbles, il faut connaitre :
* la résistance des câbles.
* la quantité de courant qui le traverse.
* une perte de tension maximal acceptable.

##geometrie de la structure :

L'écran fait 140 m de long et 10 mètres de haut.

Le prix d'un câble au mètre est proportionnel à sa surface de section alors que la résistance est proportionnelle à la longueur du câble, mais inversement proportionnel a la section du câble :
![formule de resistance d'un fil electrique](https://f5zv.pagesperso-orange.fr/RADIO/RM/RM23/RM23B/RM23B01a.gif)


il y a aussi la loi circuit

 <== les transformateurs : combien quel (puissance) ou