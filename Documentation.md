# Documentation Technique


## Structure des fichiers
- [main.py](https://github.com/Lyd3009/TP2_GitHub_Projet/blob/main/main.py) → Fichier principal du jeu (boucle de jeu, interface graphique, saisie utilisateur)
- [country.py](https://github.com/Lyd3009/TP2_GitHub_Projet/blob/main/country.py) → Classe Country héritant de Turtle pour afficher le nom et la position du pays
- [coordinates.csv](https://github.com/Lyd3009/TP2_GitHub_Projet/blob/main/coordinates.csv)→ Coordonnées (x, y) de chaque pays
- [map.gif](https://github.com/Lyd3009/TP2_GitHub_Projet/blob/main/map.gif) → Image de fond affichée comme carte


## Fonctionnement
1. L’utilisateur saisit le nom d’un pays.  
2. Si le nom est correct, le programme récupère ses coordonnées dans coordinates.csv.  
3. La classe Country affiche le nom sur la carte à cette position.  
4. À la fin, un fichier score/non_guessed_countries.csv est généré avec les pays non trouvés.