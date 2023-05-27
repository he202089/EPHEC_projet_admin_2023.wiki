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
 -Trois serveurs web qui contiendront les pages web de nos 3 sites.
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
<img src="https://user-images.githubusercontent.com/32741920/225356804-6695f7f9-5104-4ab7-a08d-2849d8e6fd77.png">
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
[1]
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
            <td>07/03/23 </td>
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
            <td>13/12/22 </td>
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
            <td>10/02/23 </td>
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
            <td>28/02/22 </td>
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
            <td>24/02/23</td>
        </tr>
</table>
<br>
/=Ce n'est pas connu  

-"Le serveur web open source le plus compatible avec PHP est Apache HTTP Server. Apache est un serveur web populaire et stable, qui a une longue histoire de prise en charge de PHP. Il est compatible avec toutes les versions de PHP et offre une grande flexibilité et une grande personnalisation grâce à des modules tiers."[2]

- "Nginx est souvent considéré comme plus adapté à une utilisation avec Docker en raison de sa légèreté et de sa conception modulaire.
En effet, Nginx est conçu pour être facilement extensible grâce à ses modules, ce qui permet aux développeurs de personnaliser le serveur web en fonction de leurs besoins spécifiques. De plus, Nginx utilise moins de ressources système que Apache, ce qui peut être bénéfique dans un environnement Docker où les ressources peuvent être limitées." [3]

-"En général, Apache est un choix populaire pour les sites web dynamiques, car il offre une grande flexibilité grâce à ses modules tiers et sa prise en charge complète de PHP. Apache est également utilisé depuis longtemps pour les applications web dynamiques, ce qui signifie qu'il existe une grande communauté de développeurs et une documentation abondante pour résoudre les problèmes courants. Cependant, Nginx est de plus en plus populaire pour les sites web dynamiques en raison de sa rapidité et de sa légèreté. Nginx est conçu pour gérer de grandes quantités de trafic, ce qui en fait un choix solide pour les sites web à forte charge. De plus, Nginx est souvent utilisé en combinaison avec Apache, agissant en tant que proxy inverse pour améliorer les performances et la sécurité du serveur."[4]

-"Les deux serveurs web open source, Apache et Nginx, sont bien adaptés pour héberger des sites web statiques avec HTML/CSS. Cependant, Nginx est souvent considéré comme une option plus appropriée pour les sites web statiques en raison de sa conception légère et de sa capacité à gérer de grandes quantités de trafic."[5]

[6]La chaîne Youtube de CyberPanel a fait une comaraison entre Apache et Nginx avec 4 scénarios de test en utilisant le protocole HTTPS:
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
-C’est difficile de choisir entre Apache et Nginx mais on peut utiliser Nginx dans notre projet puisqu’il est plus adapté pour être utilisé dans un environnement Docker et comme serveur pour les sites statiques et de plus en plus populaire pour les sites dynamiques.En plus Nginx consomme moins de ressources ce qui est bien pour le développement durable.

<br>


# 7. Bibliographie
Remarque: chatGPT  peut permettre de trouver des pistes pour les réflexions et c'était juste un point de départ.
<br>
[1] : site d'Apache, https://httpd.apache.org/ , consulté le 27/05/2023
[2] : Wikipedia, https://fr.wikipedia.org/wiki/NGINX , consulté le 27/05/2023
[3] : site de lighttpd, https://www.lighttpd.net/ , consulté le 27/05/2023
[4] : Wikipedia, https://en.wikipedia.org/wiki/Caddy_(web_server) , consulté le 27/05/2023
[5] : site de Cherokee, http://cherokee-project.com/doc/basics_why_cherokee.html , consulté le 27/05/2023
[6] : Wikipedia, https://fr.wikipedia.org/wiki/Apache_Tomcat , consulté le 27/05/2023
[1] : Wikipedia, https://en.wikipedia.org/wiki/Comparison_of_web_server_software, consulté le 07/03/23
<br>
[2] :chatGPT ( prompt : quel est le serveur web open source le plus compatible avec PHP ?),consulté le 07/03/23
<br>
[3] : chatGPT ( prompt :qui est le plus compatible avec un environnement docker apache HTTP Server ou nginx?),consulté le 07/03/23
<br>
[4] : chatGPT ( prompt :quel serveur web est plus adapté à un site web dynamique Apache ou nginx?),consulté le 07/03/23
<br>
[5] : chatGPT ( prompt :quel serveur web est plus adapté à un site web statique avec HTML/CSS Apache ou nginx?),consulté le 07/03/23
[6]: chaîne Youtube CyberPanel, https://www.youtube.com/watch?v=3YRJLKkK7Hc , vidéo publiée le 21/03/22 , consulté le 07/03/23

***
> Analyse rédigée par JEBBARI Mounir.