![tety](../img/Capture%20d’écran%202025-10-02%20à%2005.05.57.png)

- mkdir cli_tmp : La commande "mkdir" permet de crée un dossier, "mkdir cli_tmp" pour crée un dossier "cli_tmp"
- cd cli_tmp : La commande "cd" permet de déplacer d'un répertoire à un autre, "cd cli_tmp" déplacer d'un autre répertoire à "cli_tmp"
- touch je_suis_dans_tmp.txt : La commande "touch" permet de crée un fichier, "touch je_suis_dans_tmp.txt" ça cree un fichier dans "cli_tmp.
- touch in_cli_tmp.txt && mkdir in_cli_tmp : toujours dans "cli_tmp", "touch in_cli_tmp.txt" cree un fichier dans ce dossier, "mkdir in_cli_tmp" cree un sous-dossier dans ce même dossier.
- rm je_suis_dans_tmp.txt : "rm" permet de supprimer un fichier, "rm je_suis_dans_tmp.txt" supprimera le fichier "je_suis_dans_tmp.txt".
- cd .. : "cd" pour me rendre dans un autre dossier, ".." représente le répertoire parent. "cd .." me rend dans le répertoire parent.
- rm -r cli_tmp : permet de supprimer le dossier et tout c'est qu'elle contient, "-r" signifie que le système va entrer dans le dossier spécifié et supprimer tout ce qu'il contient avant de supprimer le dossier principal lui-même.
- mkdir grand_parent parent grand_frere grande_soeur ami connaissances : La commande "mkdir" permet de crée un dossier, donc c'est-à-dire ici c'est pour crée en une seule commande plusieurs dossiers.
- cd grand_frere : La commande "cd" pour me rendre dans le dossier "grand_frere".
- touch bachir : La commande "touch" pour crée un fichier," touch bachir" a était crée dans "grand_frere".
- mv bachir ../ami : "mv" pour déplacer un fichier de telle endroit à un telle endroit, "mv bachir ../ami" le fichier "bachir" a était déplacer vers le dossier "ami".
- cd .. : comme pour précédement.
- mv ami ./parent : pour déplacer le dossier "ami" dans un dossier "parent" qui se trouve dans le même dossier que "ami"
- pwd : La commende "pwd" elle affiche le chemin absolu (le chemin complet depuis la racine du système de fichiers) du répertoire dans lequel vous vous trouvez actuellement