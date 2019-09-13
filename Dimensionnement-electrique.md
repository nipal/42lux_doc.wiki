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

Les LED représente 99.93 % de l'énergie utiliser. Donc le reste sur le plan énergétique sera négligeable.

Pour dimensionner le nombre et la taille des câbles, il faut connaitre la résistance des câble ainsi que la quantité de courant qui le travers(Ampère) ainsi qu'une perte de tension acceptable.

##geometrie de la structure:

L'écran fait 140 m de long et 10 mètres de haut.

 <== taille/nombre/longueur/largeur des câbles 230 V AC.
  L-> on donne la taille qui correspond aux critères établi 
 <== taille/largeur des câbles 24 V DC.
  L-> on donne la taille qui correspond aux critères établi 

Finalement j'ai vue sur "materielelectrique.com" que le ratio entre surface de section du cable et prix sont relativement constant. En gros le prix du cable et quasiement que indexer sur le poid du metal

 <== les transformateurs : combien quel (puissance) ou
