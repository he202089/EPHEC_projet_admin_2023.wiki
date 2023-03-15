# 1. Identification des fonctionnalités depuis le CdC 
L’entreprise dispose 3 sites web 
<br>
    1)Un portail Web public présentant les produits de l’entreprise accessible via l’URL :  [www.woodytoys.be](http://www.woodytoys.be/) 
<br>
    2)Un site de vente en ligne réservé aux revendeurs accessible via l’adresse         b2b.woodytoys.be  
<br>
    3)Un site de gestion interne (ERP)

Le site vitrine([www.woodytoys.be](http://www.woodytoys.be/)) est un site statique en HTML/CSS, les deux autres sites ( b2b et l’intranet) sont des sites dynamiques en PHP/MySQL et ils sont alimentés par une base de données commune.

# 2.Identification des besoins techniques
Pour répondre aux besoins identifiés plus haut, il faudra mettre en place les éléments techniques suivants : 
<br>
 -Un serveur web qui contiendra les pages web
<br>
 -Une base de données
<br>
 -Location d’un nom de domaine auprès d’un « registar »
<br>
# 3. Choix d'architecture
## 3.1.  Schéma d'architecture de la solution
On a deux possibilités : soit mettre les 3 sites dans un même serveur soit les mettre dans des serveurs différents.
Pour notre cas le deuxième choix est le plus approprié car l’ERP ne doit pas être accessible depuis internet donc on ne va pas le mettre dans la DMZ, donc on va mettre les deux sites [www.woodytoys.be](http://www.woodytoys.be/) et b2b.woodytoys.be  dans la DMZ et l’ERP dans la « Trusted zone »comme ça il sera accessible uniquement en interne.

## 3.2.  Schéma d'architecture de la solution
<details>
<summary>Schéma d'architecture</summary>
<br>
<img src="https://user-images.githubusercontent.com/114408499/223381021-a8de439a-3419-436d-a4f6-6377738af091.png">
</details>

# 4. Sélection du logiciel serveur web
## 4.1. Identification des critères de sélection 
<br>
-On aura besoin d’un serveur web sécurisé pour garantir au maximum la confidentialité et les données de l’entreprise et de ces clients.
<br>
-Il faut un serveur open source puisque WoodyToys s’intéresse aux aspects développement durable.
<br>
-L'infrastructure devant être déployée sur containers, le logiciel devra être compatible avec un système Linux.
<br>  
-Le serveur doit disposer de performances acceptées pour assurer une bonne gestion du trafic et un temps de réponse le plus court possible
<br>
-Le serveur web doit être compatible avec PHP et MySQL vu que nos sites dynamiques utilisent ces deux derniers.
<br>

## 4.2. Identification de candidats
Il existe plusieurs serveur web  open source :
<br>
•	Apache HTTP Server - l'un des serveurs web open source les plus populaires et largement utilisés dans le monde. Il est maintenu par la fondation Apache et est compatible avec une variété de systèmes d'exploitation, y compris Linux, UNIX, Windows et macOS
<br>
•	Nginx - un serveur web open source léger, rapide et performant. Il est couramment utilisé pour les sites web à forte demande et est compatible avec les principaux systèmes d'exploitation.
<br>
•	Lighttpd - un serveur web open source rapide, léger et performant, adapté aux sites web à forte demande. Il est compatible avec une variété de systèmes d'exploitation, y compris Linux, UNIX, macOS et Windows.
<br>
•	Caddy - un serveur web open source facile à utiliser et flexible, offrant une configuration automatique et une sécurité avancée. Il est compatible avec une variété de systèmes d'exploitation, y compris Linux, UNIX, macOS et Windows.
<br>
•	Cherokee - un serveur web open source rapide, léger et facile à configurer. Il est compatible avec une variété de systèmes d'exploitation, y compris Linux, UNIX, macOS et Windows.
<br>
•	Tomcat - un serveur web open source pour Java qui est rapide et facile à utiliser. Il est compatible avec une variété de systèmes d'exploitation, y compris Linux, UNIX, macOS et Windows.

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
        </tr>
        <tr>
            <td> Tomcat  </td>
            <td>oui </td>
            <td>oui</td>
            <td>oui </td>
            <td>oui </td>
            <td>/ </td>
            <td>/ </td>
            <td>oui </td>
        </tr>
   
</table>

/=Ce n'est pas connu  

-"Le serveur web open source le plus compatible avec PHP est Apache HTTP Server. Apache est un serveur web populaire et stable, qui a une longue histoire de prise en charge de PHP. Il est compatible avec toutes les versions de PHP et offre une grande flexibilité et une grande personnalisation grâce à des modules tiers."[2]

- "Nginx est souvent considéré comme plus adapté à une utilisation avec Docker en raison de sa légèreté et de sa conception modulaire.
En effet, Nginx est conçu pour être facilement extensible grâce à ses modules, ce qui permet aux développeurs de personnaliser le serveur web en fonction de leurs besoins spécifiques. De plus, Nginx utilise moins de ressources système que Apache, ce qui peut être bénéfique dans un environnement Docker où les ressources peuvent être limitées." [3]

-"En général, Apache est un choix populaire pour les sites web dynamiques, car il offre une grande flexibilité grâce à ses modules tiers et sa prise en charge complète de PHP. Apache est également utilisé depuis longtemps pour les applications web dynamiques, ce qui signifie qu'il existe une grande communauté de développeurs et une documentation abondante pour résoudre les problèmes courants. Cependant, Nginx est de plus en plus populaire pour les sites web dynamiques en raison de sa rapidité et de sa légèreté. Nginx est conçu pour gérer de grandes quantités de trafic, ce qui en fait un choix solide pour les sites web à forte charge. De plus, Nginx est souvent utilisé en combinaison avec Apache, agissant en tant que proxy inverse pour améliorer les performances et la sécurité du serveur."[4]

-"Les deux serveurs web open source, Apache et Nginx, sont bien adaptés pour héberger des sites web statiques avec HTML/CSS. Cependant, Nginx est souvent considéré comme une option plus appropriée pour les sites web statiques en raison de sa conception légère et de sa capacité à gérer de grandes quantités de trafic."[5]

# 5.Conclusion
-C’est difficile de choisir entre Apache et Nginx mais on peut utiliser Nginx dans notre projet puisqu’il est plus adapté pour être utilisé dans un environnement Docker et comme serveur pour les sites statiques et de plus en plus populaire pour les sites dynamiques.En plus Nginx consomme moins de ressources ce qui est bien pour le développement durable
<br>

-Indications de configuration:
<br>

  Base de données: créer les tables,les autorisations,la sécurité,sauvegarde et restauration
<br>

  Serveur web: la sécurité,gestion des fichiers et leurs autorisations,redirection 




# 6. Bibliographie
[1] : https://en.wikipedia.org/wiki/Comparison_of_web_server_software
<br>
[2] :chatGPT ( prompt : quel est le serveur web open source le plus compatible avec PHP ?)
<br>
[3] : chatGPT ( prompt :qui est le plus compatible avec un environnement docker apache HTTP Server ou nginx?)
<br>
[4] : chatGPT ( prompt :quel serveur web est plus adapté à un site web dynamique Apache ou nginx?)
<br>
[5] : chatGPT ( prompt :quel serveur web est plus adapté à un site web statique avec HTML/CSS Apache ou nginx?)


***
> Analyse rédigée par JEBBARI Mounir.