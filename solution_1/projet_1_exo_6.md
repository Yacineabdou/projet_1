![tety](../img/Capture%20d’écran%202025-10-02%20à%2005.05.57.png)

- mkdir yacine : La commande "mkdir" pour crée le dossier "yacine".
- cd yacine : La commande "cd" pour me déplacer dans le dossier "yacine".
- touch banque.txt sante.txt .mdp : La commande "touch" permet de crée un fichier, mais là ce pour crée trois fichiers et le dernier fichier est fichier cacher grâce a son au point "." qui le précéde.
- echo "Relevé bancaire janvier" > banque.txt : La commande "echo" affiche la chaîne de caractères qui la suit sur la sortie standard, mais là au lieu de l'afficher à la sortie standard il le redirection dans le fichier "banque.txt" grâce à ">" (appeler opérateur de redirection).
- cat banque.txt : "cat" pour afficher le contenue d'un fichier, là c'était pour afficher le contenue du fichier "banque.txt".
- echo "Vaccination complète" > sante.txt : la même chose que pour le banque.txt.
- ls -a : "ls" pour lister les élément d'un repertoire, "-a" (all) elle modifie le comportement par défaut de ls pour forcer l'affichage de tous les fichiers, y compris ceux qui sont considérés comme caché parce que leur nom commence par un point "."
- mv sante.txt medical.txt : La commande "mv" pour renommer le fichier "sante.txt" en "medical.txt".
- mkdir documents && mv banque.txt medical.txt documents : La commande "mkdir" qui permet de crée le sous-dossier "documents", la commande "mv" pour déplacer "banque.txt" et "medical.txt" dans "documents".
- ls documents : La commande "ls" permet de lister les éléments du "document".
- rm .mdp : La commande "rm" pour supprimer un dossier, "rm .mdp" supprime le dossier cacher du répertoire.
- ls -a : La commande "ls" permet de lister les éléments d'un répertoire, "-a" (all) elle modifie le comportement par défaut de ls pour forcer l'affichage de tous les fichiers, y compris ceux qui sont considérés comme caché parce que leur nom commence par un point "."