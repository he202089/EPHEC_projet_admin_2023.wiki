## Quels sont les biens à protéger? 
**Les zones de DNS** : zones de DNS contiennent des enregistrements DNS, associant des noms de domaine à des adresses IP.

**Les configurations de serveur**: La configuration du serveur contient des informations sur la configuration et l'utilisation des serveurs DNS.

**Les informations d'identification**:  Les informations d'identification permettent de se connecter au serveur qui contient le dns et faire d'éventuelle modification.

**Les enregistrements DNS**: Les enregistrements DNS contiennent des informations sur les noms de domaine, les adresses IP et les enregistrements de messagerie.


# Quelles sont leurs vulnérabilités et les menaces qui en découlent?

Ils y a plusieurs type de vulnérabilités et de menaces comme : Attaques par déni de service (DoS), Attaques de déni de service distribuées (DDoS) ,Attaques de spoofing DNS , Attaques par cache poisoning, Vulnérabilités du logiciel (bind 9), Attaques de reconnaissance, Vulnérabilités de l’OS :  

**Attaques par déni de service (DoS)** : Le principe de cette attaque, est qu’une machine envoie plein de requête vers un serveur DNS en même temps dans le but de surcharger le serveur Dns et de le rendre inaccessible.  

**Attaques de déni de service distribuées (DDoS)** : similaire à une attaque DOS mais avec plusieurs machines souvent des machines infectées (Zombies). Le but est d’inonder de requête simultanées avec plusieurs machines sur un même serveur DNS. 

**Attaques de spoofing DNS** : est une technique pour pour manipuler le système de noms de domaine afin de rediriger le trafic vers un serveur malveillant en falsifiant les informations de réponse DNS pour rediriger vers une adresse IP différente. 
 
**Attaques par cache poisoning**: est une technique qui permet de falsifier les informations stockées dans le cache d'un serveur DNS. Cette attaque permet de rediriger le trafique vers une Ip ou un site web malveillant.  

 

**Vulnérabilités du logiciel (bind 9)** : Tout logiciel peut s’avérer avoir des vulnérabilités et ces vulnérabilités permettent de down ou d’entrer dans le serveur physique.  

**Attaques de reconnaissance** : le but est d’obtenir des informations sur le serveur physique, comme son réseaux via des scans de ports. Trouver l’os du serveur, des infos utilisateurs ou du social engineering.  

**Vulnérabilités de l’OS** : Un système d’exploitation peuvent posséder des vulnérabilités de sécurités. Comme des erreurs de programmations au sein de l’os. Des failles d’authentification qui permettent à l’attaquant de se faire passer pour un user via une faille.  

**Pour chaque menace, quels sont les risques associés ?** Risque = probabilité d’occurrence de la menace x impact de la menace :
Attaques de déni de service distribuées (DDoS)
Attaques par déni de service (DoS)
Attaques de spoofing DNS
Attaques par cache poisoning
Vulnérabilités de l'OS
Vulnérabilités du logiciel (bind 9)
# Classer les menaces en fonction du risque 
# Identifier les contre-mesures
# Mettre en place les contre-mesures
# Documenter les risques résiduels
# Assurer la maintenance (plan de suivi, monitoring, stratégies de réaction/mitigation, …)

