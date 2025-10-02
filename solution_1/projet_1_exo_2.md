![tety](../img/Capture%20d’écran%202025-10-01%20à%2019.46.03.png)

- mkdir conteneur : pour crée un dossier conteneur
- mkdir -p conteneur/voitures conteneur/ustensiles conteneur/electronique : Là c'était pour crée 3 sous-dossiers dans conteneur et l'option "-p" indique à mkdir de créer le dossier d'abord (s'il n'existe pas)
- ls : permet de lister tout les éléments du répertoire
- echo "benz, toyota, honda" > conteneur/voitures/mes_voitures.txt : echo est une commande qui affiche la chaîne de caractères qui la suit sur la sortie standard. Et ">" appelé l'opérateur de redirection, prend la sortie d'une commande et au lieu de l'envoyer à l'écran, il l'envoie vers un fichier. Et en fin la destination "conteneur/voitures/mes_voitures.txt" c'est le chemin vers le fichier dont je voulais crée.
- echo "cuillere, marmite, couteau" > conteneur/ustensiles/cuisine.txt : même procedure que le précédent.
- cat conteneur/ustensiles/cuisine.txt : permet de vérifier le contenue d'un fichier.
- ls -l conteneur : c'est pour lister les élément d'un répertoire et plus d'info.
- ls : pour lister simplement les élément du répertoire.