
#Exemples d'utilisation de la librairie

Veuillez trouver plus de détail sur le <a href="https://elc-construction-electronique.gitbook.io/librairie-python-alr32xx/">Gitbook</a> à la rubrique <"a href="https://elc-construction-electronique.gitbook.io/librairie-python-alr32xx/exemples/modification-tension-courant">"Exemples"</a>

<h2> Exemple_1 </h2>
<p>
Dans cet <a href="https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/Exemples/Exemple_1.py">exemple 1</a>, nous réalisons un programme qui appelle notre librairie et qui effectue quelques actions sur l'alimentation ALR3206T. Notons que notre classe nous permet de se connecter automatiquement au port de l'alimentation en y infirmant son nom ou manuellement en appelant la fonction Choix_port(). Ici, on règle les OVP, on écrit une tension sur les voies 1,2 et 3, on mesure les tensions sur ces voies pour vérifier , on lit l'IDN de l'alimentation puis on test le mode parallèle de l'alimentation.
<img src="https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/DocumentationImages/2.png" alt="Mode automatique"/>
</p>

<h2> Exemple_2 </h2>
<p>
Dans ce <a href="https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/Exemples/Exemple_2.py">2e exemple</a>, nous générons un signal sinus à l'aide de notre générateur de tension ALR3203 et nous mesurons le courant pour l'afficher sous forme d'un graphique. Pour cela, nous utilisons les bibliothèques <a href="https://matplotlib.org/stable/users/index.html" title=" Documentation de la bibliothèque matplotlib"> matplotlib </a> et <a href="https://docs.python.org/3/library/math.html" title="Documentation bilbiothèque math" > math </a>. 
On peut voir sur un oscilloscope le sinus en sortie de l'alimentation et à droite le graphique affiché par la lecture du courant : 
<img src="https://github.com/elc-construction-electronique/Librairie-Python-ALR32XX/blob/main/Documentation/Images/exemple_sinus.png" alt="Sinus"/>

</p>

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