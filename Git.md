# Apprendre Git
## Git c'est quoi?  
C'est un outil pour pouvoir archiver un projet; de cet outil ont évolué Github et Gitlab qui font la même chose mais en ligne ce qui permet à tout le monde d'avoir une vesion à jour du projet.

## Installer Git (CLI)
Pour installer git, il faut aller prendre l'installeur sur le [site officiel](https://git-scm.com/downloads), vous téléchargez la version compatible avec votre système d'exploitation et exécutez l'installeur. Plusieurs questions seront posées mais vous pourrez toujours changer les choix après installation. Assurez vous de sélectionner sur l'option demandant d'afficher "open git CLI here".

Pour finaliser l'installation, nous devons aller dans le terminal. Pour cela, appuyez sur Windows puis tapez "cmd".

Vous devez maintenant configurer Git avec ces commandes:
```bash
git config --global user.name "<votre nom>"   # sert pour l'authentification
git config --global user.email "<votre mail>" # sert aussi pour l'authentification

# celui là est facultatif
git config --global pull.rebase false         # sert pour les merge conflicts
```

## Cette fiche en résumé
Si vous voulez savoir comment utiliser Git, cette partie est pour vous, elle condense ce qui est expliqué en dessous.

### Utiliser Git sur VS Code
Une fois Git CLI setup, vous pouvez accéder à la section Source Control (Ctrl+shift+G G ou la troisième icône sur le menu de gauche). Cette section permet d'utiliser Git sur VS Code.  
Une fois les modifications enregistrées, il est possible de les _stage_ (dire à Git de les préparer à l'envoi), en appuyant sur le plus `+` sur la droite du fichier. Pour les commits (les enregistrer en tant que nouvelle version du logiciel), marquez un message descriptif dans l'input et cliquez "commit".  
Une fois commit, les changements peuvent être envoyés sur Github en appuyant "sync changes".

VS Code permet d'utiliser les fonctionnalités principales de Git c'est-à-dire:
- Stage
- Commit
- Push
- Pull/fetch
- clone
- checkout/reset
- stash

[documentation de VS Code](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git#_set-up-git-in-vs-code)

## Utiliser Git
### Le terminal
#### Le principe de la commande
C'est le truc que les hackers utilisent pour pour se connecter sur les PC des autres dans les films. Vous devez l'avoir déjà ouvert pour la configuration de Git. Souvent on utilise deux mot pour le désigner: _terminal_ et _console_, dans les faits ils désignent deux concepts différents mais nous allons utiliser les deux pour désigner le logiciel dans lequel on tape les commandes.

Une commandes est composée de 2 éléments:
- Le nom de la commande (parfois appelé _verbe_): le nom du `.exe` que l'on appelle;
- Les arguments/paramètres de la commande: les données que l'on lui envoie (pareil à ceux de Python). Ils sont composés d'au moins d'une de ces deux parties:
	+ du nom du paramètre (commence par un ou deux tiret `-`)
	+ de la valeur de l'argument

exemples:
```bash
echo "Bonjour"		# écrit "Bonjour" à l'écran                               # nom: echo, arguments: "Bonjour" 
ls -a mon-fichier	# Teste si "mon-fichier" existe                           # nom: ls, arguments: '-a' et 'mon-dossier'
rm -r mon-dossier	# Supprime définitivement "mon-dossier" et son contenu    # nom: rm, arguments: '--help'
gcc main.c -o main.exe	# Compile le ficher "main.c" en l'exécutable "main.exe" # nom: gcc, arguments: 'main.c' et '-o main.exe'
```
_note: ces commandes ne marchent que sur le terminal Git <!--en admettant que vous soyez sur Windows-->._

#### Le terminal git
Windows n'a pas les mêmes conventions que les systèmes Linux ou Mac, pour harmoniser le tout Git fournit un terminal Bash pour partout.

- **`cd <dossier>`**: Se déplace jusqu'au dossier.
- **`ls`**: Affiche les fichiers à l'emplacement de la console (équivalent à `ls .`).
- **`ls <dossier>`**: Affiche les fichiers à contenus dans le dossier.
- **`rm <fichier>`**: Efface définitivement (pas de corbeille) un fichier.
- **`rm -r <dossier>`**: Efface définitivement (pas de corbeille) d'un dossier et son contenu.

Les chemins de fichiers fonctionnent de la même façon que sur Python.

### Termes techniques
Quand on utilise git, il y a certains termes qui sont compliqués:
+ **l'index**: Une sauvegarde temporaire et locale des fichiers.
+ **un commit**: Une sauvegarde locale et permanente des fichiers.
+ **un repo(_sitory_)**: Un ensemble de commits, il peut être en local mais aussi en ligne (Github, Gitlab, ...)

### Commandes principales
Sur à chaque nouveau repo Github, il y a ce guide pour pouvoir commencer tranquillement:
> push an existing repository from the command line
> 
> ```bash
> git remote add origin https://github.com/Lecodeurenretard/Trophee-NSI.git
> git branch -M master
> git push -u origin master
> ```

J’avais aussi posté une liste des commandes usuelles de git sur l'ancien serveur discord:
```bash
git add .   # ajoute tous les fichiers à l'index
git add "<fichier>" # ajoute un fichier spécifique à l'index 
git status # affiche l'état de l'index

git commit -m "<message>" # commit (enregistre les fichiers de l'index et les y enlèvent)
git push <nom> # Envoie les commits sur le repo
git remote add origin "<url>" # ajoute le repo github avec comme nom "origin"
```
(notez que les guillemets sont facultatifs s'il n'y a pas d'espace)

### Gitignore
Des fois on a pas envie d'inclure des fichiers dans le commit, c'est exactement le but du fichier [.gitignore](https://github.com/Lecodeurenretard/Trophee-NSI/blob/master/.gitignore) qui inclue tous les fichiers qu'il ne faut pas inclure dans le commit (ils n’apparaîtrons même pas comme "untracked" avec `git status`).  
Chaque ligne comporte un chemin vers un fichier à ignorer, les commentaires commencent par un hashtag `#`.

### Exemples
Commit toutes les modifications depuis le dernier commit:
```bash
git add .	
# git add * peut aussi marcher mais exclus les fichiers cachés

git status	# On s'assure que tous les fichiers y sont
# Sinon on réutilise git add sur le fichier

git commit -m "J'ai modifié X"
```

Se remettre à jour sur Github:
```bash
git pull
```

## Les différents git
En informatique, on a souvent la distinction entre GUI et CLI: le premier veut dire _Graphical User Interface_, le deuxième veut dire _Command Line Interface_, leurs noms parlent pour eux-même.  
Pour Git on peut utiliser 4 options:
+ Git CLI: Le git de base, celui qui sera utilisé par la suite
+ Git GUI: Une interface graphique de git, je ne l'ai pas beaucoup utilisé mais c'est plus confus que git CLI d'après moi.
+ Github GUI: Une interface graphique faite par les devs de Github (Microsoft), si vous voulez une bonne interface graphique c'est ici qu'il faut aller.
+ Git sur VS code (nécessite Git CLI): Il existe des extensions à VS code qui permettent de faire des commandes basique d'un clic. Pour une extension dédié téléchargez aussi GitLens.



# Utiliser Github
## Vue d'ensemble
Pour être honnête, je ne sait pas grand chose sur Github et je découvre aussi mais j'en connais les bases.

Le repo [du projet](https://github.com/Lecodeurenretard/Trophee-NSI) a ces tabs en haut:
<img width="1095" height="50" alt="barre github" src="https://github.com/user-attachments/assets/39950880-c5c4-49cc-a9ae-dbe8fa82d3fe" />
+ **Code**: Tous les fichiers soumis par les devs.
	- Dans le bandeau de droite, on y trouve un onglet _[Releases](https://github.com/Lecodeurenretard/Trophee-NSI/releases)_. Les releases sont des moyens d'officialiser les versions du code (v1.0, 2.1, ...).
+ **Issues**: Tous les bugs et objectifs à court-terme.
+ **Pull requests**: Permet à des gens externes de proposer des améliorations dans le code, ne sera utilisé ici.
+ **Discussions**: Un espace pour discuter d'idées. La différence avec les _issues_ est que les discutions sont plus tournées vers la place de la fonctionnalité dans le jeu plus que comment l'implémenter.
+ **Actions**: Des scripts qui sont lancés à chaque commits, je ne compte pas en faire usage.
+ **Projects**: Les projets Githubs, ils permettent de voir qui fait quoi et ce qu'il y a à faire.
+ **Wikis**: La documentation du projet.
+ **Insights**: Des stats
+ **Security** et **Settings**: Des paramètres concernant le repository, je ne suis pas sûr qu'elles s'affichent pour vous vu que êtes collaborateurs.