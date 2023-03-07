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
* la mise en place d'un VPN pour accéder aux services internes.

# 4. Identification des choix architecturaux

## 4.1. Orchestration des conteneurs

## 4.2. Services cloud

Pour satisfaire à l'utilisation de conteneurs, il faut apporter une réflexion quant au service cloud qui sera utilisée. Nous pouvons en distinguer trois principales:
* le **Platform as a Service**: ce service consiste à mettre à disposition du développeur un environnement à la demande. Le développeur ne doit pas gérer l'infrastructure de serveurs, de réseau, de stockage et de base de données; [1][2]
* l'**Infrastucture as a Service**: ce service consiste à louer une infrastructure chez un hébergeur cloud. L'entreprise a ensuite le contrôle sur l'hyperviseur et peut plus aisément répartir les charges de travail par rapport à ses besoins; [1][2]
   * le **VPS**: on peut distinguer le VPS comme faisant partie de l'IaaS. Il s'agit d'une machine virtuelle qui fonctionne sous un hyperviseur. L'entreprise n'a donc pas le contrôle sur le réseau, l'hyperviseur ou le stockage. Elle a cependant un contrôle total sur la machine virtuelle. [3]
* le **Software as a Service**: avec ce service, c'est l'hébergeur cloud qui gère les applications et et l'infrastructure utilisée. [1][2]

## 4.2.1. Choix du service cloud
Le SaaS n'est pas un choix pertinent. L'hébergeur cloud gère tout, ce qui ne nous est pas pratique pour mettre en place les conteneurs. Le PaaS quant à lui peut être un choix intéressant, mais nous préfèrerons un autre type. L'IaaS est le meilleur des trois services pour notre utilisation, cependant il implique un budget élevé ainsi qu'un gâchis de ressources. Il n'est pas nécessaire d'avoir un serveur complet dans ce cas. **C'est pourquoi on va préférer un VPS**, sorte de IaaS, qui est moins flexible mais plus léger. L'utilisation d'un VPS permet de ne louer que ce que l'on a besoin sans aller dans le superflu, ce qui est une bonne solution pour contribuer à consommer le moins de ressources possibles.

# 5. Choix des solutions d'hébergement


# 6. Conclusion


# 7. Bibliographie

## 7.1. Bing AI

Une intelligence artificielle _(Bing AI)_ a été utilisée afin de simplifier les recherches. Cette intelligence artificielle utilise le moteur de recherche _Bing_ afin d'effectuer ses recherches. Chaque demande est accompagnée des sources d'où elle provient. J'ai pris le soin de vérifier si les sources qu'elle utilise sont fiables et utiles à cette analyse. Je ne me suis pas basé sur ce que l'intelligence artificielle me disait mais plutôt sur les sources qu'elle me fournissait. En faire usage me permet d'être mieux compris et de plus vite rassembler les informations utiles.

Des exemples de prompts utilisés sont:
* Quels sont les services de cloud computing qui existent? [1][2]
* Le VPS fait-il partie de l'IaaS? [3]

## 7.2. Références

1. [cisco.com](https://www.cisco.com/c/fr_fr/solutions/cloud/what-is-cloud-computing.html#~les-services-de-cloud-computing), consulté le 7 mars 2023
2. [azure.microsoft.com](https://azure.microsoft.com/fr-fr/resources/cloud-computing-dictionary/what-is-cloud-computing/), consulté le 7 mars 2023
3. [datacenters.com](https://www.datacenters.com/news/what-is-the-difference-between-vps-and-cloud-iaas), consulté le 7 mars 2023, publié le 3 avril 2015

***
> Analyse rédigée par GROTARD Amaury.