![tety](../img/Capture%20d’écran%202025-10-02%20à%2005.05.57.png)

- mkdir -p projet_scolaire/maths projet_scolaire/sciences : La commande "mkdir" pour crée un dossier, l'option "-p" indique à mkdir de créer le dossier "projet_scolaire" (s'il n'existe pas), puis de crée le dossier "maths", de même pour "sciences"
- echo "x^2 + y^2 = z^2" > projet_scolaire/maths/equations.txt : La commande "echo" affiche la chaîne de caractères qui la suit sur la sortie standard, ">" (appeler opérateur de redirection) prend la sortie d'une commande (comme pour "echo") et au lieu de l'envoyer à l'écran, il l'envoie vers un fichier. Le chemin "projet_scolaire/maths/equations.txt" si le fichier  n'existe pas, il est créé ou s'il existe déjà, son contenu est complètement effacé et remplacé par la nouvelle sortie.
- cat projet_scolaire/maths/equations.txt : La commande "cat" affiche le contenue d'un fichier.
- echo "eau + huile = séparation" > projet_scolaire/sciences/experiences.txt : comme précédement avec (echo "x^2 + y^2 = z^2" > projet_scolaire/maths/equations.txt)
- cat projet_scolaire/sciences/experiences.txt : pour vérifier comme précédement.
- mv projet_scolaire/maths/equations.txt projet_scolaire/maths/geometrie.txt : La commende "mv" pour renommer le fichier "equations.txt" en "geometrie.txt" tout en respectant le chemin d'accés au fichier.
- mv projet_scolaire/sciences/experiences.txt projet_scolaire/maths : La commande "mv" pour déplacer un fichier de tell endroit à un tell endroit tout en respectant le chemin d' accèder au fichier
- rm -r projet_scolaire/sciences : La commande "rm" pour supprimer un dossier, "-r" permet à "rm" de supprimer tout ce qui contient le dossier, "projet_scolaire/sciences" le chemin pour accéder au dossier à supprimer.