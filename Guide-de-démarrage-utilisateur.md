Voici le Guide de démarrage utilisateur du sujet du sujet A.

# Pré installation

1. Il vous faudra Node.Js sur votre ordinateur, il est disponible sur [ce lien](https://nodejs.org/en/download)
2. Il faudra ensuite cloner l'actuel dépôt GitHub pour pouvoir accéder au projet [(Plus d'informations)](https://docs.github.com/fr/repositories/creating-and-managing-repositories/cloning-a-repository)
3. Entrer avec votre invite de commande dans le répertoire du projet
4. Ensuite il vous faudra mettre à jour le projet avec la commande suivante (**dans le dossier Parseur**) : `npm install`

# Démarrage de l'application

1. Il faut démarrer l'application avec la commande suivante : `node Parseur/caporalCli.js start`
2. Puis vous devrez initialiser l'application en _parsant_ un fichier `.cru` comme l'exemple suivant. Exemple : `parseFile Parseur/valideEdt.cru`

# Utilisation de l'application
Vous pouvez dès à présent utiliser l'application !
Voici la liste de l'ensemble des commandes disponibles :

### Help
Affichage l'ensemble des commandes possibles dans l'application et leurs utilités
Commande : `help`

***

### Capacité Max d'une salle donnée
Permet d'afficher la capacité qu'une salle dispose en la mettant en paramètre.
Commande : `capaciteMax <ROOM_ID>`

***

### Récupérer les salles pour un cour donné
Permet d'afficher toutes les salles pour un cour donné.
Commande : `sallesCours <COUR>`

***

### Savoir quand une salle donnée est disponible
Permet d'afficher les disponibilités d'une salle.
Commande : `dispoSalle <COUR>`

***

Vous pouvez aussi ajouter 2 paramètres supplémentaires permettant d'indique une heure de début et une heure de fin (par défaut 8:00 à 20:00)
Commande : `dispoSalle <COUR> <HEURE_DEBUT> <HEURE_FIN>`
Format des heures : (HH:MM) 

***

### Savoir les salles disponibles
Permet d'afficher l'ensemble des salles disponibles pour un jour de la semaine donné, une heure de début et une heure de fin.
Commande : `sallesDispo <JOUR DE LA SEMAINE> <HEURE DE DEBUT> <HEURE DE FIN>`
Format du jour : (L, MA, ME, J, V, S, D)
Format des heures : (HH:MM) 


***

### Voir le classements des salles en fonction de leur capacité
Permet d'afficher un classement de l'ensemble des salles en fonction de leur capacité.
Commande : `classementCapacite`

***

### Afficher un graphique qui affiche le nombre de fois qu'une salle est utilisé dans une semaine
Permet d'afficher dans une page HTML un graphique qui affiche le nombre de fois qu'une salle est utilisé dans une semaine.
Commande : `occupation`

***

### Générer une fichier iCalendar (.ics) en fonction d'un ou plusieurs cours donnés, et d'une date de début et d'une date de fin.
Génère un fichier iCalendar en prenant en compte différents cours entre une date de début et une date de fin.
Commande : `icalendar <DATE_DEBUT> <DATE_FIN> <LISTE DES COURS>`
Format des dates : AAAA-MM-JJ

***

### Analyser un fichier CRU (.cru)
Permet d'analyser un fichier CRU pour pouvoir l'exploiter par la suite avec les commandes ci-dessus.
Commande : `parseFile <FILE_PATH>`

***

### Voir l'ensemble des données
Affiche l'ensemble des données du dernier fichier analysé.
Commande : `showData`

***

### Quitter
Permet de quitter l'application.
Commande : `exit`
