# L’organisation des configurations
## SOA externe
l'organisation des fichiers du SOA externe est la suivante:
<details>
<summary> organisation des configurations (SOA externe)</summary>
<br>
<img src="https://github.com/Amauryeen/EPHEC_projet_admin_2023/assets/114408499/54f604fc-c908-4ff7-b8ba-efa744fffb35">
</details>


* le fichier `31.178.51.in-addr.arpa` est pour le DNS inverse.
* le fichier `K31.178.51.in-addr.arpa.ksk.key` représente la clé KSK(Key Signing Key) publique de la zone inverse.
* le fichier `K31.178.51.in-addr.arpa.ksk.private` représente la clé KSK(Key Signing Key) privée de la zone inverse
* le fichier `K31.178.51.in-addr.arpa.zsk.key` représente la clé ZSK(Zone Signing Key) publique de la zone inverse.
* le fichier `K31.178.51.in-addr.arpa.zsk.private` représente la clé ZSK(Zone Signing Key) privée de la zone inverse.
* le fichier `Kl2-1.ephec-ti.be.zsk.key`contient la clé ZSK(Zone Signing Key) publique de la zone `l2-1.ephec-ti.be`.
* le fichier `Kl2-1.ephec-ti.be.zsk.private`contient la clé ZSK(Zone Signing Key) privée de la zone `l2-1.ephec-ti.be`.
* le fichier `Kl2-1.ephec-ti.be.ksk.key`contient la clé KSK(Key Signing Key) publique de la zone `l2-1.ephec-ti.be`.
* le fichier `Kl2-1.ephec-ti.be.ksk.private`contient la clé KSK(Key Signing Key) privée de la zone `l2-1.ephec-ti.be`.
* le fichier  `l2-1.ephec-ti.be` représente le fichier de zone de la zone `l2-1.ephec-ti.be` 
* le fichier  `l2-1.ephec-ti.be.signed` est le fichier de zone de `l2-1.ephec-ti.be` signée (utilisation de DNSSEC).
* le fichier `named.conf` est le fichier de configuration.

## Web publique
l'organisation des fichiers du web publique est la suivante:

<details>
<summary> organisation des configurations (Web publique)</summary>
<br>
<img src="https://github.com/Amauryeen/EPHEC_projet_admin_2023/assets/114408499/51d2e09e-1356-452d-aaa6-8d1e0470eca7">
</details>

* les deux dossiers `b2b`et `www` contiennent un fichier `index.php` pour les pages web.
* les fichiers `b2b.conf` et `www.conf` contiennent les directives pour le virtual hosting des sites b2b.l2-1.ephec-ti.be et www.l2-1.ephec-ti.be respictivement.
* le fichier `fullchain.pem` contient la clé publique du certificat TLS/SSL obtenu à l'aide de certbot.
le fichier `privkey.pem` contient la clé privée du certificat TLS/SSL obtenu à l'aide de certbot.
le fichier `options-ssl-apache.conf` contient des paramètres de sécurité (en relation avec cetbot).

## Mail
l'organisation des fichiers du m est la suivante:
<details>
<summary> organisation des configurations (mail)</summary>
<br>
<img src="https://github.com/Amauryeen/EPHEC_projet_admin_2023/assets/114408499/54f604fc-c908-4ff7-b8ba-efa744fffb35">
</details>

* le dossier `messages_légitimes` contient deux exemples de messages légitimes qui est utilisé dans la formation de la base de données Bayes, il faut exécuter la commande `sa-learn --ham /app/data/messages_légitimes`
* le dossier `messages_spam` contient deux exemples de messages spam qui est utilisé dans la formation de la base de données Bayes, il faut exécuter la commande `sa-learn --spam /app/data/messages_spam`
* le dossier `dovecot` contient le fichier de configuration `dovecot.conf` et un fichier `users` qui contient les utilisateurs.
* le dossier `postfix` contient un fichier de configuration `main.cf`, un fichier de configuration pour DKIM `opendkim.conf`, un fichier de configuration pour SPF `policyd-spf.conf`, un fichier `spamassassin_header_checks` qui est utilisé par SpamAssassin pour vérifier les en-têtes des messages et les comparer à des règles prédéfinies. Il permet de détecter et de marquer les messages potentiellement indésirables , un fichier `vmailbox`  utilisé par le serveur de messagerie pour définir la structure et les paramètres des boîtes aux lettres virtuelles. Il peut contenir des informations sur les utilisateurs, les chemins d'accès aux boîtes aux lettres, les quotas de stockage, etc..
* le fichier `10-ssl.conf` est utilisé pour configurer les paramètres SSL (Secure Sockets Layer) pour le serveur de messagerie. Il peut inclure des informations sur les certificats SSL, les protocoles de sécurité pris en charge, les clés privées, etc
* le fichier `15-mailboxes.conf`  s'agit d'un fichier de configuration utilisé par le serveur de messagerie pour définir les boîtes aux lettres (mailboxes) disponibles pour les utilisateurs. Il contenient des informations sur les chemins d'accès aux boîtes aux lettres, les autorisations d'accès, etc.
* le fichier `50_custom_rules.cf` est utilisé par un serveur de messagerie pour définir des règles personnalisées de traitement des messages. Les règles définies dans ce fichier peuvent inclure des actions telles que le déplacement des messages vers des dossiers spécifiques, la suppression des messages, etc.
* le fichier `fullchain.pem` contient la clé SSL/TLS publique.
* le fichier `local.cf` utilisé par SpamAssassin, Il contient des paramètres spécifiques pour la configuration locale de SpamAssassin. Ce fichier permet de personnaliser les règles de filtrage et de définir des options spécifiques à votre environnement.
* le fichier `mail.private`contient la clé privée (concernant DKIM)
* le fichier `mail.txt` contient le RR concernant DKIM qu'on a mis dans le SOA publique.
* le fichier `privkey.pem` contient la clé SSL/TLS privée.
* le fichier `spamtest.sieve`est le fichier de configuration pour le système de filtrage de spam spamassassin  utilisant le langage de script Sieve. Il contient des règles qui définissent comment les messages doivent être traités pour détecter et filtrer les spams.

# Comment gérer les nouveaux utilisateurs?
Il est possible d'ajouter de nouveaux utilisateurs, afin qu'ils puissent accéder à leur boite mail. Pour ce faire, il suffit de se rendre sur le conteneur du serveur mail et d'y utiliser la commande `adduser`. Il faut, bien entendu, penser à définir un mot de passe à l'utilisateur avec `passwd`.
<br>(De même si un employé quitte l'entreprise on doit supprimer ses données d'authentification pour lui empêcher par exemple d'envoyer des spams avec l'adresse email de l'entreprise)

# Comment gérer un nouveau site web?

Dans l'exemple ou un nouveau site web est ajouté, il y a plusieurs choses à faire. La première est de définir dans le fichier de zone une entrée pour ce nouveau site web, afin que le SOA puisse le résoudre. Ensuite, il faut configurer Apache via un hôte virtuel de telle sorte qu'il soit en lien avec l'entrée dans le fichier de zone du SOA.

# A quoi il faut faire attention?
* Il faut renouveler le certificat TLS/SSL régulièrement pour avoir accès aux sites web en HTTPS et pour chiffrer les e-mails.On peut utiliser certbot pour ça, exemple: pour générer un certficat pour les deux sites : on peut utiliser la commande `certbot --apache -d www.l2-1.ephec-ti.be -d  b2b.l2-1.ephec-ti.be`
* S'il y a un changement de l'adresse IP du VPS d'une raison ou d'une autre  il faut changer les RRs dans la zone parente (`ephec-ti.be`):
l2-1.ephec-ti.be.  IN NS ns.l2-1.ephec-ti.be.
ns.l2-1.ephec-ti.be. IN A `nouvelle @IP`
* S'il y a un changement dans le fichier de zone de `l2-1.ephec-ti.be`, il faut incrémenter le 'serial' et il faut générer des nouvelles clés ZSK(`dnssec-keygen -a <ALGORITHM> -b <BITS> -n ZONE <ZONENAME>`) et KSK(`dnssec-keygen -f KSK -a RSASHA256 -b <BITS> -n ZONE <ZONENAME>`) puis signer le zone(`dnssec-signzone -3 <salt> -A -N INCREMENT -o <zonename> -t <zonefilename>`).
* la VPS peut recevoir du trafic depuis internet, qui peut être potentiellement dangeureux, donc il faut ouvrir seulement les ports nécessaires ( pour ouvrir un nouveau port: `sudo ufw allow <port>`
* Si le site web b2b change d'IP il faut créer un nouveau utilisateur utilisé par ce site web pour pouvoir avoir accès à la DB : 
CREATE USER '<nom_user>'@'<@IP>' IDENTIFIED BY '<le_mot_de_passe>';
GRANT SELECT ON woodytoys.* TO '<nom_user>'@'<@IP>';
* ...

# En ce qui concerne les mises à jour
Pour les Dockerfiles (de mail, soa_ext et ext_web ...)  on ajoute la commande `RUN apt -y update` qui permet de mettre à jour les paquets disponibles dans les sources de l'APT (Advanced Packaging Tool) du système d'exploitation utilisé dans l'image Docker (dans notre cas ubuntu).
Plus précisément, la commande `apt -y update` met à jour les index de paquets disponibles dans les sources de l'APT, qui sont stockés dans la base de données locale du système. Elle récupère les informations de version et de dépendances des paquets disponibles dans les sources et les stocke localement pour une utilisation ultérieure.
<br>
Dans le Dockerfile on utilise la clause `FROM XXX:latest` ce qui permet lors d'un `docker-compose build` d'aller chercher la dernière image disponible.
<br>
On peut aussi mettre les commandes de la mise à jour (`apt -y update , apt upgrade <nom_du_paquet>`) après l'exécution de la commande `docker exec -ti  nom_du_conteneur /bin/bash` ce qui permet d'éviter de mettre les commandes dans les Dockerfiles et de tester la mise à jour tant que le conteneur est lancé. Il est important de mettre les services à jour individuellement et d'éviter au maximum un bête `apt upgrade` sans nom de paquet.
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