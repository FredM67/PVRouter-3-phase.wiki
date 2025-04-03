Un chauffe-eau ACI est équipé d'un système de protection spécifique de sa cuve : le système ACI.  
Ce système est composé de 2 platines électroniques:
* la **platine de puissance** qui existe en version monophasée ou triphasée.
* la **platine principale** qui est commune, que l'on soit en monophasé ou en triphasé. Elle est située en dessous de la platine de puissance, est alimentée par cette dernière et contrôle en retour l'alimentation des résistances en fonction de la température choisie. C'est aussi cette platine qui gère la protection de la cuve du chauffe-eau.

Lorsque l'on veut installer un routeur, il sera nécessaire que la platine de puissance soit alimentée par une **phase permanente**, ce qui exclue donc que la platine de puissance soit branchée en aval du ou des sorties du routeur.

Les sorties du routeur devront être intercalées entre la sortie de la platine de puissance (connecteur blanc d'où sortent 5 fils, dans l'ordre un rouge, une bleu, un rouge, un bleu et un rouge) et les résistances du chauffe-eau.

> **ATTENTION** :
> je déconseille vivement à quiconque de modifier **physiquement** la platine de puissance. Cela peut être dangereux, c'est une **opération irréversible**, et dans tous les cas, il n'y aura plus **aucune garantie**.

# Version monophasée
Il existe 2 versions de carte ACI monophasée. Techniquement parlant, elles sont équivalentes, seuls l'aspect et certains composants sont différents.

## Version KITABLE
La platine de cette version est en général verte. On la reconnaît notamment au connecteur blanc qui a 5 pôles.

![Platine de puissance monophasée KITABLE](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/carte-puissance-mono-verte-chauffe-eau-aci.jpg)

Le schéma se trouve [ici](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/sch%C3%A9ma%20ACI%20mono.jpg).

### Routeur Mk2PVRouter et similaires
Ces routeurs (mono ou tri) disposent de plusieurs circuits électriques indépendants :
* alimentation du routeur
* alimentation de la ou les charge(s).

#### Modification à effectuer pour brancher la sortie du routeur
> **ALERTE SÉCURITÉ : Avant toutes manipulations sur l’appareil, il est impératif de couper l'alimentation de votre chauffe‑eau électrique au tableau électrique et de vérifier à l'aide d'un testeur de tension l’absence effective de tension aux bornes de la platine de puissance.  
Dans le doute, couper le disjoncteur principal.**

Détail de la zone connecteur P3:  
![Détail de la sortie de la carte de puissance](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/961b50d8-f7a0-4ff3-966e-446915d3f5a0.jpg)

> Il conviendra de vérifier que la carte de puissance est alimentée _dans le bon sens_, c'est à dire que **phase** et **neutre** correspondent.  
Sur la photo ci-dessus, la phase et le neutre sont branchés correctement.

Pour câbler la sortie du routeur monophasé/triphasé, il conviendra de couper les 3 fils rouges aux endroits entourés en **jaune**.

Une fois que les 3 fils rouges ont été coupés, on "insérera" la sortie du routeur.  
Pour cela, nous aurons besoin de 2 borniers type WAGO avec au moins 4 pôles chacun :
* dans le premier, en sortie de platine de puissance, nous y insérerons les 3 fils rouges provenant du connecteur blanc, ainsi qu'un nouveau fil (n'importe quelle couleur, ni bleu ni vert/jaune) qui sera branché à une borne du TRIAC.  
* dans le 2<sup>ème</sup> bornier, nous y insérerons les 3 fils rouges allant à la résistance, ainsi qu'un autre fil (n'importe quelle couleur, ni bleu ni vert/jaune) provenant de la 2<sup>ème</sup> borne du TRIAC.

Il conviendra de respecter les normes en vigueur :
* les rallonges de câble DOIVENT être de section minimale **$2.5mm^2$**
* il est vivement conseillé d'utiliser des borniers type "WAGO" et non des dominos "à l'ancienne" supportant **20A** minimum.
* ne pas étamer les extrémités dénudées. Les borniers WAGO sont prévus pour les fils souples avec ou sans embout serti.

Le schéma de câblage est [ici](https://github.com/FredM67/PVRouter-3-phase/blob/main/docs/HowToInstall.pdf).

### Routeurs type Arsun, eddi, Solic 200, PVMate, ...
Ces routeurs ne disposent que d'un seul circuit électrique.
La ou les charges est/sont alimentée(s) directement par le routeur.

#### Modification à effectuer pour brancher la sortie du routeur
> **ALERTE SÉCURITÉ : Avant toutes manipulations sur l’appareil, il est impératif de couper l'alimentation de votre chauffe‑eau électrique au tableau électrique et de vérifier à l'aide d'un testeur de tension l’absence effective de tension aux bornes de la platine de puissance.  
Dans le doute, couper le disjoncteur principal.**

Le schéma se trouve [ici](https://github.com/FredM67/PVRouter-3-phase/blob/main/docs/CarteACI_Mono_Autre_Routeur.pdf).

> **RAPPEL** :
> je déconseille vivement à quiconque de modifier **physiquement** la platine de puissance. Cela peut être dangereux, c'est une **opération irréversible**, et dans tous les cas, il n'y aura plus **aucune garantie**.

## Version NON KITABLE
La platine de cette version est en général bleue. Ici, le connecteur blanc n'a que 2 pôles.

[<img alt="Platine de puissance monophasée NON KITABLE" src="https://github.com/FredM67/PVRouter-3-phase/blob/main/img/carte-puissance-mono-non-kitable-aci.jpg" width="50%">](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/carte-puissance-mono-non-kitable-aci.jpg)

### Routeur Mk2PVRouter et similaires
Ces routeurs (mono ou tri) disposent de plusieurs circuits électriques indépendants :
* alimentation du routeur
* alimentation de la ou les charge(s).

#### Modification à effectuer pour brancher la sortie du routeur
> **ALERTE SÉCURITÉ : Avant toutes manipulations sur l’appareil, il est impératif de couper l'alimentation de votre chauffe‑eau électrique au tableau électrique et de vérifier à l'aide d'un testeur de tension l’absence effective de tension aux bornes de la platine de puissance.  
Dans le doute, couper le disjoncteur principal.**

Détail de la zone connecteur P3:  
![Détail de la sortie de la carte de puissance](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/carte-puissance-mono-non-kitable-aci_modif.jpg)

> Il conviendra de vérifier que la carte de puissance est alimentée _dans le bon sens_, c'est à dire que **phase** et **neutre** correspondent.  
Sur la photo ci-dessus, la phase et le neutre sont branchés correctement.

Pour câbler la sortie du routeur monophasé/triphasé, il conviendra de couper le fil bleu (souvent, les 2 fils qui sortent du connecteur P3 sont de la même couleur, en général bleus) à l'endroit entouré en **rouge**.

Une fois que le fil a été coupé, on "insérera" la sortie du routeur.  
Pour cela, nous aurons besoin de 2 borniers type WAGO avec au moins 2 pôles chacun :
* dans le premier, en sortie de platine de puissance, nous y insérerons le fil coupé provenant du connecteur blanc, ainsi qu'un nouveau fil (n'importe quelle couleur, ni bleu ni vert/jaune) qui sera branché à une borne du TRIAC.  
* dans le 2<sup>ème</sup> bornier, nous y insérerons le fil coupé allant à la résistance, ainsi qu'un autre fil (n'importe quelle couleur, ni bleu ni vert/jaune) provenant de la 2<sup>ème</sup> borne du TRIAC.

Il conviendra de respecter les normes en vigueur :
* les rallonges de câble DOIVENT être de section minimale **$2.5mm^2$**
* il est vivement conseillé d'utiliser des borniers type "WAGO" et non des dominos "à l'ancienne" supportant **20A** minimum.
* ne pas étamer les extrémités dénudées. Les borniers WAGO sont prévus pour les fils souples avec ou sans embout serti.

Le schéma de câblage est [ici](https://github.com/FredM67/PVRouter-3-phase/blob/main/docs/HowToInstall.pdf).

### Routeurs type Arsun, eddi, Solic 200, PVMate, ...
Ces routeurs ne disposent que d'un seul circuit électrique.
La ou les charges est/sont alimentée(s) directement par le routeur.

#### Modification à effectuer pour brancher la sortie du routeur
> **ALERTE SÉCURITÉ : Avant toutes manipulations sur l’appareil, il est impératif de couper l'alimentation de votre chauffe‑eau électrique au tableau électrique et de vérifier à l'aide d'un testeur de tension l’absence effective de tension aux bornes de la platine de puissance.  
Dans le doute, couper le disjoncteur principal.**

Le schéma se trouve [ici](https://github.com/FredM67/PVRouter-3-phase/blob/main/docs/CarteACI_Mono_Autre_Routeur.pdf).

> **RAPPEL** :
> je déconseille vivement à quiconque de modifier **physiquement** la platine de puissance. Cela peut être dangereux, c'est une **opération irréversible**, et dans tous les cas, il n'y aura plus **aucune garantie**.

# Version triphasée
![Platine de puissance triphasée](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/carte-puissance-triphase-chauffe-eau-aci.jpg)

Le schéma se trouve [ici](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/sch%C3%A9ma%20ACI%20tri.jpg).

Lorsque la platine de puissance est installée sur un chauffe-eau, elle se présente comme ceci:
![Platine de puissance triphasée in situ](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/c3620bbc-4015-474a-bf46-3d4c9a51c02c.jpg)

## Modification à effectuer pour brancher les sorties du routeur
> **ALERTE SÉCURITÉ : Avant toutes manipulations sur l’appareil, il est impératif de couper l'alimentation de votre chauffe‑eau électrique au tableau électrique et de vérifier à l'aide d'un testeur de tension l’absence effective de tension aux bornes de la platine de puissance.  
Dans le doute, couper le disjoncteur principal.**

Détail de la zone connecteur P3:  
![Détail de la sortie de la carte de puissance](https://github.com/FredM67/PVRouter-3-phase/blob/main/img/45df385b-920a-4481-9a2a-8a5a469650a1.jpg)

Le connecteur P3, sur le schéma, est entouré en **vert** sur la photo détaillée précédente.  
Pour câbler les 2 sorties du routeur triphasé, il conviendra de couper les 2 fils rouges aux endroits entourés en **jaune**.
> **ATTENTION** : la platine de puissance triphasé ne coupe que 2 phases, via les relais K2 et K4. En fonctionnement normal (température inférieure à la température de sécurité), les **relais K1 et K3 sont toujours fermés** (passants).

Une fois que les 2 fils rouges, à droite, et à gauche, ont été coupés, on "insérera" les sorties du routeur.

Le schéma se trouve [ici](https://github.com/FredM67/PVRouter-3-phase/blob/main/docs/CarteACI_tri_HC.pdf).

Il conviendra de respecter les normes en vigueur :
* les rallonges de câble DOIVENT être de section minimale **$2.5mm^2$**
* il est vivement conseillé d'utiliser des borniers type "WAGO" et non des dominos "à l'ancienne" supportant **20A** minimum.
* ne pas étamer les extrémités dénudées. Les borniers WAGO sont prévus pour les fils souples avec ou sans embout serti.
