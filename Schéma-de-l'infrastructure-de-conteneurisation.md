[Voir le schéma](https://www.figma.com/file/WE27iWD6sILDpLd6VhW4nR/Sch%C3%A9mas?node-id=0%3A1&t=GCHzcsPvTSwknlCq-1)

![Infra](https://github.com/Amauryeen/EPHEC_projet_admin_2023/assets/114408499/73b4374e-cfbe-4d01-ad32-be6762ac9863)


# Explications

Le schéma montre tout d'abord l'hôte, le VPS utilisé pour faire tourner les conteneurs via Docker Engine. Ce VPS englobe la totalité des conteneurs qui seront utilisés. Il est connecté à un routeur (en Ethernet), qui lui est connecté à Internet. Ce dernier est quant à lui connecté à notre premier pare-feu qui gère l'accès à la DMZ. Un second pare-feu connecté directement au premier gère l'accès à l'Intranet de l'entreprise.

* les ports 25, 143, 587, 993 seront liés avec le conteneur du mail.
* le port 53 sera lié avec le soa externe
* les ports 80 et 443 seront lié au conteneur web
* le port 22 sera pour la connexion ssh.

## Conteneurs

Les ports sont sous le format `port_hôte:port_conteneur/protocole_transport`.
| Nom du conteneur | Nom complet | Adresse IPv4 | Ports | Protocole | Service | Zone | Description |
| ---------------- | ----------- | ------------ | ----- | --------- | ------- | ---- | ----------- |
| ext_firewall     | Pare-feu externe | | | | UFW | DMZ | Gère l'accès à la DMZ |
| ext_soa          | SOA externe | 192.168.2.1 | 53:53/tcp<br>53:53/udp | DNS | Bind9 | DMZ | Stocke les informations du domaine |
| ext_www_web      | Site externe principal | 192.168.2.2 | 443:443/tcp | HTTPS | NGINX | DMZ | Gère le site web externe principal |
| ext_b2b_web      | Site externe B2B | 192.168.2.3 | 443:443/tcp | HTTPS | NGINX | DMZ | Gère le site web externe B2B |
| ext_mail         | Mail externe | 192.168.2.4 | 993:993/tcp<br>465:465/tcp | IMAP<br>SMTP | Dovecot<br>Postfix | DMZ | Gère les e-mails |
| ext_vpn          | VPN externe | 192.168.2.20 | 1194:1194/udp | OpenVPN |  OpenVPN | DMZ | Gère l'accès à l'Intranet depuis l'extérieur |
| ext_db           | BDD externe | 192.168.3.1 | 3306:3306/tcp | MySQL |  MySQL | DMZ | Stocke les données des sites web de façon sécurisée |
| int_firewall     | Pare-feu interne | | | | UFW | Intranet | Gère l'accès à l'Intranet |
| int_resolver     | Résolveur interne | 192.168.1.1 | 53:53/tcp<br>53:53/udp | DNS | Bind9 | Intranet | Gère le DNS interne |
| int_erp_web      | Site interne principal | 192.168.1.2 | 443:443/tcp | HTTPS | NGINX | Intranet | Gère le site web interne principal |
| int_test_computer_one | PC de test 1 | 192.168.5.1 | | | | Intranet | Permet de tester l'Intranet en tant que "Commerciaux" |
| int_test_computer_two | PC de test 2 | 192.168.7.1 | | | | Intranet | Permet de tester l'Intranet en tant que "Hangar" |

## Volumes

On n'utilise ici qu'un volume, `ext_db_data`, qui permet de garder les données de la base de données de façon permanente même si les conteneurs redémarrent ou plantent. Il n'est pas nécessaire d'avoir des volumes pour les autres conteneurs car ils utilisent des données statiques.

## Quid du schéma réseau?

On remarque ici que nous avons des postes internes, `int_test_computer_one` et `int_test_computer_two`, qui simulent des employés de l'entreprise, très pratiques pour effectuer des tests. Les pare-feu devront être correctement implémentés pour éviter toute intrusion externe dans l'Intranet, ou pire, dans la base de données. Il faudra effectuer un lien entre cette dernière et les sites web, et ce lien doit être sécurisé.