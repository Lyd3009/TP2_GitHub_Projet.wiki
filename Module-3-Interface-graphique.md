# Nom du module : Interface graphique

## Objectif du module
Ce module gère l’affichage visuel du jeu à l’aide de la bibliothèque `turtle`.  
Il affiche la carte, les pays trouvés et interagit avec l’utilisateur à travers une interface graphique simple et intuitive.

## Responsable
- **Nom :** Chiemaa 
- **Rôle dans le projet :** Conception et développement de l’interface graphique.

## Composants / fichiers concernés
**Fichiers Python :**
  - `main.py`
  - `country.py`
**Ressources utilisées :**
  - `map.gif` (image utilisée comme fond de carte)
**Librairies Python utilisées :**
  - `turtle`
  - `pandas`

## Fonctionnement
L’interface graphique repose sur le module `turtle` :
- La fenêtre principale (`screen`) affiche une carte (`map.gif`) et interagit avec le joueur.
- Une boîte de dialogue (`textinput`) permet à l’utilisateur de saisir le nom d’un pays.
- Les pays devinés sont affichés directement sur la carte grâce à la méthode `display_country()` du module `Country`.
- Le système met à jour l’écran en temps réel selon les réponses de l’utilisateur.

Cette interface assure la liaison entre les interactions utilisateur et la logique du jeu (lecture et enregistrement des données).

## Lien vers le code source
[Voir le code sur GitHub](https://github.com/Lyd3009/TP2_GitHub_Projet/blob/main/main.py)
