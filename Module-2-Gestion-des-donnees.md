# Nom du module : Gestion des données

## Objectif du module
Ce module gère la collecte, la vérification et l’enregistrement des données relatives aux pays devinés dans le jeu.  
Il lit les coordonnées géographiques depuis un fichier CSV, enregistre les pays trouvés et sauvegarde ceux qui ne sont pas devinés.

## Responsable
- **Nom :** Rania
- **Rôle dans le projet :** Développement et intégration du module de gestion des données.

## Composants / fichiers concernés
**Fichiers Python :**
  - `main.py`  
  - `country.py`
 **Ressources utilisées :**
  - `coordinates.csv` (liste des pays et coordonnées)
  - `score/non_guessed_countries.csv` (fichier généré automatiquement)
  - `map.gif` (image de fond pour la carte)
**Librairies Python utilisées :**
  - `turtle`
  - `pandas`

## Fonctionnement
Le module lit un fichier CSV contenant les coordonnées de chaque pays.  
Lorsque l’utilisateur saisit un nom de pays correct, ses coordonnées sont récupérées depuis le CSV et transmises au module `Country` pour affichage sur la carte.  
Le programme enregistre également les pays non trouvés dans un fichier `non_guessed_countries.csv` lors de la sortie du jeu.

##  Lien vers le code source
[Voir le code sur GitHub](https://github.com/Lyd3009/TP2_GitHub_Projet/blob/main/main.py)

---


