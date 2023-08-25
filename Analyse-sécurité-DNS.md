## Quels sont les biens à protéger? 
Dans notre cas, il y a le soa interne, externe et le resolver mais pas seulement. 

**Les zones de DNS** : zones de DNS contiennent des enregistrements DNS, associant des noms de domaine à des adresses IP.

**Les configurations de serveur**: La configuration du serveur contient des informations sur la configuration et l'utilisation des serveurs DNS.

**Les informations d'identification**:  Les informations d'identification permettent de se connecter au serveur qui contient le DNS et faire d'éventuelle modification.

**Les enregistrements DNS**: Les enregistrements DNS contiennent des informations sur les noms de domaine, les adresses IP et les enregistrements de messagerie.

**La réputation de l'entreprise**: Le DNS est un des principal élément d'une entreprise sur internet. SI le client se rend compte de qu'il sont piégé du à une attaque comme du spoofing ou que le site est indisponible pour ddos. Le client va retenir que la société n'est pas fiable. En cas de spoofing, si le site est redirigé sur un site web ressemblant un hameçonnage (phishing) peut être mis en place 


# Quelles sont leurs vulnérabilités et les menaces qui en découlent?

Ils y a plusieurs type de vulnérabilités et de menaces comme : Attaques par déni de service (DoS), Attaques de déni de service distribuées (DDoS) ,Attaques de spoofing DNS , Attaques par cache poisoning, Vulnérabilités du logiciel (bind 9), Attaques de reconnaissance, Vulnérabilités de l’OS :  

**Attaques par déni de service (DoS)** : Le principe de cette attaque, est qu’une machine envoie plein de requête vers un serveur DNS en même temps dans le but de surcharger le serveur Dns et de le rendre inaccessible.  

**Attaques de déni de service distribuées (DDoS)** : similaire à une attaque DOS mais avec plusieurs machines souvent des machines infectées (Zombies). Le but est d’inonder de requête simultanées avec plusieurs machines sur un même serveur DNS. 

**Attaques de spoofing DNS** : est une technique pour pour manipuler le système de noms de domaine afin de rediriger le trafic vers un serveur malveillant en falsifiant les informations de réponse DNS pour rediriger vers une adresse IP différente. 
 
**Attaques par cache poisoning**: est une technique qui permet de falsifier les informations stockées dans le cache d'un serveur DNS. Cette attaque permet de rediriger le trafique vers une Ip ou un site web malveillant.  

 

**Vulnérabilités du logiciel (bind 9)** : Tout logiciel peut s’avérer avoir des vulnérabilités et ces vulnérabilités permettent de down ou d’entrer dans le serveur physique.  

**Attaques de reconnaissance** : le but est d’obtenir des informations sur le serveur physique, comme son réseaux via des scans de ports. Trouver l’os du serveur, des infos utilisateurs ou du social engineering.  

[5]**Vulnérabilités de l’OS** : Un système d’exploitation peuvent posséder des vulnérabilités de sécurités. Comme des erreurs de programmations au sein de l’os. Des failles d’authentification qui permettent à l’attaquant de se faire passer pour un user via une faille.  

**Pour chaque menace, quels sont les risques associés ?** Risque = probabilité d’occurrence de la menace x impact de la menace :

| **_titre menace_**                               | **_Probabilité_**  | **_Impact_**      | **_Risque_**     |   |
|----------------------------------------------------|--------------------|-------------------|------------------|---|
| **Attaques par déni de service (DoS) :**           | _Moyenne_          | _Élevé_           | _Moyen à élevé_  |   |
| **Attaques de déni de service distribuées (DDoS)** | _Moyenne à élevée_ | _Élevé_           | _élevé_          |   |
| **Attaques de spoofing DNS**                       | _Faible à moyenne_ | _Élevé_           | _moyen_          |   |
| **Attaques par cache poisoning**                   | _Faible à moyenne_ | _moyen à Élevé_   | _moyen_          |   |
| **Vulnérabilités du logiciel**                     | _faible_           | _moyen à Élevé_   | _faible_         |   |
| **Attaques de reconnaissance**                     | _Moyenne à élevée_ | _faible à moyen_  | _moyen à élevée_   |   |
| **Vulnérabilités de l'OS**                         | _faible_           | _moyen à Élevé_   | _faible à moyen_ |   |

Attaques par déni de service (DoS) : 
Le risque de rendre les serveurs DNS indisponibles, provoquant des interruptions de service pour les utilisateurs légitimes à cause d'un utilisateurs malveillants .
Risque de perturbation des activités, de perte de productivité et de réputation. 

Attaques par déni de service distribué (DDoS) : 
Le risque de surcharger le serveur DNS avec trop de trafic, rendant ainsi le serveur inaccessible aux bons utilisateurs à cause d'utilisateurs malveillants.
Le risque d'interruption des services Internet, de perte de revenus et d'atteinte à la réputation de l'entreprise. 

Attaques de spoofing DNS : 
Le risque de rediriger les utilisateurs vers des sites Web malveillants, les exposant à des attaques de phishing ou à des logiciels malveillants.
Le risque de voler des informations sensibles, telles que les informations d'identification des utilisateurs, compromettant ainsi la confidentialité et l'équilibre des données. 

Attaques par cache poisoning : 
Le risque est de donner aux utilisateurs des fausses informations qui pourrait les conduire à accéder a un mauvais site Web ou à révéler des informations sensibles.
Le risque de compromettre la confiance des utilisateurs dans l'exactitude des informations fournies par les serveurs DNS si. 

Vulnérabilité logicielle (Bind 9)
: 
Les vulnérabilités connues peuvent être utilisées pour accéder à un serveur DNS, compromettre sa sécurité et obtenir des informations sensibles.
Le risque de Down le serveur DNS, ce qui peut entraîner la non utilisation par les utilisateurs .

Attaques de reconnaissance :
Le risque de fournir aux possibles attaquants des informations sur des vulnérabilités du réseau, du service et du serveur DNS facilite la préparation d'attaques plus ciblées.
Risque de compromettre la confidentialité et l'intégrité des informations stockées sur les serveurs DNS certaines de ses informations peuvent porter atteinte à l'entreprise ou sa réputation.

Vulnérabilités de l'OS :
Risque d'exploiter des vulnérabilités du système d'exploitation (OS) pour accéder au serveur DNS, compromettre leur sécurité et accéder à des informations sensibles.
Risque d'interruption des opérations normales du serveur DNS  qui entraîne l'incapacité à fournir le service aux utilisateurs qui utilisent le service DNS .

# Classer les menaces en fonction du risque

**Risque élevé**:<br/>
Attaques de déni de service distribuées (DDoS)<br/>
Vulnérabilités du logiciel (bind 9)<br/>


**Risque moyen à élevé**:<br/>
Attaques par déni de service (DoS)<br/>
Attaques de reconnaissance<br/>


**Risque moyen**:<br/>
Attaques de spoofing DNS<br/>
Attaques par cache poisoning<br/>
Vulnérabilités de l'OS<br/>


# Identifier les contre-mesures:

**Dans le cadre de DDOS:**
Isoler le trafic malveillant, en mettant en place des outils de filtrage qui détecte les attaques et bloque le trafic en fonction d'une adresse ip blacklisté ou d'un trafic anormal.

Surveiller le trafic: Il existe des outils comme SolarWinds qui permettent de détecter et de prévenir les attaques DDoS en surveillant les journaux d'événements provenant de nombreuses sources, comme les pare-feu ou les routeurs.

Mettre en place un DNS load balancing: ça permet répartir la charge entre plusieurs serveurs DNS, par exemple via DNS Round Robin.

**Pour Vulnérabilités du logiciel (bind 9):**<br/>
En mettant à jour régulièrement BIND9, en limitant l'accès au logiciel et ses fichiers de configuration à certains utilisateur (comme Root) et en limitant l'accès au fichier physique avec CHmod

**Attaques par déni de service (DoS): **
Similaire aux attaques DDOS

**Attaques de reconnaissance:**
Mise en place d'un pare-feu et filtrer le trafic non autorisé. Mettre en place des outils de monitoring réseaux qui permet de voir en direct ce qu'il se passe au niveau du réseaux. Mettre de l'authentification forte sur les serveur physique comme l'acces ssh par clé. Le serveur physique dans une salle sécurisé, pour éviter qu'un malandrin ou toute autres personnes mal attentionnée se connecte via un port console ou autre au serveur physique. 

**Attaques par cache poisoning:**
Mettre en place DNSSEC : ce protocole qui permet de nous garantir l'intégrité et l'authenticité des réponses DNS en utilisant des signatures numériques

**Vulnérabilités de l'OS:**: Pour ce type de vulnérabilité; Il faut mettre en place un firewall pour limiter l'acces au port dans ce cas si juste rajouter le SSH pour un acces distant. Mettre à jour l'os et les drivers, pour combler les Vulnérabilités de sécurité, noyau, pilotes, ... Mettre à jour les logiciel tiers, notamment ceux intégré à l'os.


# Mettre en place les contre-mesures:

**Pour la zone interne soa et resolver:**
 
Opter pour le filtrage de trafic : Établir des mécanismes de filtrage afin de repérer et stopper les requêtes nuisibles en se fondant sur des règles détectant des éventuelles actions inhabituelles, ou en se référant aux schémas typiques des attaques de type DoS.

il faut mettre mettre à jour l'os et la version de bind 9 via aptitude. Mettre en place un pare-feu comme UFW et laisser les port 53 en tcp et udp ouvert uniquement. Dans le cadre de docker, il faut exposer le port 53 vers la machine hôte via expose en (tcp et udp) également.  




**Pour Le SOA externe:**

**Mettre en place DNSSEC:** Il va nous permettre de nous prémunir contre le cache Poisoning. On génere deux paires de clés.
Ensuite on va activer dans les fichiers named.conf.option de bind 9 l'option  dnssec-enable et dnssec-validation. Ensuite on doit inclure les fichier ksk et zsk dans le fichier de zone. Puis il faut signer notre zone et rajouter dans named.conf.local file “db.irrashai.net.signed”
**Mettre en place un pare-feu** comme UFW et laisser les port 53 en (udp et tcp) ouvert uniquement.  Dans le cadre de docker, il faut exposer le port 53 vers la machine hôte via expose en tcp et udp également. 

# Documenter les risques résiduels:
Dans les risques résiduels, il y a des risques où nous avons pas de pouvoir actuellement de les contrer. <br/>
Par exemple: **Les pannes physique de la machine**, en cas de panne physique comme nous avons pas de redondance (ex: pour limiter les couts). Le serveur/ service DNS qu'il soit interne ou externe hébergé sur cette machine physique serait impacté avec pour conséquence une indisponibilité. <br/>
**Les pannes de connexion internet**: Pour le soa externe et le resolver en cas de perte de connexion internet du au FAI ces services seront indisponible. <br/>
Un changement d'ip externe inattendu par le FAI rendrait le soa externe ainsi que le resolver indisponible car la délégation redirige vers l'ip externe de notre server. <br/> 


# Assurer la maintenance (plan de suivi, monitoring, stratégies de réaction/mitigation, …):

Pour suivre les modifications et la disponibilités, être notifier en cas de problème. Le mieux est d'utiliser **sucuri**. Il permet de connaitre  **disponibilité** du site web en donnant des statistiques depuis les 4 coins du monde. Vous recevrez une **alerte via sms,mail,appel vocal** en cas d'indisponibilité ou de temps de réponse trop lent. 
Il prévient en cas de problèmes dns comme une indisponibilité ou un changement d'enregistrement comme pour le web via **sms,mail,appel vocal** 
Il aide et prévient dans la détection de vulnérabilité dns comme un dns mal protégé en effectuant des tests. 
Il préviens en cas de traffic suspect ou anormal comme du ddos. 

Néanmoins, cette solution à un cout important entre 199.99(basic) $499.99(buisiness)/an pour un usage entreprise je mets ci-joint un tableau comparatif des différents plans.<br/>
<img width="519" alt="image" src="https://github.com/Amauryeen/EPHEC_projet_admin_2023/assets/64141240/406fc341-326f-4815-97a5-a10e65d46ae1">



Liens utilisé pour la recherche: 

https://www.varonis.com/fr/blog/guide-de-securite-dns#:~:text=La%20sécurité%20des%20DNS%20comprend,autre%20endroit%20de%20votre%20réseau

https://www.it-connect.fr/chapitres/dns-et-securite-quels-sont-les-risques/

https://www.cloudflare.com/fr-fr/learning/dns/dns-security/

https://www.cloudflare.com/fr-fr/learning/ddos/dns-amplification-ddos-attack/  

https://www.ionos.fr/digitalguide/serveur/securite/dns-spoofing/  

https://en.wikipedia.org/wiki/Cache_poisoning  

https://attack.mitre.org/tactics/TA0043/  


