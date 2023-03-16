[Voir le schéma](https://www.figma.com/file/WE27iWD6sILDpLd6VhW4nR/Sch%C3%A9mas?node-id=0%3A1&t=GCHzcsPvTSwknlCq-1)

![Infra (3)](https://user-images.githubusercontent.com/32741920/225677446-e2b35260-c1ec-4787-a20a-d143dab780cb.png)

# Explications

Le schéma montre tout d'abord l'hôte, le VPS utilisé pour faire tourner les conteneurs via Docker Engine. Ce VPS englobe la totalité des conteneurs qui seront utilisés. Il est connecté à un routeur (en Ethernet), qui lui est connecté à Internet. Ce dernier est quant à lui connecté à notre premier pare-feu qui gère l'accès à la DMZ. Un second pare-feu connecté directement au premier gère l'accès à l'Intranet de l'entreprise.

## Conteneurs

Les ports sont sous le format `port_hôte:port_conteneur/protocole_transport`.
| Nom du conteneur | Nom complet | Adresse IPv4 | Ports | Protocole | Service | Zone | Description |
| ---------------- | ----------- | ------------ | ----- | --------- | ------- | ---- | ----------- |
| ext_firewall     | Pare-feu externe | | | | UFW | DMZ | Gère l'accès à la DMZ |
| ext_soa          | SOA externe | 192.168.2.1 | 53:53/tcp<br>53:53/udp | DNS | Bind9 | DMZ | Stocke les informations du domaine |
| ext_www_web      | Site externe principal | 192.168.2.2 | 443:443/tcp | HTTPS | NGINX | DMZ | Gère le site web principal |
| ext_b2b_web      | Site externe B2B | 192.168.2.3 | 443:443/tcp | HTTPS | NGINX | DMZ | Gère le site web B2B |
| ext_mail         | Mail externe | 192.168.2.4 | 993:993/tcp<br>465:465/tcp | IMAP<br>SMTP | | DMZ | Gère les e-mails |
| ext_vpn          | VPN externe | 192.168.2.20 | 1194:1194/udp | OpenVPN |  OpenVPN | DMZ | Gère l'accès à l'Intranet |