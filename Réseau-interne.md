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

# Comment gérer les nouveaux utilisateurs?
Il est possible d'ajouter de nouveaux utilisateurs, afin qu'ils puissent accéder à leur boite mail. Pour ce faire, il suffit de se rendre sur le conteneur du serveur mail et d'y utiliser la commande `adduser`. Il faut, bien entendu, penser à définir un mot de passe à l'utilisateur avec `passwd`.
<br>(De même si un employé quitte l'entreprise on doit supprimer ses données d'authentification pour lui empêcher par exemple d'envoyer des spams avec l'adresse email de l'entreprise)

# Comment gérer un nouveau site web?
Dans l'exemple ou un nouveau site web est ajouté, il y a plusieurs choses à faire. La première est de définir dans le fichier de zone une entrée pour ce nouveau site web, afin que le SOA puisse le résoudre. Ensuite, il faut configurer Apache via un hôte virtuel de telle sorte qu'il soit en lien avec l'entrée dans le fichier de zone du SOA.

# En ce qui concerne les mises à jour
Pour les Dockerfiles (de client_1, client_2, mail et web)  on ajoute la commande `RUN apt -y update` qui permet de mettre à jour les paquets disponibles dans les sources de l'APT (Advanced Packaging Tool) du système d'exploitation utilisé dans l'image Docker (dans notre cas ubuntu).
Plus précisément, la commande `apt -y update` met à jour les index de paquets disponibles dans les sources de l'APT, qui sont stockés dans la base de données locale du système. Elle récupère les informations de version et de dépendances des paquets disponibles dans les sources et les stocke localement pour une utilisation ultérieure.
<br>
Dans le Dockerfile on utilise la clause `FROM XXX:latest` ce qui permet lors d'un `docker-compose build` d'aller chercher la dernière image disponible.
<br>
On peut aussi mettre les commandes de la mise à jour (apt -y update , apt upgrade <nom_du_paquet>) après l'exécution de la commande `docker exec -ti  nom_du_conteneur /bin/bash` ce qui permet d'éviter de mettre les commandes dans les Dockerfiles et de tester la mise à jour tant que le conteneur est lancé. Il est important de mettre les services à jour individuellement et d'éviter au maximum un bête "apt upgrade" sans nom de paquet.


# Comment trouver  de l'information pour le troubleshooter en cas de dysfonctionnement?
## Docker logs

-Puisque on travaille avec des containers on peut se baser sur les logs d'un container en utilisant la commande: `docker logs <id_conteneur>` (on obtient l'id du container on tapant la commande `docker container ls`)
 <br>
-On peut voir les logs  en temps réel avec la commande : `docker logs -f <my-container>`
<br>
-C'est possible d'enregistrer les logs docker dans un fichier texte: `docker logs <my-container> > logs.txt`

## Postfix
- Postfix enregistre tous les échec et succès de livraison dans un fichier journal. Ce fichier est généralement `/var/log/maillog` ou `/var/log/mail` ; le chemin exact est défini dans le fichier `/etc/syslog.conf`.

Lorsque Postfix ne reçoit ni n'envoie de message, la première chose à faire est de rechercher les erreurs qui indiquent un fonctionnement anormal de Postfix :

   `% egrep '(warning|error|fatal|panic):' /un/fichier/de/log | more`

Note : les messages les plus importants apparaissent en DÉBUT de sortie. Les messages d'erreurs suivants sont moins intéressants.

La nature de chaque problème est indiquée comme suit :
<br>
     **panic**  indique un problème dans le logiciel lui-même que seul un programmeur peut régler. Postfix ne peut démarrer tant qu'il n'est pas fixé.
<br>
     **fatal**  résultat d'un fichier manquant, de permissions incorrectes, de pramètres incorrects dans les fichiers de configuration que vous pouvez résoudre. Postfix ne peut démarrer tant qu'il n'est pas fixé.
<br>
     **error**  rapporte une erreur fatale or non. Postfix ne peut démarrer tant qu'il n'est pas fixé.
<br>
     **warning**  indique une erreur non fatale. Ce sont des problèmes que vous pouvez ne pas être apte à régler (tels un serveur DNS fonctionnant mal quelque part sur le réseau) mais peut également indiquer une erreur de configuration locale qui peut devenir un problème ultérieurement.

## Dovecot
La commande `doveadm log errors` permet d'afficher les 1000 derniers messages d'erreurs
On peut utiliser Syslog où là  Dovecot utilise 5 niveaux de journalisation différents :
<br>
	**debug** : message de niveau débogage.
<br>
        **info** : Messages d'information.
<br>
        **warning** : avertissements qui ne provoquent pas d'erreur réelle, mais qu'il est utile de connaître.
<br>
        **err** : erreurs non fatales.
<br>
        **crit** : erreurs fatales qui entraînent la mort du processus.

## Apache

-logs:
	`tail -n (nombre de ligne max)/var/log/apache2/error.log`
<br>

-logs d'accès:
	`tail -n (nombre de ligne max) /var/log/apache2/access.log`
<br>
-logs d'accès en direct:
	`tail -f /var/log/apache2/access.log`

## MySQL:

-logs:
	`tail -n (nombre de lignes max)/var/log/mysql/error.log`
<br>
-logs en temps réel:
	`sudo tail -f /var/log/mysql/error.log`
<br>
-logs requêtes mysql:
	`sudo tail -n (nombre de lignes max) /var/log/mysql/slow-query.log`
<br>
-logs en temps réel requêtes mysql:
	`sudo tail -f /var/log/mysql/slow-query.log`

# Quelques erreurs fréquentes dans le configurations et comment les corriger

## Docker
**Problèmes de connectivité** : Assurez-vous que les conteneurs sont correctement configurés pour se connecter aux réseaux Docker.
Vérifiez les journaux des conteneurs pour obtenir des indices sur les erreurs de connectivité. Assurez-vous que les règles de
pare-feu sur votre machine hôte autorisent le trafic réseau.
<br>
**Problèmes de mémoire**: Surveillez l'utilisation de la mémoire des conteneurs avec des outils tels que `docker stats`. Ajoutez
plus de mémoire à votre machine hôte ou réduisez la quantité de mémoire utilisée par les conteneurs.
<br>
**Problèmes de permissions**: Assurez-vous que les fichiers et les répertoires à l'intérieur des conteneurs sont correctement configurés
avec les autorisations appropriées. Utilisez des options telles que `USER` dans les fichiers Dockerfile pour spécifier les utilisateurs et les groupes à l'intérieur des conteneurs.
<br>
**Problèmes de stockage** : Assurez-vous que les volumes Docker sont correctement configurés et accessibles aux conteneurs.
Utilisez des outils tels que `docker volume ls` et `docker volume inspect` pour vérifier la configuration des volumes.
<br>
**Problèmes de réseau** : Assurez-vous que les conteneurs sont correctement configurés pour se connecter aux réseaux Docker.
Vérifiez les journaux des conteneurs pour obtenir des indices sur les erreurs de réseau. Assurez-vous que les règles de pare-feu 
sur votre machine hôte autorisent le trafic réseau.

## Postfix
**Relay access denied** :  cette erreur se produit lorsque Postfix refuse de relayer un message vers une adresse e-mail spécifique,
car il n'est pas autorisé à le faire.Pour résoudre l'erreur "Relay access denied", vous pouvez ajouter l'adresse IP du serveur de messagerie distant 
à la liste des adresses autorisées à relayer les messages. Vous pouvez ajouter l'adresse IP en éditant le fichier de configuration main.cf :
`relayhost = [<adresse_IP>]`
<br>
Ensuite, redémarrez le service Postfix : `sudo service postfix restart`
<br>
**Recipient address rejected** :  cette erreur se produit lorsqu'une adresse e-mail destinataire est rejetée pour une raison quelconque,
 comme une adresse e-mail invalide ou une erreur de configuration dans le serveur de messagerie de destination.
<br>
**Connection timed ou**t :  cette erreur se produit lorsqu'une tentative de connexion à un autre serveur de messagerie échoue,
car la connexion ne peut pas être établie dans un délai raisonnable.
Pour résoudre l'erreur "Connection timed out", vérifiez que le serveur de messagerie distant est accessible et que les paramètres de connexion
sont corrects. Vous pouvez tester la connectivité en utilisant la commande telnet : `telnet <adresse_IP> 25`
Assurez-vous que la connexion est établie. Si la connexion échoue, vérifiez les paramètres de pare-feu et de réseau pour vous assurer que la connexion est autorisée.
Vous pouvez également vérifier les paramètres de configuration de Postfix pour vous assurer qu'ils sont corrects.
<br>
**Erreur Mailbox unavailable** : cela se produit lorsqu'un utilisateur tente d'envoyer un message à une adresse e-mail qui n'existe pas.
Pour résoudre ce problème, vérifiez que l'adresse e-mail est correcte et que le serveur de messagerie est capable de la livrer.
<br>
**Erreur Virtual mailbox not found** : cela se produit lorsqu'un utilisateur tente d'envoyer un message à une adresse e-mail qui est configurée comme 
une boîte aux lettres virtuelle, mais qui n'existe pas dans la configuration de Postfix. Pour résoudre ce problème, ajoutez la boîte aux lettres virtuelle à la configuration de Postfix.Vous pouvez le faire en éditant le fichier de configuration de Postfix, master.cf :
<br>
`virtual_mailbox_domains = <domaine>`
<br>
`virtual_mailbox_maps = hash:/etc/postfix/vmailbox`
<br>
`virtual_alias_maps = hash:/etc/postfix/virtual`
<br>
Ensuite, créez les fichiers de mappage :
<br>
`sudo touch /etc/postfix/vmailbox`
<br>
`sudo touch /etc/postfix/virtual`
<br>
Et ajoutez les adresses e-mail dans les fichiers de mappage.
<br>
**Erreur fatal: parameter inet_interfaces: no local interface found for ::1** : cela se produit lorsqu'une configuration de Postfix n'est pas correcte.
 Pour résoudre ce problème, vérifiez que la variable inet_interfaces dans le fichier de configuration main.cf est définie correctement:
`inet_interfaces = all`
<br>
Ensuite, redémarrez le service Postfix : `sudo service postfix restart`

## Apache

-**L'erreur "Forbidden" (403)**
			Cette erreur signifie que la ressource demandée ne peut être vue par le client
			Voici, Les différentes raisons
			Autorisations insuffisantes au niveau du fichier : l'utilisateur exécutant Apache n'a pas l'autorisation d'accéder à la ressource (sous Linux/Unix les répertoires doivent disposer du droit d'exécution et de lecture sur les fichiers pour cet utilisateur).
<br>
			•    Absence d'un fichier d'index de répertoire 
<br>
			•    Une règle de type Deny interdit votre machine sur cette partie du serveur.


-**L'erreur "Internal Server Error" (500)**
			L'erreur Internal Server Error est frequement liée à l'utilisation des fichiers htaccess, 
			Verifier les bons droits et acces de htacces et changer les avec `chmod 644 « emplacement du fichier »`

## Dovecot
**Erreur "dovecot: master: Error: service(auth): fork() failed: Cannot allocate memory"**
Cette erreur peut être due à un manque de mémoire disponible sur le serveur. Pour résoudre cette erreur,
vous pouvez augmenter la mémoire disponible ou réduire la charge du serveur en limitant le nombre de connexions simultanées.
<br>
**Erreur "dovecot: imap-login: Aborted login (no auth attempts in 0 secs): user=<>, rip=xxx.xxx.xxx.xxx, lip=xxx.xxx.xxx.xxx, session="** : Cette erreur peut se produire lorsque Dovecot ne parvient pas à authentifier un utilisateur. Pour résoudre cette erreur,
vous pouvez vérifier les informations d'identification de l'utilisateur et vous assurer qu'elles sont correctes.
Vous pouvez également vérifier les paramètres de configuration de Dovecot pour vous assurer qu'ils sont corrects.
<br>
**Erreur "dovecot: imap-login: Disconnected (no auth attempts in 0 secs)"** : Cette erreur peut être due à une connexion interrompue ou à un problème de configuration de Dovecot. Pour résoudre cette erreur, 
vous pouvez vérifier les paramètres de configuration de Dovecot pour vous assurer qu'ils sont corrects. Vous pouvez également vérifier
les journaux du système pour déterminer si une erreur de connexion s'est produite.
<br>
**Erreur "dovecot: imap: Error: open(/var/mail/username) failed: Permission denied"** : Cette erreur peut se produire lorsque Dovecot n'a pas les autorisations nécessaires pour accéder aux fichiers de messagerie de l'utilisateur. Pour résoudre cette erreur, vous pouvez ajuster les
autorisations de fichiers pour permettre à Dovecot d'y accéder.
<br>
Voici quelques commandes utiles pour résoudre ces erreurs dans Dovecot :
<br>
**Pour redémarrer Dovecot** : `sudo systemctl restart dovecot`
<br>
**Pour afficher les erreurs de Dovecot** : `sudo tail -f /var/log/mail.log`
<br>
**Pour afficher les autorisations de fichiers** : `ls -l /var/mail/username`
<br>
**Pour modifier les autorisations de fichiers** : `sudo chmod 660 /var/mail/username`

## MySQL
**Erreur "Unable to connect to the database"** : Cette erreur se produit lorsque l'application ne peut pas se connecter à la base de données MySQL.
Pour résoudre cette erreur, vérifiez que le nom d'hôte, le nom d'utilisateur et le mot de passe sont corrects
et que la base de données est en cours d'exécution. Vous pouvez également vérifier les journaux d'erreurs MySQL pour voir
si des erreurs ont été enregistrées qui pourraient expliquer la cause de l'erreur.
<br>
**Erreur "Syntax error or access violation"** : Cette erreur se produit lorsqu'une requête MySQL est mal formée ou lorsqu'un utilisateur n'a pas les autorisations nécessaires pour effectuer la requête. Pour résoudre cette erreur, vérifiez la syntaxe de la requête et assurez-vous que
l'utilisateur dispose des autorisations appropriées pour effectuer la requête.
<br>
**Erreur "Too many connections"** : Cette erreur se produit lorsqu'un nombre excessif de connexions sont ouvertes sur le serveur MySQL. 
Pour résoudre cette erreur, vous pouvez augmenter le nombre maximal de connexions en utilisant la directive
max_connections dans le fichier de configuration MySQL ou en utilisant la commande suivante dans MySQL : `SET GLOBAL max_connections=1000;`