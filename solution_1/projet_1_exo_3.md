![tety](../img/Capture%20d’écran%202025-10-01%20à%2020.23.05.png)

- mkdir -p actualites/politique : "mkdir" pour crée des répertoire. "-p" indique à mkdir de créer le dossier actualites d'abord (s'il n'existe pas), puis de créer le sous-dossier politique à l'intérieur.
- cd actualites/politique : c'est pour accéder directement au sous-dossier qui se trouve à l'intérieur de actualites.
- mkdir elections : ici c'était pour créer un sous-dossier dans politique.
- cd election : encore une fois pour accéder au sous-dossier crée précédement .
- echo "Issoufou, Hama, Seini" candidats.txt : toujours dans politique, le fichier candidats.txt à été crée avec ce contenue et c'est echo qui me permet d'écrire dans ce fichier.
- cat candidats.txt : pour vérifier le contenue du fichier
- cd ../../ : pour remonter à deux niveau et revenier dans actualites 
- mkdir buzz : là c'est pour crée un sous-dossier dans actualites et en fin "ls" qui me permet de juste vérifier .