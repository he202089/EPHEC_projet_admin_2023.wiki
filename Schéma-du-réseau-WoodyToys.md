[Voir le schéma](https://www.figma.com/file/5NzUH53hKMH9nVsapqJU05/sch%C3%A9ma-admin?node-id=0%3A1&t=m2553Sfk4TKpz26m-1)

![image](https://user-images.githubusercontent.com/32741920/225356804-6695f7f9-5104-4ab7-a08d-2849d8e6fd77.png)

# Explications

Ce schéma montre deux réseaux différents.

## Client
Il s'agit du réseau d'un client externe à l'entreprise, qui viendrait visiter le site web de WoodyToys. On ne contrôle pas son réseau, il agit comme un utilisateur lambda. Il ne doit avoir accès qu'aux services en DMZ, à moins d'utiliser le VPN de l'entreprise qui lui donnerait un accès interne sécurisé.

## WoodyToys
Il s'agit du réseau de l'entreprise Woodytoys. Le réseau possède deux pare-feu. L'un sert à contrôler l'accès à la DMZ, et l'autre sert à contrôler l'accès au réseau interne de l'entreprise.

### DMZ
Ces services sont accessibles par l'extérieur. On évite d'y mettre des services trop sensibles tels que la base de données ou les services internes.
Les services qui s'y trouvent:
* SOA public;
* Web externe (www);
* Web externe (b2b);
* Mail: le serveur mail qui permet de recevoir (IMAP) et d'envoyer des e-mails (SMTP). Nous utilisons IMAP pour pouvoir garder en stockage les e-mails, certains pouvant être très importants (comptabilité, commerciaux);
* VPN: le service qui permet d'accéder au réseau interne depuis l'externe d'une façon sécurisée.

### Secured DMZ
Cette zone permet d'ajouter une couche de protection supplémentaire à la base de données en lui rajoutant un pare-feu. Les sites web doivent pouvoir y récupérer des données.
Le service qui s'y trouve:
* Base de données.

### Trusted Zone
Zone des services internes de l'entreprise.
Les services qui s'y trouvent:
* Résolveur et SOA internes;
* ERP: le site de logiciels de l'entreprise.

### Postes utilisateurs internes
Chaque sous-réseau d'utilisateurs possède 254 addresses IPv4 utilisables pour les postes.
Ces utilisateurs peuvent accéder à tous les services internes et externes par le biais du VPN.

On a plusieurs sous-réseaux d'utilisateurs:
* Direction;
* Commerciaux;
* Comptabilité;
* Hangar;
* Secrétariat;
* Atelier.
