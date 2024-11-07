Une fois tous les outils installés, il est possible de les exploiter pour gérer un site web.


<h1>Préparer le serveur web</h1>

<h2>Récupérer le code existant</h2>
Les pages des sites doivent être mémorisées dans des dossiers insérés dans "c:\wamp64\www".<br>
Ouvrez le dossier "c:\wamp64\www" et, à l'intérieur, créez le dossier "nolark".<br>
Allez sur le dépôt "nolark", 1er commit "Phase 1 : site d'origine", directement accessible avec le lien suivant :<br>
<a href="https://github.com/CNED-SLAM/nolark/tree/265a7d2171d521feac06ff0dc58d8f723dd33389">https://github.com/CNED-SLAM/nolark/tree/265a7d2171d521feac06ff0dc58d8f723dd33389</a><br>
Cliquez sur le bouton vert "Code" puis sur "Download ZIP".<br>
Dézippez le fichier et copiez son contenu dans le dossier "nolark" précédemment créé dans "www". Il faut que dans le dossier "nolark", vous trouviez directement le fichier "index.php", le fichier "bdd_restore_Nolark.sql" ainsi que plusieurs autres fichiers et dossiers.<br>
Il est possible de voir tout de suite à quoi ressemble le site en ouvrant un navigateur et en tapant l'adresse :<br>
<a href="http://localhost/nolark">http://localhost/nolark</a><br>
La page d'accueil du site apparait (avec une demande sur les cookies : répondez ce que vous voulez).<br>
L'adresse "localhost" permet d'accéder au dossier "www" de WampServer, lorsque celui-ci est lancé.

<h2>Créer un virtual host</h2>
Pour construire une URL plus facile à utiliser, il est possible de créer un "virtual host". Voici comment :<br>
Cliquez sur l'icône de WampServer > Vos VirtualHosts > Gestion VirtualHost.<br>
Dans la première zone de saisie ("Nom du Virtual Host"), inscrivez le nom du projet ("nolark") qui nous servira d'URL d'accès, et dans la deuxième zone de saisie ("chemin"), inscrivez le chemin d'accès au dossier contenant le site web ("C:/wamp64/www/nolark", attention il s'agit bien de slashs "/" et pas d'anti-slashs "\"). Cliquez ensuite sur le bouton "Démarrer la création du VirtualHost".<br>
Un message apparaît ensuite pour indiquer la réussite de l'opération ("le virtual host nolark a été créé/modifié"). Comme indiqué dans le message, cliquez cette fois avec le bouton droit sur l'icône de WampServer pour faire apparaître le menu technique. Cliquez ensuite sur l'item "Outils" puis sur "Redémarrage DNS" (normalement tout en haut du menu "Outils").<br>
Une fois l'icône de WampServer à nouveau vert, clis gauche dessus > localhost. Normalement, à droite, dans la liste "Vos VirtualHost", doit apparaitre "nolark".<br>
Si vous cliquez sur "nolark", la page d'accueil du site apparait.<br>
Remarquez l'URL : cette fois elle ne contient que "nolark/" au lieu de l'adresse "http://localhost/nolark". C'est grâce au Virtual Host.


<h1>Préparer la base de données</h1>
Au niveau du site, cliquez sur une page affichant normalement des casques : par exemple la page "route" (à l'adresse http://nolark/pages/route.php). La page affiche une erreur car vous n'avez pas encore mis en place la base de données dont le site a besoin.<br>
Cliquez sur l'icône de WampServer et sur "phpMyAdmin".<br>
Connectez-vous à phpMyAdmin avec l'utilisateur "root" dont le mot de passe est vide et le serveur "MySQL", donc en cliquant directement sur "Connexion".<br>
Allez dans l'onglet "importer". Cliquez sur le bouton "Choisir un fichier" et sélectionnez le fichier "bdd_restore_Nolark.sql" qui se trouve en racine du site que vous avez récupéré.<br>
Cliquez ensuite sur le bouton "Importer" présent en bas de page.<br>
Des messages de réussites (en vert) apparaissent alors.<br>
Retournez sur la page "Route" et rechargez la page : les casques devraient à présent apparaître.<br>
Si vous n'obtenez pas le résultat voulu mais toujours l'erreur de départ, c'est peut-être parce que vous n'êtes pas positionné sur MySQL mais sur MariaDB. En effet, WampServer permet de manipuler ces deux SGBDR. Faites un clic droit sur l'icône de WampServer puis cliquez sur "Outils" et regardez ce qu'il y a marqué à côté de "SGBD par défaut". Si ce n'est pas MySQL, alors cliquez sur "Inverser SGBD par défaut". Testez à nouveau.


<h1>Préparer l'IDE</h1>
Le but est maintenant de pouvoir manipuler le code dans NetBeans.<br>
Lancez NetBeans et cliquez sur le menu "File > New Project".<br>
Choisissez la catégorie "PHP" puis "PHP Application with Existing Sources" et cliquez sur "Next".<br>
Au niveau de "Source Folder", cliquez sur "Browse", sélectionnez le dossier "nolark" (dans "c > wamp64 > www") et cliquez sur "Open". Normalement, dans "Project Name", le nom "nolark" s'est automatiquement rempli. Si ce n'est pas le cas, saisissez "nolark". Sélectionnez la version de PHP qui correspond à celle de WampServer puis cliquez sur "Next".<br>
Dans le menu déroulant "Run As" sélectionnez "Local Web Site (running on local web server)". Dans le champ "Project URL" indiquez l'URL locale "http://nolark/". Normalement, "Index File" contient déjà "index.php". Cliquez sur "Finish".<br>
Le code source du site est maintenant disponible dans votre IDE.<br>
Cliquez sur le bouton en forme de globe terrestre ("Browser") et choisissez le navigateur Chrome dans la partie basse du sous-menu.<br>
Pour lancer le site web et enregistrer automatiquement les modifications faites dans le code il suffit maintenant de cliquer sur le bouton en forme de "Lecture" (triangle vert).