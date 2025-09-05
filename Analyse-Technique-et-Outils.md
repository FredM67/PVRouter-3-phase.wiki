# 📊 Analyse Technique et Outils

[![Français](https://img.shields.io/badge/🇫🇷%20Langue-Français-blue?style=for-the-badge)](Analyse-Technique-et-Outils) [![English](https://img.shields.io/badge/🌍%20Language-English-red?style=for-the-badge)](Technical-Analysis-and-Tools)

---

Cette section fournit un accès centralisé à tous les outils d'analyse avancés et à la documentation technique pour le projet PVRouter-3-phase.

## 🔄 Analyse du Filtrage EWMA/TEMA

### Documentation Complète
- **📖 [Analyse TEMA Complète](https://github.com/FredM67/PVRouter-3-phase/blob/main/analysis/ewma/TEMA_ANALYSIS_README.md)** - Documentation détaillée de l'implémentation Triple Exponential Moving Average (TEMA) et ses avantages pour l'immunité aux nuages
- **⚙️ [Guide de Réglage EWMA](https://github.com/FredM67/PVRouter-3-phase/blob/main/analysis/ewma/EWMA_TUNING_GUIDE.md)** - Guide complet pour le réglage des filtres EWMA selon différentes conditions météorologiques

### Aperçu Rapide
Le filtrage TEMA offre une excellente immunité aux fluctuations de puissance induites par les nuages tout en maintenant la réactivité du système. Cette approche multi-alpha supérieure permet d'ignorer les ombres passagères tout en réagissant aux vrais changements de production solaire.

## 🔋 Systèmes à Batterie

### Guide de Configuration
- **📖 [Guide de Configuration Batterie](https://github.com/FredM67/PVRouter-3-phase/blob/main/Mk2_3phase_RFdatalog_temp/BATTERY_CONFIGURATION_GUIDE.md)** - Configuration appropriée du seuil d'importation pour les systèmes à batterie

### Points Clés
Les systèmes à batterie nécessitent une configuration spécifique des seuils d'importation pour éviter les conflits entre le routeur PV et le système de gestion des batteries.

## 📊 Visualisations et Graphiques

### Graphiques d'Analyse Disponibles
Tous les graphiques sont disponibles dans le [dossier plots](https://github.com/FredM67/PVRouter-3-phase/tree/main/analysis/plots) :

- **Comparaison EMA, DEMA, TEMA** : Analyse complète des différents filtres
- **Analyse de Commutation des Relais** : Impact des filtres sur la fréquence de commutation
- **Comparaison TEMA Multi-Alpha vs Single-Alpha** : Performances des implémentations
- **Analyse des Systèmes à Batterie** : Seuils d'importation vs surplus

![Comparaison des Filtres](https://github.com/FredM67/PVRouter-3-phase/raw/main/analysis/plots/ema_dema_tema_comparison_extended.png)
*Comparaison complète de la réponse EMA, DEMA et TEMA aux motifs nuageux*

## 🔧 Scripts d'Analyse

### Outils Disponibles
- **[Scripts d'Analyse](https://github.com/FredM67/PVRouter-3-phase/tree/main/analysis/scripts)** - Scripts Python pour l'analyse de performance
- **[Visualisation des Motifs Nuageux](https://github.com/FredM67/PVRouter-3-phase/tree/main/Mk2_3phase_RFdatalog_temp/scripts)** - Outils de visualisation correspondant à l'implémentation de production

### Démarrage Rapide
```bash
# Prérequis
pip3 install matplotlib numpy

# Analyse complète des filtres
cd analysis/scripts
python3 ema_effectiveness_analysis_extended.py

# Comparaison TEMA
python3 tema_comparison.py
```

## 📖 Documentation Complète

### Point d'Entrée
- **🏠 [README Principal de l'Analyse](https://github.com/FredM67/PVRouter-3-phase/blob/main/analysis/README.md)** - Point d'entrée complet avec structure détaillée et instructions

### Support Multilingue
Toute la documentation est disponible en français et en anglais :
- Français (principal) : `.md`
- English : `.en.md`

## 🎯 Avantages Pratiques

### Pour les Installations Solaires
- 🌤️ **Immunité aux Nuages** : Ignore les ombres passagères tout en réagissant aux vrais changements
- ⚡ **Réactivité Optimale** : Équilibre parfait entre stabilité et temps de réponse
- 🔧 **Moins d'Usure** : Réduction drastique des commutations de relais

### Pour la Stabilité du Réseau
- 📊 **Transitions Lisses** : Flux de puissance stable vers le réseau
- 🎯 **Contrôle Précis** : Gestion optimale de la diversion d'énergie
- 🛡️ **Protection Matérielle** : Prolongation de la durée de vie des relais

---

> 💡 **Navigation** : Cette page fait partie du Wiki PVRouter-3-phase. Retour à la [page d'accueil](Home) ou consultez les autres sections de documentation.
