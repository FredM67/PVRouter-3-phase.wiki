Étant donné qu'en triphasé, le routeur calcule la somme algébrique des puissances instantanées sur chaque phase, il faut que les mesures soient aussi précises que possible.

Les composants électroniques ne sont jamais parfaits. Ils ont chacun des caractéristiques données accompagnées d'une tolérance. Les tolérances classiques sont de 5 ou 10%.
Il convient donc d'étalonner chaque ligne de mesure afin que la somme finale soit la plus juste possible.

> **Pré-requis** : les pinces doivent être installées sur chaque phase correspondante par rapport à l'alimentation du routeur.
Pour plus de détails, merci de consulter cette [page](https://github.com/FredM67/PVRouter-3-phase/blob/main/docs/HowToInstall.pdf).

# Principe de base
Cet étalonnage peut être réalisé selon plusieurs méthodes, selon que l'on possède ou non certains appareils de mesure (ampèremètre, wattmètre, voltmètre).

## Méthode avec le compteur de distribution
Cette méthode ne nécessite aucun appareil de mesure, mais n'est pas la rapide à réaliser.

La plupart des compteurs génèrent un flux d'impulsions optiques pour montrer le taux auquel l'énergie est consommée. En installant une pince ampèremétrique (CT, pour Current Transformer) autour de l'un des câbles d'alimentation entrants et en exécutant le logiciel approprié sur le matériel testé, un flux similaire d'impulsions optiques peut être généré.

Le débit du flux d'impulsions pour le matériel testé peut être ajusté en modifiant la valeur `f_powerCal` correspondante. Lorsque les deux flux d'impulsions sont synchronisés, un étalonnage correct a été réalisé.

Pour **simplifier la procédure**, il faudra veiller, si possible, à avoir une **consommation constante pendant la phase d'étalonnage** (brancher par exemple un radiateur électrique, une bouilloire, et débrancher tout le reste). L'utilisation d'un appareil **purement résistif**, donc sans ventilateur ni autre chose qu'une résistance, simplifiera l'étalonnage.

Il est possible également de relever la consommation affichée par le compteur sur la phase en cours d'étalonnage. Il faudra alors faire correspondre la puissance affichée par le routeur dans le _Moniteur Série de l'Arduino IDE_ avec celle affichée par le compteur. D'où l'intérêt de ne pas avoir d'appareils qui vont se mettre en routeur sporadiquement (réfrigérateur, ...).

En triphasé, il faudra répéter l'opération sur chacune des phases.  
Une ligne de mesure comprend TOUS les composants en partant de la pince jusqu'au convertisseur analogique du microcontrôleur. Chaque pince devra alors être marquée pour savoir à quelle ligne elle correspond.