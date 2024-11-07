Pour gérer en local un projet de développement web, plusieurs outils doivent être installés.<br>
Il existe bien sûr plusieurs configurations possibles. En voici une qui permet de gérer un projet PHP sous Windows.<br><br>

<strong>Remarque :</strong><br>
Les sites des logiciels et les logiciels évoluent très vites. Il est possible que vous rencontriez des différences par rapport au mode opératoire ci-dessous. Normalement cela doit rester compréhensible. Si les différences sont trop importantes et que vous n'y arrivez pas, demandez de l'aide dans la zone d'échange de la matière (pour les étudiants CNED).

<h1>Navigateur Chrome</h1>
Les tests peuvent se faire sur plusieurs navigateur.<br>
Le choix s'est porté sur Chrome avec lequel on va pouvoir exploiter plusieurs possibilités dont l'analyse du code et le débogage.<br>
Si Chrome est déjà installé sur votre ordinateur, vous pouvez passer à l'installation de l'outil suivant.<br>
Allez sur le site officiel de Chrome :<br>
<a href="https://www.google.fr/chrome/">https://www.google.fr/chrome/</a><br>
Cliquez sur "Télécharger Chrome".<br>
Une fois le logiciel téléchargé, exécutez-le pour l'installer.<br>
En fin d'installation, Chrome se lance automatiquement.<br>
Il est possible qu'il demande de choisir le moteur de recherche à configurer par défaut : faites votre choix puis cliquez sur "Set as default".

<h1>Editeur Notepad++</h1>
Même si un IDE professionnel va être installé (plus loin) pour gérer le code, il est nécessaire d'avoir aussi un éditeur simple.<br>
Le choix s'est porté sur Notepad++ qui permet aussi de gérer l'encodage et la colorisation suivant les langages.<br>
Allez sur la page de téléchargement de Notepad++ :<br>
<a href="https://notepad-plus-plus.org/downloads/">https://notepad-plus-plus.org/downloads/</a><br>
Cliquez sur la version la plus récente (tout en haut).<br>
Dans la nouvelle page, plusieurs possibilités sont offertes : sous "Donwload Nodepad++ x64", cliquez sur "Installer" pour télécharger le logiciel.<br>
Lancez l'installation et gardez les options par défaut jusqu'au bout.<br>
Si après l'installation, le logiciel s'ouvre, vous pouvez le fermer.

<h1>WampServer</h1>
WampServer est un outil qui permet d'installer :<br>
- un serveur Apache pour la prise en charge des requêtes HTTP<br>
- les SGBDR (Système de Gestion de Base de Données Relationnelles) MySQL et MariaDB<br>
- l'interpréteur du langage PHP<br>
Pour information, WAMP est un sigle (Windows Apache MySQL PHP). Il existe des variantes (comme LAMP pour Linux).<br>
Une fois WampServer installé, il est possible de tester en local des sites écrits en PHP et exploitant une base de données au format MySQL ou MariaDB.

<h2>Avant d'installer WampServer</h2>
Avant tout, si vous avez une version de WampServer déjà installée sur votre ordinateur, vérifiez la version de PHP. Si elle est >= à 8.1, alors vous pouvez passer l'étape d'installation du logiciel. Dans le cas contraire, commencez par faire une sauvegarde de vos travaux éventuels (dossier 'www') et un export de vos bases de données, puis désinstallez proprement le logiciel en passant par "ajouter ou supprimer des programmes". Une fois le programme désinstallé, supprimez le dossier 'wamp' (ou 'wamp64') qui se trouve en racine de C.

<h2>Télécharger le logiciel</h2>
Allez sur le site officiel de WampServer :<br>
<a href="https://www.wampserver.com/">https://www.wampserver.com/</a><br>
Vers le bas de la .0page, cliquez sur "WAMPSERVER 64 BITS (X64)".<br>
Normalement un formulaire s'affiche. Vous n'êtes pas obligé de le remplir : vous pouvez cliquer sur le lien du haut "passer au téléchargement direct".<br>
Vous allez être redirigé vers le site "SourceForge" avec le téléchargement qui va automatiquement se lancer.<br>
Le fichier d'extension 'exe' va être téléchargé.

<h2>Lancer l'installation</h2>
Double cliquez sur le fichier pour lancer l'installation.<br>
Après avoir choisi la langue et accepté les termes du contrat d licence, vous allez tomber sur une page très importante qui donne toutes les indications nécessaires pour installer correctement le logiciel. Si vous descendez tout en bas de la fenêtre, vous allez voir un message du genre "Pour plus de facilité, voir : Manière d'installer les Visual C++ Redistribuable Packages en bas de la page" suivi d'un lien. Cliquez sur le lien. 

<h2>Installer les outils nécessaires</h2>
Dans la page qui s'est ouverte, allez tout en bas, partie "Manière simple d'installer les Visual C++ Redistribuable Package".<br>
Lisez les instructions. Normalement, il est proposé de cliquer sur le lien "VisualCppRedist AIO All Releases". Cliquez sur ce lien pour être redirigé vers la page Github qui propose, tout en haut, la dernière version avec, juste en dessous, une partie "Assets" : comme expliqué dans la page précédente, récupérez VisualCppRedist_AIO_x86_x64.exe.<br>
Une fois le fichier récupéré, lancez le en tant qu'admin (clic droit sur le fichier > Exécuter en tant qu'administrateur). Si vous avez une fenêtre d'avertissement, demandez plus d'informations pour faire apparaitre le bouton "Exécuter quand même" et cliquez dessus.<br>
Laissez faire l'installation jusqu'au bout (plusieurs fenêtres vont s'ouvrir et se fermer).

<h2>Poursuivre l'installation de WampServer</h2>
Normalement, la fenêtre d'installation de WampServer est toujours ouverte à la page d'avertissements (là où l'on a cliqué sur le lien pour installer les outils nécessaires).<br>
Cliquez sur "Suivant".<br>
A l'étape du choix du dossier, gardez le choix par défaut ("c:\wamp64") et cliquez sur "Suivant".<br>
L'installation va alors démarrer.<br>
A un moment donné, il est proposé un navigateur par défaut. Si ce n'est pas Chrome, cliquez sur "Oui" pour "Voulez-vous choisir un autre navigateur ?" et allez chercher Chrome (dans "C > Programmes > Google > Chrome > Application") : double cliquez sur "chrome.exe".<br>
Ensuite, il est proposé "Notepad" comme éditeur par défaut : on ne le veut pas donc, encore une fois, cliquez sur "Oui" à la question "Voulez-vous choisir un autre éditeur de texte ?" et allez chercher Nodepad++ (dans "C > Programmes > Nodepad++") : double cliquez sur "notepad++.exe".<br>
Allez ensuite jusqu'à la fin de l'installation (normalement "suivant" puis "terminer").

<h2>Vérifier le fonctionnement</h2>
Lancez WampServer (avec le raccourci sur le bureau ou en passant par le menu Windows).<br>
Le lancement met un peu de temps. Attendez de voir la fenêtre "prêt" (qui disparait au bout de quelques instants) ou surtout, l'icône de WampServer, sous forme d'un "W" vert, en bas à droite : il faut peut-être cliquer sur la petite flèche pour le voir, suivant le nombre d'icônes déjà présents.<br>
Il faut que l'icône soit vert. S'il est orange ou rouge, c'est qu'il y a conflit avec d'autres logiciels. Vous utilisez peut-être un logiciel qui utilise le port 80. Testez le port 80 (clic droit sur l'icône de WampServer > outils > tester port 80). Vous saurez s'il est occupé par une autre application. C'est par exemple classiquement le cas avec IIS ou Skype. Il faut alors désactiver l'application concernée (si c'est IIS, il faut arrêter le service).<br>
Une fois que l'icône est vertk cliquez dessus : un menu s'ouvre. Cliquez tout en haut sur "localhost". La page de WampServer s'ouvre.<br>
Cliquez à nouveau sur l'icône et cette fois, sélectionnez "PhpMyAdmin" et, dans le sous-menu, à nouveau "PhpMyAdmin". La page correspondante s'ouvre avec normalement, par défaut l'utilisateur "root", le mot de passe vide et le choix du serveur "MySQL". Cliquez sur "Connexion". Vous êtes redirigé vers la page de PhpMyAdmin qui permet de gérer les bases de données.<br>
Si tous les affichages se sont faits correctement, alors tout fonctionne.

<h1>JDK et NetBeans</h1>
Pour travailler sur le site, vous allez utiliser un IDE (Integrated Development Environment) professionnel qui offre tous les outils nécessaires afin de faciliter le développement d'une application.<br>
Dans le cadre du développement web, le choix s'est porté sur NetBeans : gratuit et très utilisé.<br>
Pour installer l'IDE NetBeans, il faut au préalable installer JDK (Java Development Kit), car NetBeans est codé en Java.<br>
NetBeans est mis à jour 4 fois par an. On va utiliser la version 21 qui nécessite JDK 11, 17 ou 21. Autant installer JDK 21 qui est LTS (long time support).<br>
Si vous décidez d'utiliser une autre version de NetBeans, contrôlez quelle version de JDK il faut installer. Mais pour la suite, vous n'êtes pas à l'abris de surprises et il faudra s'adapter.

<h2>Installer JDK</h2>
Allez directement sur la page de téléchargement de JDK 21 :<br>
<a href="https://www.oracle.com/java/technologies/downloads/#java21">https://www.oracle.com/java/technologies/downloads/#java21</a><br>
Remarque : si cette page n'est plus active ou a changé d'adresse, faites une recherche sur Internet pour trouver la page de téléchargement de JDK 21 sur le site d'oracle (n'allez pas sur d'autres sites).<br>
Sur la page de téléchargement, sélectionnez l'onglet "Windows" et cliquez sur le lien correspondant à "x64 Installer" (le fichier avec l'extension ".exe"). Normalement c'est le fichier :<br>
jdk-21_windows-x64_bin.exe<br>
Une fois le fichier téléchargé, lancez-le pour installer JDK. Suivez les étapes d'installation jusqu'à la fin.<br>

<h2>Contrôler l'installation de JDK</h2>
Pour contrôler que JDK est bien installé, ouvrez une fenêtre de commandes (cliquez sur l'icône du menu Windows, tapez "cmd" pour voir apparaître "invite de commandes" et validez pour ouvrir la fenêtre), tapez :<br>
<pre><code>java -version</code></pre>
et validez. Normalement vous devriez voir le numéro de la version (21).

<h2>Installer NetBeans</h2>
Allez directement sur la page de téléchargement :<br>
<a href="https://netbeans.apache.org/download/index.html">https://netbeans.apache.org/download/index.html</a><br>
Pour récupérer la version 21, et non la dernière proposée, cliquez sur "Find out more" dans la partie "Older releases" et cherchez la bonne version.<br>
Cliquez sur "Download" et, dans la nouvelle page, sélectionnez "Apache-NetBeans-21-bin-windows-x64.exe" dans la partie "Installers".<br>
Une fois le fichier récupéré, lancez-le, suivez les étapes d'installation en gardant les options par défaut. Si une version de JDK est demandée, prenez bien celle que vous venez d'installer (donc JDK 21).

<h2>Configurez NetBeans</h2>
Lancez NetBeans en mode admin (à chaque fois, pensez à ouvrir le logiciel en mode admin). Si une "Start Page" apparait, regardez si vous pouvez décocher "Show On Startup" puis fermez l'onglet "Start Page". Normalement elle n'apparaîtra plus.<br>
Ensuite, allez dans "Tools > Options > PHP". Normalement, l'installation du plugin correspondant (PHP) va se lancer automatiquement.<br>
Si rien ne se passe et que vous avez directement une fenêtre avec le bon paramétrage de PHP (au niveau du chemin vers le fichier 'php.exe', vérifiez le numéro de version qui doit correspondre à la version sélectionnée dans wamp), alors c'est que tout est correct.<br>
Cliquez sur "OK" pour fermer la fenêtre.
