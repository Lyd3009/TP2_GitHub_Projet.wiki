# Nom du module : Classe Country

##  Objectif du module
Le module **`Country`** définit une classe Python responsable de l’affichage des **pays arabes** sur la carte du jeu.  
Il permet de **positionner** et **afficher le nom d’un pays** sur la carte lorsque le joueur le devine correctement.

## Responsable
- **Nom :** Lydia 
- **Rôle dans le projet :** Développement du module `Country`, création de la classe et gestion de l’affichage des pays sur la carte.

##  Composants / fichiers concernés
- Fichier Python : `country.py`  
- Ressources utilisées : dépend du module principal (`map.gif`)  
- Librairies Python utilisées : `turtle`

##  Fonctionnement
- La classe `Country` hérite de la classe `Turtle` (bibliothèque graphique standard de Python).  
- Lorsqu’un pays est deviné correctement, le module :
  1. Positionne la tortue sur les coordonnées `(x, y)` correspondant au pays.  
  2. Dessine un **cercle rouge** pour marquer la position.  
  3. Affiche le **nom du pays** à cet emplacement sur la carte.  
- Le module interagit avec `main.py`, qui appelle la méthode `display_country()` pour afficher chaque pays trouvé.  

##  Lien vers le code source
[Voir le code complet du module `Country` sur GitHub](https://github.com/Lyd3009/TP2_GitHub_Projet/blob/main/country.py)
[map.gif](https://github.com/Lyd3009/TP2_GitHub_Projet/blob/main/map.gif)


