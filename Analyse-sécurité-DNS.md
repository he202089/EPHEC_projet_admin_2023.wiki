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

| **_titre menaces _**                               | **_Probabilité_**  | **_Impact_**      | **_Risque_**     |   |
|----------------------------------------------------|--------------------|-------------------|------------------|---|
| **Attaques par déni de service (DoS) :**           | _Moyenne_          | _Élevé_           | _Moyen à élevé_  |   |
| **Attaques de déni de service distribuées (DDoS)** | _Moyenne à élevée_ | _Élevé_           | _élevé_          |   |
| **Attaques de spoofing DNS**                       | _Faible à moyenne_ | _Élevé_           | _moyen_          |   |
| **Attaques par cache poisoning**                   | _Faible à moyenne_ | _moyen à Élevé_   | _moyen_          |   |
| **Vulnérabilités du logiciel**                     | _faible _          | _moyen à Élevé_   | _faible_         |   |
| **Attaques de reconnaissance**                     | _Moyenne à élevée_ | _faible à moyen _ | _moyen à élevée_ |   |
| **Vulnérabilités de l'OS**                         | _faible _          | _moyen à Élevé_   | _faible à moyen_ |   |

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
Vulnérabilités de l'OS<br/>

**Risque moyen à élevé**:<br/>
Attaques par déni de service (DoS)<br/>
Attaques de reconnaissance<br/>

**Risque moyen**:<br/>
Attaques de spoofing DNS<br/>
Attaques par cache poisoning<br/>


# Identifier les contre-mesures:

# Mettre en place les contre-mesures:

# Documenter les risques résiduels:
# Assurer la maintenance (plan de suivi, monitoring, stratégies de réaction/mitigation, …):


