![tety](../img/Capture%20d’écran%202025-10-01%20à%2021.31.56.png)

- touch .configuration : La commande "touch" pour crée un fichier et le point "." qui précéde le nom du fichier indique que vous été entrain de crée un fichier et la rendre cacher .
- ls -a : la commande "ls" pour lister le contenue d'un répertoire et l'option "-a" elle modifie le comportement par défaut de "ls" pour forcer l'affichage de tous les fichiers, y compris ceux qui sont considérés comme "cachés" parce que leur nom commence par un point.
- mkdir -p creations/crayons : "mkdir" toujours pour crée des répertoires, l'option "-p" indique à mkdir de créer le dossier d'abord (s'il n'existe pas). ici c'est pour crée l'arborescence c'est-à-dire le dossier "creations" est crée d'abord et vas contenir le sous-dossier "crayons"
- cd creations/crayons : La commande "cd" pour déplacer d'un répertoire à un autre "creations/crayons" indique le chemin pour accéder directement au sous-dossier qui se trouve dans "creations"
- touch couleurs.txt : La commande "touch" pour crée un fichier donc ici c'était pour crée un fichier "couleurs.txt"
- mv couleurs.txt colors.txt : La commande "mv" Déplace un fichier du premier emplacement spécifié vers le second, les emplassements sont indiqueés sous forme de chemins d'accès, techniquement, le fichier est déplacé, mais en pratique, cette commande le renomme. Donc le fichier "couleurs.txt" à été renommer en "colors.txt "
- cd .. : La commande "cd" pour me déplacer d'un répertoire à un autre, les deux point ".." indique que je me déplace vers le répertoire parent, donc je remonte dans "creations".
- touch gomme.txt : La commande touch pour crée un fichier "gomme.txt" dans "creations"
- mv gomme.txt crayons : La commande "mv" pour déplacer le "gomme.txt" dans le dossier "crayons".
- cd .. : permet de remonter vers le répertoire parent (quitter le répertoire creations pour remonter vers mon répertoire personnel).