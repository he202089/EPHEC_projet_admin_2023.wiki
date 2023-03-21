![image](https://user-images.githubusercontent.com/32741920/226590337-66a4b75d-8a89-4156-9e6c-40cdd7f9b558.png)

# docker compose
Chaque service est démarré en utilisant ce fichier. Le sous-réseau secure_zone y est créé et chaque machine est assignée à une adresse IP. On y insère aussi le volume pour la base de données. 

# client
Ils servent à simuler des utilisateurs internes de l'entreprise. Ce sont des machines Ubuntu avec des utilitaires tels que links, telnet, mutt, ping, nslookup, etc. Ils ont chacun fichier de configuration `.muttrc` définissant qui ils sont pour le serveur mail. L'un est `toto`, l'autre est `tutu`.

# db
La base de données contient un fichier `.sql` qui est initialisé au lancement du conteneur. Un mot de passe par défaut est défini à root et on expose le conteneur sur le port 3306.

# mail
Le serveur mail, séparé en deux services: `postfix` et `dovecot`. Les dossiers respectifs contiennent les fichiers de configuration de chacun des services.

# resolver
Le résolveur de l'entreprise. Il contient le fichier de configuration `named.conf`, ainsi que les fichiers de zone de `woodytoys.lab`, avec son reverse. Il fontionne en TCP et UDP sur le port 53.

# web
Le serveur web interne. Il fonctionne sous apache2 avec une couche de php afin de pouvoir récupérer les données de la BDD. Le dossier html est la racine du site web, fonctionnant sur le port 80.