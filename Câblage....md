# Câblage de la carte-mère du routeur
Il n'est pas strictement nécessaire d'alimenter le routeur via un disjoncteur tétrapolaire, étant donné que chaque entrée est déjà protégée par un fusible de 100mA.

Cependant, il est quand-même conseillé d'utiliser un disjoncteur tétrapolaire dédié. Il fera aussi office d'interrupteur pour éteindre le routeur pendant une période d'abscence par exemple.

Le schéma est [ici](https://github.com/FredM67/PVRouter-3-phase/blob/main/docs/Carte-m%C3%A8re.pdf).

# Câblage des cartes de sortie TRIAC (courant haché)
> Les cartes de sorties sont électriquement indépendantes les uns des autres. Elles sont aussi totalement indépendantes de l'alimentation du routeur.

> Il est **obligatoire** de câbler chaque sortie en aval d'un disjoncteur monophasé dédié, ou le cas échéant d'un disjoncteur tripolaire ou tétrapolaire dédié.
> Le disjoncteur devra être calibré à **20A maximum**.

> Chaque sortie peut accepter une **charge de 3kW**, compte-tenu de la taille des dissipateurs thermiques utilisés. Dans la mesure du possible, installer le routeur et/ou les boitiers de sortie dans un endroit frais, ventilé, à l'abri du soleil, en laissant quelques centimètres autour des dissipateurs.

> **ATTENTION** :
> Les appareils branchés sur les cartes de sortie TRIAC doivent être **100% résistifs**, c'est-à-dire qu'**aucun composant électronique** quel qu'il soit ne doit se trouver entre la carte de sortie et la résistance finale.

## Câblage pour appareil monophasé
Dans cette configuration, on utilisera **1 sortie** du routeur.

Plusieurs variantes sont regroupées [ici](https://github.com/FredM67/PVRouter-3-phase/blob/main/docs/HowToInstall.pdf).

## Câblage pour appareil triphasé

### Appareil triphasé sans neutre
Dans cette configuration, on utilisera **2 sorties** du routeur.

#### Thermostat mécanique triphasé et contacteur HC/HP
Le schéma est [ici](https://github.com/FredM67/PVRouter-3-phase/blob/main/docs/Thermostat_tri_HC.pdf)

#### Carte ACI triphasée et contacteur HC/HP
Le schéma est [ici](https://github.com/FredM67/PVRouter-3-phase/blob/main/docs/CarteACI_tri_HC.pdf)


### Appareil triphasé avec neutre
Dans cette configuration, on utilisera **3 sorties** du routeur.

Schéma à venir...

# Câblage des sorties-relais (sortie tout-ou-rien)
> Le relais situé sur les cartes-relais utilisé est donné pour 10A ampères en 250V. Je déconseille **très fortement** d'utiliser ces relais pour commuter des charges.
> Il est **très fortement** conseillé d'utiliser ces relais pour commander un autre relais prévu commuter de plus forts ampérages (commutateur Jour/Nuit par exemple).

Ce type de sortie est adéquate pour tout type d'appareil, qu'il contienne de l'électronique ou pas. Typiquement, on utilisera une sortie-relais pour commuter une pompe à chaleur, une borne de recharge pour véhicule électrique, ...

Schéma à venir...

# Câblage autres routeurs
Ces routeurs, type *eddie*, *Solic 200*, *PV Mate*, ... ne disposent pas de circuits indépendants.
La ou les sorties sont alimentées via l'alimentation du routeur lui-même.

Vous trouverez [ici](https://github.com/FredM67/PVRouter-3-phase/blob/main/docs/CarteACI_Mono_Autre_Routeur.pdf) le schéma de câblage pour un chauffe-eau avec carte ACI monophasée.

Dans tous les cas, se référer à la documentation fournie (ou pas) du routeur en question !