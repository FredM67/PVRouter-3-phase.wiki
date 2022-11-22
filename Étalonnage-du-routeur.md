Étant donné qu'en triphasé, le routeur calcule la somme algébrique des puissances instantanées sur chaque phase, il faut que les mesures soient aussi précises que possible.

Les composants électroniques ne sont jamais parfaits. Ils ont chacun des caractéristiques données accompagnées d'une tolérance. Les tolérances classiques sont de 5 ou 10%.
Il convient donc d'étalonner chaque ligne de mesure afin que la somme finale soit la plus juste possible.

> **Pré-requis** : les pinces doivent être installées sur chaque phase correspondante par rapport à l'alimentation du routeur.
Pour plus de détails, merci de consulter cette [page](https://github.com/FredM67/PVRouter-3-phase/blob/main/docs/HowToInstall.pdf).

# Principe de base
Cet étalonnage peut être réalisé selon plusieurs méthodes, selon que l'on possède ou non certains appareils de mesure (ampèremètre, wattmètre, voltmètre).

Pour **simplifier la procédure**, peu importe la méthode utilisée, il faudra veiller, si possible, à avoir une **consommation constante pendant la phase d'étalonnage** (brancher par exemple un radiateur électrique, une bouilloire, et débrancher tout le reste, y compris votre/vos système(s) de production d'électricité). L'utilisation d'un appareil **purement résistif**, donc sans ventilateur ni autre chose qu'une résistance, simplifiera grandement l'étalonnage.

## Méthode avec le compteur de distribution
Cette méthode ne nécessite aucun appareil de mesure, mais n'est pas la rapide à réaliser.

La plupart des compteurs génèrent un flux d'impulsions optiques pour montrer le taux auquel l'énergie est consommée. En installant une pince ampèremétrique (CT, pour Current Transformer) autour de l'un des câbles d'alimentation entrants et en exécutant le logiciel approprié sur le matériel testé, un flux similaire d'impulsions optiques peut être généré.

Le débit du flux d'impulsions pour le matériel testé peut être ajusté en modifiant la valeur `f_powerCal` correspondante. Lorsque les deux flux d'impulsions sont synchronisés, un étalonnage correct a été réalisé.

Il est possible également de relever la consommation affichée par le compteur sur la phase en cours d'étalonnage. Il faudra alors faire correspondre la puissance affichée par le routeur dans le _Moniteur Série de l'Arduino IDE_ avec celle affichée par le compteur. D'où l'intérêt de ne pas avoir d'appareils qui vont se mettre en routeur sporadiquement (réfrigérateur, ...).

L'affichage dans le Moniteur Série se présente de comme ceci :  
```
1797.67, P:-21, P1:368, P2:-113, P3:-276, V1:233.24, V2:233.82, V3:233.84, (minSampleSets/MC 32, #ofSampleSets 8014)
1793.61, P:-18, P1:367, P2:-110, P3:-275, V1:233.46, V2:233.93, V3:233.99, (minSampleSets/MC 32, #ofSampleSets 8013)  
1780.56, P:-18, P1:374, P2:-116, P3:-276, V1:233.09, V2:233.53, V3:233.67, (minSampleSets/MC 32, #ofSampleSets 8014)  
1804.21, P:-24, P1:371, P2:-118, P3:-277, V1:233.04, V2:233.48, V3:233.55, (minSampleSets/MC 32, #ofSampleSets 8015)
```
`P1`, `P2`, `P3` représentent les puissances moyennées sur 5 secondes sur chaque phase. `P` est la puissance totale moyenne totale sur 5 secondes.  
Si j'étalonne la phase L1, alors P1 devra afficher la même valeur que celle affichée par le compteur pour cette même phase.

En triphasé, il faudra répéter l'opération sur chacune des phases.  
Une ligne de mesure comprend **TOUS** les composants en partant de la pince jusqu'au convertisseur analogique du microcontrôleur.  
**Chaque pince devra alors être marquée pour savoir à quelle ligne elle correspond**.

## Méthode avec un appareil de mesure annexe
Cette méthode nécessite un appareil de mesure, type wattmètre ou un autre compteur.

> **ALERTE SÉCURITÉ** : Potentiellement, selon l'appareil utilisé, il faudra modifier le câblage électrique. Avant toutes manipulations, il est impératif de couper l'alimentation au tableau électrique et de vérifier à l'aide d'un testeur de tension l’absence effective de tension.  
Dans le doute, couper le disjoncteur principal.
