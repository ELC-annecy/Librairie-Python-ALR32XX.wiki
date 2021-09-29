# Bienvenue sur la Librairie-Python-ALR32XX wiki !!!
<body>
<h2> INSTALLATION DES MODULES </h2>
<div>
<p> Ici nous vous parlerons plus en détail de la bibliothèque ALR32XX. Tout d'abord Python est disponible et téléchargeable <strong> <a href="https://www.python.org/downloads/" title="Lien vers le téléchargement de Python"> ICI </a> </strong>. Après avoir installer python, il faut installer les modules <strong> <a href="https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/ALR32XX.py" title="Lien vers le téléchargement de PySerial"> PySerial  </strong> et <strong> <a href="https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/ALR32XX.py" title="Lien vers le téléchargement de la librairie ALR32XX"> ALR32XX </strong>. 
Notons qu'il est possible d'installer la librairie pySerial depuis l'invité de commande en utilisant pip. Ici un <a href="https://pythonhosted.org/pyserial/pyserial.html" title="Installation des librairies avec PIP"> lien </a> pour vous permettre de l'installer de cette façon. Une fois le module téléchargé, il faut l'insérer dans le code en utilisant la commande
" from ALR32XX import * ". Lorsque l'on va compiler le programme, on ne détectera pas la librairie; c'est pourquoi il faut ajouter les lignes suivantes.
<img src="https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/Images/1.png" alt="Configuration librairie ALR32XX"/>
En effet, on import la bibliothèque "sys" et on utilise la commande "sys.path.insert(0, "dossier_ou_se_trouve_la_librairie"). Ces deux lignes vont nous permettre d'avoir accès au fichier ALR32XX.py qui contient notre classe avec toutes ses fonctions.
</p>
<p>
Une autre méthode consiste à installer notre librairie à l'aide de l'outil <strong> pip </strong> en utilisant dans notre invité de commande l'instruction suivante : <strong> python -m pip install Library-ALR32XX </strong>. En effet, nous avions empaqueté notre librairie directement sur <a href="https://pypi.org/project/Library-ALR32XX/" title=" Page de téléchargement de la librairie ALR32XX "> PyPI </a> afin que toute la communauté Python puisse en profiter. Voici comment l'appeler une fois notre librairie téléchargée. <img src="https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/Images/8.png" alt="Appel de la librairie ALR32XX"/>

</p>
</div>
<h2> QUELQUES EXEMPLES EXPLICATIFS </h2>
<h3> Exemple_1 </h3>
<div>
Dans cet exemple, nous réalisons un programme qui appelle notre librairie et qui effectue quelques actions sur l'alimentation. Notons que notre classe nous permet de se connecter automatiquement au port de l'alimentation en y infirmant son nom ou manuellement en appelant la fonction Choix_port(). Ici, on règle les OVP, on écrit une tension sur les voioes 1,2 et 3, on mesure les tensions sur ces voies pour vérifier , on lit l'IDN de l'alimentation puis on test le mode parallèle de l'alimentation.
<img src="https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/Images/2.png" alt="Mode automatique"/>
<p> Lien vers le code <strong> <a href=" https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/Exemples/Exemple_1.py " title="Lien vers l'exemple_1"> ICI </strong> </p>
</div>
<h3> Exemple_2 </h3>
<div>
<p>
Dans cet exemple, nous générons un signal sinus à l'aide de notre générateur de tension ALR3203. Pour cela, nous utilisons les bibliothèques <a href="https://matplotlib.org/stable/users/index.html" title=" Documentation de la bibliothèque matplotlib"> matplotlib </a> et <a href="https://docs.python.org/3/library/math.html" title="Documentation bilbiothèque math" > math </a>. Voici une image de ce que nous affichons à l'aide de l'oscilloscope. </p>
<img src="https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/Images/5.png" alt="Sinus"/>
<p> Lien vers le code <strong> <a href=" https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/Exemples/Exemple_2.py " title="Lien vers l'exemple_2"> ICI </strong>
</div>
<h3> Exemple_3 </h3>
<div>
<p> Dans cet exemple,  nous réalisons un programme permettant de générer un signal électrique en continue. En effet les données pour réaliser notre signal sont stockées dans une base de donnée à l'aide du module <a href="https://docs.python.org/3/library/sqlite3.html" title=" Documentation module  SQLite3" > SQLite3 </a> . Une fois les données stockées, nous les récupérons dans notre base de donnée et nous les envoyant à l'alimentation. Voici en bas une image de l'exécution de ce programme. </p>
<img src="https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/Images/6.png" alt="Utilisation des bases de données"/>
<p>Voici plus bas ce à quoi ressemble notre signal. On constate bien qu'il s'agit d'un signal avec plusieurs impulsions variant en fonction du temps. En effet, il y a bien une impulsion visible à l'aide de l'oscilloscope à 2V, 10V, 15.5V, 32V et 5V.
</P>
<img src="https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/Images/7.png" alt="Affichage de l'oscilloscope"/>
<p> Lien vers le code <strong> <a href=" https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/Exemples/Exemple_3.py " title="Lien vers l'exemple_2"> ICI </strong>
</div>
</body>