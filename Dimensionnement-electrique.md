
### sommaire de la page :
* [dimensionnement du réseau électrique](https://github.com/nipal/42lux_doc/wiki/Dimensionnement-electrique#dimensionnement-du-r%C3%A9seau-%C3%A9lectrique)
    * [calcul de la consommation d'énergie](https://github.com/nipal/42lux_doc/wiki/Dimensionnement-electrique#calcul-de-la-consommation-d%C3%A9nergie)
    * [calcule de résistance d'un câble](https://github.com/nipal/42lux_doc/wiki/Dimensionnement-electrique#calcule-de-r%C3%A9sistance-dun-c%C3%A2ble)
    * [étude des différentes alimentations](https://github.com/nipal/42lux_doc/wiki/Dimensionnement-electrique#%C3%A9tude-des-diff%C3%A9rentes-alimentations)
* [formule de base](https://github.com/nipal/42lux_doc/wiki/Dimensionnement-electrique#formule-de-base)
* [liens de biblio](https://github.com/nipal/42lux_doc/wiki/Dimensionnement-electrique#liens-de-biblio) 
---


# dimensionnement du réseau électrique
Le but c'est de pouvoir définir tout le réseau électrique du projet. Donc d'évaluer la consommation, choisir les alimentations en fonction, choisir la taille des câbles, donner une estimation du cout.


 ## calcul de la consommation d'énergie

|objet                    |unités   |consommation unitaire|consommation totale|
|---                      |---      |---                  |---                |
| LED                     | 160 000 | 1.6 W               | 256 000 W         |
| boitier Ethernet => DMX | 400     | 1.3 W               | 500 W             |
| Switch                  | 20      | 13 W                | 260 W             |
| serveur                 | 1       | 1000 W              | 1000 W            |
| Totale                  | ---     | ---                 | 257 760 W          |

Les LED représentent 99.93 % de l'énergie utilisée. Donc les autres éléments sur le plan énergétique seront négligeables.
Le dimensionnement des câbles se fait en fonction des ampères qui transite ainsi que de la résistance du câble. On pourra déduire la perte de voltage associé ainsi que l'énergie perdue ou la chaleur dégager par le système.

* loi d'ohm : 
    *  ![u = r × i](https://wikimedia.org/api/rest_v1/media/math/render/svg/97c0b9d93dda991e235a265a4d0dc7120ae6a5b9)
* Formule de la puissance :
    * p = u × i = r × i × i = r × i^2
    * ![p = u × i = r × i × i](https://wikimedia.org/api/rest_v1/media/math/render/svg/691d5097200272fa79bbea4b6397255742953fb9)
    *  <=> i = p / u

avec :

|symbole| nom  | unité  |
| ---   | ---  | ---    |
|u      |volte | V      |
|r      |ohm   | Ω      |
|i      |ampère| A      |
|p      |watt  | W      |

Dans notre cas on obtient :

    256 000 W / 24 V   =  10 666 A    (avec le 24 V des LED)
    256 000 W / 230 V  =   1 113 A    (avec le 230 V du secteur)



 ## calcule de résistance d'un câble
![formule de résistance d'un câble electrique](https://f5zv.pagesperso-orange.fr/RADIO/RM/RM23/RM23B/RM23B01a.gif)

On va utiliser du cuivre.

Ce que l'on veut, c'est pourvoir déterminer la taille des câbles ainsi que  la géométrie de la structure.
* on se fixe une perte de tension maximal acceptable
* on définit combien de courant passera par un câble.
* on calcule l'échauffement du câble dû à la dissipation d'énergie
* on calcule la valeur maximale de la résistance du câble qui ne dépassera pas la chute de tension définie
* on calcule la section d'un câble ou de plusieurs câbles pour satisfaire la résistance maximale
    * résistance équivalente
        * ![formule des résistances équivalentes](https://wikimedia.org/api/rest_v1/media/math/render/svg/14907ddcfa80dc18befe099bf437e5d73a709f2e)

Quelques considérations pour le choix des câbles :
* le prix au mètre d'un câble dépend de sa section. (Donc de son poids)
* en régime continue, la résistance équivalente un groupe de câble de même section branchée en parallèles est égale à la résistance d'un câble avec une section égale à la somme des sections des câbles brancher en parallèle.
* en régime alternatif on voie apparaitre "l'effet de peau". Le courant se reparti uniquement dans la couche extérieure d'un tube. Pour 50 Hz le phénomène apparait avec un diamètre supérieur à 9,38 mm donc une section de 69.1 mm^2.

 ## étude des différentes alimentations

# liens de biblio