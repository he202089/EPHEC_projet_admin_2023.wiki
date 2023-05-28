# 1. Identification des fonctionnalités depuis le CdC 
L’entreprise dispose 3 sites web 
<br>
    1)Un portail Web public présentant les produits de l’entreprise accessible via l’URL :  [www.woodytoys.be](http://www.woodytoys.be/) 
<br>
    2)Un site de vente en ligne réservé aux revendeurs accessible via l’adresse [b2b.woodytoys.be](http://b2b.woodytoys.be/)
<br>
    3)Un site de gestion interne (ERP)

Le site vitrine([www.woodytoys.be](http://www.woodytoys.be/)) est un site statique en HTML/CSS, les deux autres sites ( b2b et l’intranet) sont des sites dynamiques en PHP/MySQL et ils sont alimentés par une base de données commune.

# 2.Identification des besoins techniques
Pour répondre aux besoins identifiés plus haut, il faudra mettre en place les éléments techniques suivants : 
<br>
 -Des serveurs web qui contiendront les pages web de nos 3 sites.
<br>
 -Une base de données
<br>
 -Location d’un nom de domaine auprès d’un « registar »
<br>
# 3. Choix d'architecture
## 3.1.  Schéma d'architecture de la solution
On a deux possibilités : soit mettre les 3 sites dans un même serveur soit les mettre dans des serveurs différents.
Pour notre cas le deuxième choix est le plus approprié car l’ERP ne doit pas être accessible depuis internet donc on ne va pas le mettre dans la DMZ, donc on va mettre les deux sites [www.woodytoys.be](http://www.woodytoys.be/) et [b2b.woodytoys.be](http://b2b.woodytoys.be/)  dans la DMZ et l’ERP dans la « Trusted zone »comme ça il sera accessible uniquement en interne.

C'est mieux de mettre les deux sites web www.woodytoys.be et b2b.woodytoys.be dans deux serveurs distincts (si un serveur a une panne ,on aura un seul site qui n'est pas accessible au lieu de deux sites qui ne sont pas accessibles) ( et aussi pour séparer la charge de travail),(le plus approprié c'est d'avoir des serveurs de backup en plus) MAIS par simplification et pour mettre en pratique le virtual hosting on a mis les deux sites web dans un même serveur.

## 3.2.  Schéma d'architecture de la solution
<details>
<summary>Schéma d'architecture</summary>
<br>
<img src="https://github.com/Amauryeen/EPHEC_projet_admin_2023/assets/114408499/550097d3-2fc7-493d-9e38-db598ca0a1ca">
</details>

# 4. Sélection du logiciel serveur web
## 4.1. Identification des critères de sélection 
<br>
-On aura besoin d’un serveur web sécurisé pour garantir au maximum la confidentialité et les données de l’entreprise et de ces clients.(serveur maintenu régulièrement et utilise HTTPS)
<br>
-Il faut un serveur open source puisque WoodyToys s’intéresse aux aspects développement durable.
<br>
-L'infrastructure devant être déployée sur containers, le logiciel devra être compatible avec un système Linux.
<br>
-Le serveur web doit être compatible avec PHP et MySQL vu que nos sites dynamiques utilisent ces deux derniers.
<br>

## 4.2. Identification de candidats
Il existe plusieurs serveur web  open source :
<br>
•	Apache HTTP Server - "Le projet Apache HTTP Server est un effort visant à développer et à maintenir un serveur HTTP open-source pour les systèmes d'exploitation modernes, y compris UNIX et Windows. L'objectif de ce projet est de fournir un serveur sécurisé, efficace et extensible qui offre des services HTTP en phase avec les normes HTTP actuelles.

Le serveur HTTP Apache ("httpd") a été lancé en 1995 et est le serveur web le plus populaire sur Internet depuis avril 1996. Il a fêté son 25e anniversaire en tant que projet en février 2020."[1]
<br>
•	Nginx - "NGINX Open Source ou NGINX (prononcé [ˌɛndʒɪnˈɛks] et également orthographié Nginx ou nginx) est un logiciel libre de serveur Web (ou HTTP) ainsi qu'un proxy inverse écrit par Igor Sysoev, dont le développement a débuté en 2002 pour les besoins d'un site russe à très fort trafic (Rambler). La documentation est disponible dans plusieurs langues. C'est depuis avril 2019, le serveur web le plus utilisé au monde d'après Netcraft, ou le deuxième serveur le plus utilisé d'après W3techs. "[2]
<br>
•	Lighttpd - "lighttpd (prononcé /lighty/) est un serveur web sécurisé, rapide, conforme et très flexible qui a été optimisé pour les environnements à haute performance. lighttpd utilise efficacement la mémoire et le processeur et utilise moins de ressources que d'autres serveurs web populaires. Son ensemble de fonctionnalités avancées (FastCGI, CGI, Auth, Output-Compression, URL-Rewriting et bien plus encore) font de lighttpd le serveur web idéal pour tous les systèmes, petits et grands. lighttpd est publié sous la licence Open Source BSD révisée."[3]
<br>
•	Caddy - "Le serveur web Caddy est un serveur web extensible, multiplateforme, open-source écrit en Go.
Le nom "Caddy" fait référence à la fois à une aide pour les tâches fastidieuses, et à une manière d'organiser de multiples parties en un système simplifié. A la base, Caddy est une plateforme extensible pour déployer des services de longue durée ("apps") en utilisant une configuration unique et unifiée qui peut être mise à jour en ligne avec une API REST. Les distributions officielles de Caddy sont livrées avec un ensemble de modules standards qui incluent le serveur HTTP, l'automatisation TLS, et les apps PKI. Il est surtout connu pour ses fonctionnalités HTTPS automatiques."[4]
<br>
•	Cherokee - "Cherokee est un serveur web très performant. Il est très rapide, flexible et facile à configurer. Il prend en charge les technologies les plus répandues aujourd'hui : FastCGI, SCGI, PHP, CGI, SSI, connexions cryptées TLS et SSL, hôtes virtuels, authentification, encodage à la volée, équilibrage de charge, fichiers journaux compatibles avec Apache, équilibreur de base de données, mises à jour et mises à niveau sans interruption, proxy HTTP inversé, et bien plus encore."[5]
<br>
•	Tomcat - "Tomcat est un [serveur HTTP](https://fr.wikipedia.org/wiki/Serveur_HTTP) à part entière(https://fr.wikipedia.org/wiki/Apache_Tomcat#cite_note-javaword2008-6). De plus, il gère les [servlets](https://fr.wikipedia.org/wiki/Servlet) et les [JSP](https://fr.wikipedia.org/wiki/JavaServer_Pages) (par un compilateur Jasper compilant les pages JSP pour en faire des servlets). Tomcat a été écrit en [langage Java](https://fr.wikipedia.org/wiki/Java_(langage)). Il peut donc s'exécuter via la [machine virtuelle Java](https://fr.wikipedia.org/wiki/Machine_virtuelle_Java) sur n'importe quel [système d'exploitation](https://fr.wikipedia.org/wiki/Syst%C3%A8me_d%27exploitation) la supportant."[6]

## 4.3. Comparatif des logiciels serveurs web
[7]
<table>
    <thead>
        <tr>
            <td></td>
            <td>https </td>
            <td>Virtual hosing</td>
            <td>IPv6 </td>
            <td>HTTP2 </td>
            <td>QUIC </td>
            <td>HTTP3 </td>
            <td>PHP </td>
            <td>Dernière mise à jour </td>
        </tr>
     </thead>
        <tr>
            <td>Appache </td>
            <td>oui </td>
            <td>oui</td>
            <td>oui </td>
            <td>oui </td>
            <td>non </td>
            <td>non </td>
            <td>oui </td>
            <td>07/04/23 </td>
        </tr>
        <tr>
            <td>Nginx </td>
            <td>oui </td>
            <td>oui</td>
            <td>oui </td>
            <td>oui </td>
            <td>non </td>
            <td>oui </td>
            <td>oui </td>
            <td>23/05/23 </td>
        </tr>
        <tr>
            <td>Lighthttps  </td>
            <td>oui</td>
            <td>oui</td>
            <td>oui </td>
            <td>oui </td>
            <td>non </td>
            <td>non </td>
            <td>oui </td>
            <td>10/05/23 </td>
        </tr>
        <tr>
            <td>Caddy </td>
            <td>oui </td>
            <td>oui</td>
            <td>oui </td>
            <td>oui </td>
            <td>oui </td>
            <td>oui </td> 
            <td>oui </td>
            <td>25/04/22 </td>
        </tr>
        <tr>
            <td>Cherokee  </td>
            <td>oui </td>
            <td>oui</td>
            <td>oui</td>
            <td>/ </td>
            <td>/ </td>
            <td>/ </td>
            <td>oui </td>
            <td>10/10/21</td>
        </tr>
        <tr>
            <td> Tomcat </td>
            <td>oui </td>
            <td>oui</td>
            <td>oui </td>
            <td>oui </td>
            <td>/ </td>
            <td>/ </td>
            <td>oui </td>
            <td>09/05/23</td>
        </tr>
</table>
<br>
/=Ce n'est pas connu  

* "Les serveurs Web open source Apache et NGINX diffèrent essentiellement par la façon dont ils traitent les demandes Client entrantes (requêtes). Alors qu’Apache est basé sur une architecture orientée sur les processus, la gestion des connexions NGINX repose sur un algorithme de traitement basé sur les évènements. Ceci permet de traiter les demandes de manière à économiser les ressources, même si elles sont reçues simultanément d’un grand nombre de connexions. Ceci est annoncé, entre autres, par les développeurs de NGINX, comme un avantage majeur par rapport au serveur HTTP Apache. Cependant, à partir de la version 2.4, le programme offre également la possibilité d’implémenter des évènements. Les différences se situent donc dans les détails.[8]

* L’architecture événementielle de NGINX, d’autre part, permet d’obtenir la simultanéité sans avoir besoin d’un processus ou d’un Thread supplémentaire pour chaque nouvelle connexion. Un seul processus NGINX peut gérer simultanément des milliers de connexions HTTP. Ceci est réalisé par un mécanisme de boucle, appelé Event-loop (boucle d‘événement). Ceci permet aux demandes Client d’être traitées de manière asynchrone au sein d’un même thread.[8]

* Contrairement au serveur Web Apache, où le nombre de processus actifs ou de Threads ne peut être limité que par des valeurs minimales et maximales, NGINX offre un modèle de processus prévisible qui est parfaitement adapté au matériel. Ceci inclut un processus maître, l’assistant traite le Cache-loader, le gestionnaire de cache, ainsi qu’un certain nombre de processus Worker qui sont définis précisément via la configuration, et ajustés au nombre de cœurs de processeur.[8]

* Ces deux serveurs Web permettent de livrer des pages Web dynamiques. Mais tandis qu’Apache utilise des modules pour interpréter et exécuter le code lui-même, NGINX sous-traite cette étape à un serveur d’application externe.[8]

* "NGINX – prononcé comme « Engine X » – est l’un des serveurs les plus fiables en termes d’évolutivité et de vitesse. Il s’agit également de l’un des serveurs web dont la croissance est la plus rapide du secteur, puisqu’il a atteint la deuxième place en termes de parts de marché.[9]

* Tout comme Apache, NGINX est un logiciel libre et gratuit.
NGINX est particulièrement populaire en raison de sa capacité à croître et à augmenter le trafic, tout en étant facile à faire évoluer sur un matériel minimal. De plus, il est excellent pour servir rapidement les fichiers statiques.[9]

* L’inconvénient de l’architecture orientée processus est qu’Apache doit créer de nombreux processus lorsqu’il traite un grand nombre de demandes. Cela peut entraîner une forte consommation de ressources, provoquant des problèmes de serveur tels qu’un chargement lent des pages Web et des pannes de site.[9]
* L’architecture événementielle de NGINX permet de répartir efficacement les demandes des clients entre les processus de travail, ce qui rend ce serveur web plus performant qu’Apache en termes d’évolutivité.[9]

* Étant donné que NGINX peut traiter des milliers de requêtes sans difficulté, même sur des systèmes de faible puissance, ce serveur web convient aux sites web à fort trafic, tels que les moteurs de recherche, les sites de commerce électronique et les services de stockage en nuage. En outre, de nombreux réseaux de diffusion de contenu (CDN) populaires comme MaxCDN et Cloudflare utilisent également NGINX pour la diffusion de contenu." 
Lorsqu’il s’agit de servir du contenu statique, NGINX est plus rapide qu’Apache car il met en cache les fichiers statiques pour les rendre disponibles dès qu’ils sont demandés.[9]

* Contrairement à Apache, NGINX ne prend pas en charge la configuration au niveau du répertoire. Bien que cela puisse sembler être un inconvénient, cela joue en faveur de ses utilisateurs car cela permet d’augmenter les performances du site.[9]

* NGINX sécurise votre serveur en n’autorisant aucune configuration supplémentaire, car seule une personne disposant de l’autorisation de root peut modifier les paramètres de votre serveur et de votre site.[9]

* NGINX offre également plusieurs contrôles de sécurité prêts à l’emploi. L’un d’entre eux est la limitation du taux, qui réduit le taux de requête entrant à une valeur typique pour les clients réels, et aide à protéger votre serveur contre les attaques DDoS.[9]

* La limitation du débit de NGINX est également utilisée pour protéger les serveurs d’applications en amont contre un trop grand nombre de demandes d’utilisateurs à la fois.[9]

[10]La chaîne Youtube de CyberPanel a fait une comaraison entre Apache et Nginx avec 4 scénarios de test en utilisant le protocole HTTPS:
<br>
1) Un petit fichier statique

<br>

![image](https://user-images.githubusercontent.com/114408499/225532919-a03dd2f2-edd6-468e-99f7-a7ac1598d5d6.png)

<br>

![image](https://user-images.githubusercontent.com/114408499/225533055-085a3040-ec9b-4a40-a1f8-9a5e0eb38576.png)

<br>

=>C'est presque la même chose(nginx est  mieux)

<br>
2)Un  2ème fichier statique  plus volumineux que le premier

<br>

![image](https://user-images.githubusercontent.com/114408499/225533919-5d1001ff-4fe7-49c2-98bf-b2ca27bd5dce.png)

<br>

![image](https://user-images.githubusercontent.com/114408499/225534033-fa07d2a5-2a68-4494-b7ee-dee045488340.png)

<br>

=>Nginx est mieux dans ce test

<br>

3)un fichier PHP

<br>

![image](https://user-images.githubusercontent.com/114408499/225534820-0f1b6ff0-52ab-47b6-9c1f-13942953afb4.png)

<br>

![image](https://user-images.githubusercontent.com/114408499/225535048-ffe2c7ec-2dc1-4354-b48c-978665e29e59.png)

<br>

=>C'est presque la même chose(nginx est mieux)

<br>

4)un fichier WordPress

<br>

![image](https://user-images.githubusercontent.com/114408499/225535672-eff84e7c-9f85-4046-b6d3-fbd412cccc18.png)

<br>

![image](https://user-images.githubusercontent.com/114408499/225535780-e8baf609-9df4-4048-ba99-d79d47b4831e.png)

<br>

=>Nginx est mieux dans ce test

<br>

# 5.Indications de configuration:

<br>

  -Base de données: créer les tables,les autorisations,la sécurité,sauvegarde et restauration,connexion à la base de données
<br>

  -Serveur web: la sécurité,gestion des fichiers et leurs autorisations,redirection,restriction d'accès

<br>

# 6.Conclusion:

<br>

* C’est difficile de choisir entre Apache et Nginx mais on peut utiliser Nginx dans notre projet puisqu’il est plus adapté pour être utilisé  comme serveur pour les sites statiques et de plus en plus populaire pour les sites dynamiques.En plus Nginx consomme moins de ressources ce qui est bien pour le développement durable.

<br>


# 7. Bibliographie
Remarque: chatGPT  peut permettre de trouver des pistes pour les réflexions et c'était juste un point de départ.
<br>
[1] : site d'Apache, https://httpd.apache.org/ , consulté le 27/05/2023
<br>
[2] : Wikipedia, https://fr.wikipedia.org/wiki/NGINX , consulté le 27/05/2023
<br>
[3] : site de lighttpd, https://www.lighttpd.net/ , consulté le 27/05/2023
<br>
[4] : Wikipedia, https://en.wikipedia.org/wiki/Caddy_(web_server) , consulté le 27/05/2023
<br>
[5] : site de Cherokee, http://cherokee-project.com/doc/basics_why_cherokee.html, consulté le 27/05/2023
<br>
[6] : Wikipedia, https://fr.wikipedia.org/wiki/Apache_Tomcat , consulté le 27/05/2023
<br>
[7] : Wikipedia, https://en.wikipedia.org/wiki/Comparison_of_web_server_software, consulté le 27/05/2023
<br>
[8] : site de IONOS, https://www.ionos.fr/digitalguide/serveur/know-how/nginx-vs-apache/ , publié le 03/03/2023, consulté le 27/05/2023
<br>
[9] : site de Cherokee, https://www.hostinger.fr/tutoriels/apache-vs-nginx#NGINX_vs_Apache_-_Apercu_general , publié le 09/03/2023, consulté le 27/05/2023
<br>
[10]: chaîne Youtube CyberPanel, https://www.youtube.com/watch?v=3YRJLKkK7Hc , vidéo publiée le 21/03/22 , consulté le 07/03/23



***
> Analyse rédigée par JEBBARI Mounir.