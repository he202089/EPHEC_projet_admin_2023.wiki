[Voir le schéma](https://www.figma.com/file/5NzUH53hKMH9nVsapqJU05/sch%C3%A9ma-admin?node-id=0%3A1&t=m2553Sfk4TKpz26m-1)

![2023_03_15-15_35_55](https://user-images.githubusercontent.com/32741920/225342962-c6030637-3fa5-4e00-8c3f-3c6bb44ed319.png)

# Explications

Ce schéma montre deux réseau différents.

## Client
Il s'agit du réseau d'un client externe à l'entreprise, qui viendrait visiter le site web de WoodyToys. On ne contrôle pas son réseau, il agit comme un utilisateur lambda.

## WoodyToys
Il s'agit du réseau de l'entreprise Woodytoys. Le réseau possède deux pare-feu. L'un sert à contrôler l'accès à la DMZ, et l'autre sert à contrôler l'accès au réseau interne de l'entreprise.

### DMZ 1
Les services qui s'y trouvent:
* SOA public;
* Web externe (www);
* Web externe (b2b);
* Mail: le serveur mail qui permet de recevoir et d'envoyer des e-mails;
* VPN: le service qui permet d'accéder au réseau interne depuis l'externe d'une façon sécurisée.

### DMZ 2
Cette zone permet d'ajouter une couche de protection supplémentaire à la base de données en lui rajoutant un pare-feu.
Le service qui s'y trouve:
* Base de données.

### Trusted Zone
Les services qui s'y trouvent:
* Résolveur et SOA internes:
* ERP: le site de logiciels de l'entreprise.

### Postes utilisateurs internes
Chaque sous-réseau d'utilisateurs possède 254 addresses IPv4 utilisables pour les postes.

On a plusieurs sous-réseaux d'utilisateurs:
* Direction;
* Commerciaux;
* Comptabilité;
* Hangar;
* Secrétariat;
* Atelier.
