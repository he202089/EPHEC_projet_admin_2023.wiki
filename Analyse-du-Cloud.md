# 1. Introduction

Cette analyse sert de réflexion approfondie quant au choix de la solution d'hébergement qui sera utilisée pour faire fonctionner les différents services du projet.

# 2. Identification des besoins fonctionnels

Le client a mentionné une multitude de demandes qu'il souhaite voir réalisées dans le cadre du projet, telles que:
* un hébergement délocalisé;
* les services conteneurisés sur l'hébergement;
* un accès aux services internes malgré l'hébergement délocalisé.

D'autres demandes optionnelles et connexes au temps disponible ont été mentionnées, telles que:
* une réflexion sur le respect du développement durable et de l'écologie;
* un déploiement automatique de l'infrastructure complète sur base de fichiers de configuration;
* un système centralisé de monitoring de l’infrastructure;
* un système de gestion de fichiers partagés.

# 3. Identification des besoins techniques

À l'aide des besoins fonctionnels, on peut identifier les besoins techniques qui en découlent, tels que:
* la location d'un service d'hébergement;
* la séparation des services en conteneurs;
* la mise en place de volumes et de réseaux pour les conteneurs;
* la mise en place d'un VPN pour accéder aux services internes.

## 3.1. Réseaux
Concernant les réseaux, chaque service fera partie d'un sous-réseau (seul ou partagé avec d'autres services). Les conteneurs d'un même sous-réseau pourront communiquer ensemble sans restriction, car ils ont été isolés ensemble à cet effet. Certains conteneurs pourront communiquer avec d'autres qui sont en dehors, dépendamment de la configuration.

## 3.2. Stockage
Certains services comme la base de données ont besoin d'un stockage permanent. Nous voulons à tout prix éviter de perdre les données enregistrées dans la base de données si le conteneur vient à planter ou redémarrer. Dans ce but, nous utiliserons des volumes. Les volumes sont permanents et ne seront pas supprimés en cas d'extinction du conteneur. Chaque conteneur qui en nécessite un disposera de son propre volume.

# 4. Identification des choix architecturaux

Pour satisfaire à l'utilisation de conteneurs, il faut apporter une réflexion quant au service cloud qui sera utilisé. Nous pouvons en distinguer trois principals:
* le **Platform as a Service**: ce service consiste à mettre à disposition du développeur un environnement à la demande. Le développeur ne doit pas gérer l'infrastructure de serveurs, de réseau, de stockage et de base de données; [1][2]
* l'**Infrastucture as a Service**: ce service consiste à louer une infrastructure chez un hébergeur cloud. L'entreprise a ensuite le contrôle sur l'hyperviseur et peut plus aisément répartir les charges de travail par rapport à ses besoins; [1][2]
   * le **VPS**: on peut distinguer le VPS comme faisant partie de l'IaaS. Il s'agit d'une machine virtuelle qui fonctionne sous un hyperviseur. L'entreprise n'a donc pas le contrôle sur le réseau, l'hyperviseur ou le stockage. Elle a cependant un contrôle total sur la machine virtuelle. [3]
   * le **Container as a Service**: ce dernier permet de déployer facilement des conteneurs en fournissant une plateforme de gestion. L'hébergeur s'occupe ensuite de les déployer. [4]
* le **Software as a Service**: avec ce service, c'est l'hébergeur cloud qui gère les applications et et l'infrastructure utilisée. [1][2]

## 4.1. Choix du service cloud
Le SaaS n'est pas un choix pertinent. L'hébergeur cloud gère tout, ce qui ne nous est pas pratique pour mettre en place les conteneurs. Le PaaS quant à lui peut être un choix intéressant, mais nous préfèrerons un autre type. L'IaaS est le meilleur des trois services pour notre utilisation, cependant il implique un budget élevé ainsi qu'un gâchis de ressources. Il n'est pas nécessaire d'avoir un serveur complet dans ce cas. Le CaaS, sous-catégorie de l'IaaS, semble être un choix tout intéressant, cependant il ne nous donne qu'accès aux conteneurs et pas au serveur qui va avec. **C'est pourquoi on va préférer un VPS**, sorte de IaaS, qui est moins flexible mais plus léger. L'utilisation d'un VPS permet de ne louer que ce que l'on a besoin sans aller dans le superflu, ce qui est une bonne solution pour contribuer à consommer le moins de ressources possibles. Le VPS nous permettra de gérer tout l'OS et ce qui tourne dessus pour l'optimiser au mieux. Nous ne gèrerons pas l'infrastructure comme l'IaaS le permet, car ce n'est pas nécessaire.

# 5. Choix des solutions d'hébergement

Nous cherchons donc un hébergeur cloud de VPS. Plusieurs options s'offrent à nous, telles que:
* Hostinger;
* LWS;
* OVH;
* PlanetHoster;
* IONOS;
* AWS;
* Microsoft Azure;
* Google Cloud;
* Something.Host.

Nous choisirons le dernier, **Something.Host**, pour plusieurs raisons:
* son coût: les VPS sont très peu onéreux (3.99€ pour l'offre la plus basse) et les coûts sont adaptés à nos besoins. Nous voulons limiter nos dépenses tout en profitant d'une qualité optimale; [5]
* la puissance: les serveurs sont puissants (3.10GHz de fréquence boostée avec des processeurs Intel Xeon Gold) et répondent rapidement; [5]
* la flexibilité: plusieurs offres se présentent à nous pour configurer notre serveur. En augmantant le prix, c'est la RAM, le stockage et les coeurs virtuels qui augmentent aussi. Dans une optique de confort, nous choisirons le VPS à 7.99€ proposant 4096MB de RAM, 40Go de stockage et 2 coeurs virtuels. Un seul coeur virtuel étant déjà pas mal puissant, un second permettra de gérer toute surcharge éventuelle; [5]
* l'intérêt écologique: les VPS sont loués chez Hetzner, qui a un intérêt particulier pour le bien-être de la planète. [6]

Il esssentiel de noter que ce dernier point est important. Nous avons besoin d'un serveur fiable et puissant, qui vient d'un hébergeur qui porte une attention particulière a l'environnement. Nous avons comparé les coûts et performances des différents hébergeurs et Something.Host semblait être l'hébergeur avec le meilleur rapport qualité-prix, ayant un point bonus pour son intérêt pour la planète. Il convient donc pour la location du VPS.

# 6. Conclusion

Dans le cadre du projet, nous utiliserons donc un VPS loué chez Something.Host. L'offre choisie a un coût de 7.99€ par mois, pour 4096MB de RAM, 40Go de stockage et 2 coeurs virtuels de processeur Intel Xeon Gold. Le VPS sera divisé en plusieurs sous-réseaux. Les conteneurs seront lancés via Docker Compose et certains auront leur propre volume pour stocker les données non-volatiles.

# 6.1. Configurations

Plusieurs élements sont à prendre en compte pour la configuration du VPS:
* il faut qu'il soit à jour avec toutes les dernières mises à jour de sécurité;
* le Docker Engine doit être installé;
* l'accès en SSH doit être activé sur le port 22;
* des utilisateurs doivent être créés pour les administrateurs pour éviter l'utilisation de "root". Les administateurs ont l'accès à "sudo";
* une liaison avec le répertoire GitHub doit être effectuée afin de pouvoir facilement récupérer les mises à jour.

# 7. Bibliographie

## 7.1. Bing AI

Une intelligence artificielle _(Bing AI)_ a été utilisée afin de simplifier les recherches. Cette intelligence artificielle utilise le moteur de recherche _Bing_ afin d'effectuer ses recherches. Chaque demande est accompagnée des sources d'où elle provient. J'ai pris le soin de vérifier si les sources qu'elle utilise sont fiables et utiles à cette analyse. Je ne me suis pas basé sur ce que l'intelligence artificielle me disait mais plutôt sur les sources qu'elle me fournissait. En faire usage me permet d'être mieux compris et de plus vite rassembler les informations utiles.

Des exemples de prompts utilisés sont:
* (4.) Qu'est ce que le Container as a Service? Se rapproche-t-il du IaaS? [4]
* (4.1.) Quels sont les services de cloud computing qui existent? [1][2]
* (4.1.) Le VPS fait-il partie de l'IaaS? [3]
* (5.1.) Quels sont les meilleurs hébergeurs cloud de VPS?

## 7.2. Références

[1] Cisco, [Qu'est ce que le cloud computing ?](https://www.cisco.com/c/fr_fr/solutions/cloud/what-is-cloud-computing.html), consulté le 7 mars 2023
<br>[2] Microsoft Azure, [Qu’est-ce que le cloud computing ?](https://azure.microsoft.com/fr-fr/resources/cloud-computing-dictionary/what-is-cloud-computing/), consulté le 7 mars 2023
<br>[3] Datacenters.com, [What Is The Difference Between VPS And Cloud IaaS?](https://www.datacenters.com/news/what-is-the-difference-between-vps-and-cloud-iaas), publié le 3 avril 2015, consulté le 7 mars 2023
<br>[4] IAN BUCHANAN, Atlassian, [What is containers as a service?](https://www.atlassian.com/microservices/cloud-computing/containers-as-a-service), consulté le 13 mars 2023
<br>[5] SomethingHost, [Intel Xeon Gold VPS Hosting](https://something.host/en/products/vps/intel), consulté le 7 mars 2023
<br>[6] Hetzner, [Environmental protection](https://www.hetzner.com/unternehmen/umweltschutz/), consulté le 7 mars 2023

***
> Analyse rédigée par GROTARD Amaury.