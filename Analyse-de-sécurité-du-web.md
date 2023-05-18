# 1.	Quels sont les biens à protéger ? 
Les biens qui doivent être protégés sont nombreux, parmi eux on peut citer :
* La réputation de l’entreprise WoodyToys et ses employés car la réputation et la e-réputation est très importante lorsqu’on a un business, des partenariats…
* Le serveur web doit être protégé contre les attaques.
* Le conteneur Docker qui contient notre serveur web.
* Les données sensibles des clients et de l’entreprise.
* Les connexions réseau utilisées par le serveur web.
* L’accès administrateur.
# 2.	Quelles sont leurs vulnérabilités et les menaces qui en découlent ?  
* Le serveur Web : le serveur web peut être vulnérable à des attaques telles que les attaques par force brute, les attaques par injection de code malveillant ou les attaques de déni de service. Les menaces qui en découlent peuvent inclure la compromission du serveur, l'indisponibilité du serveur ou la perte de données.
* Les conteneurs Docker : Les conteneurs Docker peuvent être vulnérables à des attaques telles que les attaques par compromission de conteneurs ou les attaques par déni de service. Les menaces qui en découlent peuvent inclure la compromission de l'environnement Docker, l'indisponibilité des conteneurs ou la perte de données.
*Les données sensibles : Les données stockées sur le serveur web  peuvent être vulnérables à des attaques telles que le vol de données, les attaques par injection de code malveillant ou les attaques par force brute. Les menaces qui en découlent peuvent inclure la compromission de données confidentielles, la violation de la confidentialité des utilisateurs ou la perte de confiance des clients.
* Les connexions réseau : Les connexions réseau peuvent être vulnérables à des attaques telles que le sniffing de paquets ou les attaques de redirection de trafic. Les menaces qui en découlent peuvent inclure la compromission des connexions réseau, la perte de confidentialité des données ou la falsification des connexions réseau.
* Les accès administratifs : Les accès administratifs peuvent être vulnérables à des attaques telles que les attaques par force brute ou les attaques par phishing. Les menaces qui en découlent peuvent inclure la compromission des accès administratifs, la perte de contrôle sur le serveur ou la perte de données.
# 3.	Pour chaque menace, quels sont les risques associés ?  
## 3.1 	Risques associés à la vulnérabilité du serveur web :
* Perturbation de l'activité : Le serveur web peut être endommagé ou indisponible, entraînant une interruption ou une perturbation de l'activité de l'entreprise ou du projet.
* Perte de données : Le serveur web peut perdre des données importantes ou critiques, ce qui peut entraîner une perte de temps et de ressources pour les récupérer.
* Sanctions légales : Les violations de la sécurité du serveur web peuvent entraîner des sanctions légales, telles que des amendes ou des poursuites judiciaires.
## 3.2 	Risques associés à la vulnérabilité des conteneurs Docker :
* Perturbation de l'activité : Les conteneurs Docker peuvent être endommagés ou indisponibles, entraînant une interruption ou une perturbation de l'activité de l'entreprise ou du projet.
* Perte de données : Les conteneurs Docker peuvent perdre des données importantes ou critiques, ce qui peut entraîner une perte de temps et de ressources pour les récupérer.
* Sanctions légales : Les violations de la sécurité des conteneurs Docker peuvent entraîner des sanctions légales, telles que des amendes ou des poursuites judiciaires.
## 3.3.	 Risques associés à la vulnérabilité des données sensibles :
* Perte de confidentialité : Les données sensibles peuvent être volées ou divulguées, entraînant une perte de confidentialité pour les utilisateurs ou les propriétaires de données.
* Perturbation de l'activité : Les données sensibles peuvent être endommagées, entraînant une interruption ou une perturbation de l'activité de l'entreprise ou du projet.
* Sanctions légales : La violation de la confidentialité des données peut entraîner des sanctions légales, telles que des amendes ou des poursuites judiciaires.
## 3.4	Risques associés à la vulnérabilité des connexions réseau :
* Compromission des connexions réseau : Les connexions réseau peuvent être compromises, ce qui peut entraîner la perte de confidentialité des données ou la falsification des conn exions.
* Attaques par déni de service (DDoS) : Les connexions réseau peuvent être submergées par des attaques par déni de service, entraînant une indisponibilité du service pour les utilisateurs légitimes.
* Sanctions légales : Les violations de la sécurité des connexions réseau peuvent entraîner des sanctions légales, telles que des amendes ou des poursuites judiciaires.
# 4.	Classement des menaces en fonction du risque 
## 4.1   Vulnérabilité du serveur Nginx :
* Risque élevé : perturbation de l'activité, perte de données et sanctions légales.
* Probabilité d'occurrence élevée : Le serveur Nginx est un élément central du système, et une vulnérabilité dans son code ou sa configuration peut être exploitée pour perturber le fonctionnement normal du système.
## 4.2	Vulnérabilité des conteneurs Docker :
* Risque faible à modéré : perturbation de l'activité, perte de données et sanctions légales.
* Probabilité d'occurrence faible à modérée : Les conteneurs Docker sont relativement nouveaux dans l'environnement de développement et de déploiement des applications, et leur sécurité peut être compromise si les bonnes pratiques ne sont pas suivies ou si les correctifs de sécurité ne sont pas appliqués régulièrement.
## 4.3	Vulnérabilité des données sensibles :
* Risque élevé : perte de confidentialité des données sensibles, perturbation de l'activité et sanctions légales.
* Probabilité d'occurrence élevée : Si les données sensibles sont stockées sans aucune protection adéquate, ou si les accès aux données sensibles ne sont pas correctement contrôlés, les risques de violation de la confidentialité des données peuvent être très élevés.
## 4.4	Vulnérabilité des connexions réseau :
* Risque modéré : compromission des connexions sécurisées, attaques par déni de service (DDoS) et sanctions légales.
* Probabilité d'occurrence modérée : Les connexions réseau peuvent être exposées à des attaques depuis l'Internet, mais elles peuvent être protégées efficacement par des mesures de sécurité appropriées.

# 5.	Les contre-mesures
Voici quelques exemples de contre-mesures pour chaque menace : 
## 5.1 	Vulnérabilité du serveur Nginx      
* Application de correctifs de sécurité réguliers pour le serveur Nginx et pour les systèmes d'exploitation sous-jacents.
* Mise en place de pare-feux pour limiter l'accès au serveur depuis Internet.
* Configuration correcte du serveur Nginx pour minimiser les risques de vulnérabilités.
## 5.2  Vulnérabilité des conteneurs Docker :
* Application régulière de correctifs de sécurité pour les images Docker.
* Utilisation de conteneurs Docker avec des contrôles de sécurité intégrés pour minimiser les vulnérabilités.
* Mise en place de mesures de sécurité pour limiter les risques de compromission des conteneurs Docker.
## 5.3 	Vulnérabilité des données sensibles :
* Utilisation de la cryptographie pour protéger les données sensibles en transit et au repos.
* Mise en place d'une gestion des accès et des identités pour contrôler l'accès aux données sensibles.
* Application de normes et de bonnes pratiques en matière de sécurité pour la collecte, le stockage et la gestion des données sensibles.
## 5.4  Vulnérabilité des connexions réseau :
* Mise en place de connexions sécurisées (SSL/TLS) pour protéger les connexions réseau.
* Configuration correcte des protocoles de sécurité pour limiter les risques d'attaques par déni de service (DDoS).
* Utilisation de pare-feux pour filtrer le trafic entrant et sortant.
# 6.	Mise en place des contre-mesures
* Mettre en place les correctifs de sécurité : s'Assurez que le serveur web, les systèmes d'exploitation sous-jacents et les images Docker sont à jour avec les derniers correctifs de sécurité pour minimiser les risques de vulnérabilités connues.
* Configurer les pare-feux : Configurez les pare-feux pour limiter l'accès au serveur web depuis Internet et pour filtrer le trafic entrant et sortant. Utilisez également des pare-feux applicatifs pour filtrer le trafic HTTP/HTTPS et minimiser les risques d'attaques par injection SQL et autres attaques de sécurité.
* Utiliser la cryptographie : Utilisez la cryptographie pour protéger les données sensibles en transit et au repos. Utilisez des certificats SSL/TLS pour protéger les connexions réseau et les communications entre les applications web et les bases de données.
* Mettre en place des tests de sécurité réguliers : Mettez en place des tests de sécurité réguliers pour identifier les vulnérabilités et les menaces potentielles. Les tests de pénétration peuvent être effectués à l'aide d'outils tels que OWASP ZAP ou Burp Suite.
* Utiliser des images Docker sécurisées : Utilisez des images Docker provenant de sources de confiance et qui ont été construites à l'aide de contrôles de sécurité intégrés. Vérifiez également régulièrement les images pour détecter les vulnérabilités et les mises à jour de sécurité.
* Surveiller régulièrement l'environnement : Surveillez régulièrement l'environnement pour détecter les nouvelles vulnérabilités et les nouvelles menaces potentielles. Utiliser des outils de surveillance tels que ELK Stack ou Prometheus pour surveiller les journaux système, les performances du serveur et les anomalies potentielles.

<table>

<tr> <td>Menace</td> <td>Probabilité</td><td>Impact</td><td> Estimation du risque</td><td>Contre-mesure</td> </tr>
<tr> <td>piratage du site web </td> <td>moyenne</td><td>fort</td><td> élevée</td><td>mise à jour régulière;mettre en place un pare-feux</td> </tr>
<tr> <td>Injections SQL</td> <td>moyenne</td><td>fort</td><td> élevée</td><td>Sécurisation des champs d'input</td> </tr>
<tr> <td> Accès non autorisé depuis le réseau</td> <td>moyenne</td><td>fort</td><td> élevée</td><td>connexions sécurisées (SSL/TLS) ;Utilisation de pare-feux</td> </tr>
<tr> <td>accès non autorisé aux données</td> <td>moyenne</td><td>fort</td><td> élevée </td><td>cryptographie ;bonne gestion des accès</td> </tr>
<tr> <td>attaque DDOS </td> <td>moyenne</td><td>fort</td><td> moyenne</td><td>bien configurer le service DNS et le serveur;mettre en place un pare-feux;la séparation de la charge...</td> </tr>
<tr> <td>attaque XSS </td> <td>moyenne</td><td>fort</td><td> moyenne</td><td>Filtrer et valider les entrées utilisateur ;Utiliser les en-têtes HTTP appropriés (ex:Security Policy (CSP) et X-XSS-Protection);Utiliser des tokens anti-CSRF</td> </tr>
</table>

Remarque: les attaques(menaces) sont infinies, à chaque fois de nouvelles attaques sont découvertes et utilisées...


**Quelles contre-mesures seront concrètement implémentées dans le projet?**

Pour notre projet on a mis en place les mesures suivantes:
* Disponibilité du site web en HTTPS avec un certificat qu'on va renouveler à un intervalle de temps régulier.
* Redirection vers le protocole HTTPS même si on tape dans l'URL juste HTTP
* Mettre la base de données dans une zone appelée "sucured DMZ" .
* La base de données n’est pas accessible, à part par l’administrateur et par les deux sites web.
* le site web ne contient pas en ce moment des formulaires mais si on en ajoute quelque uns il faut vérifier les champs 'input' pour éviter des injections SQL par exemple.
* Mettre le serveur à jour régulièrement.
* Activer les logs pour avoir une trace de ce qui se passe.
* Mettre en place des mesures de sécurité sur le VPS qui héberge le site web comme utilisation de connexion par clé ssh au lieu d'un mot de passe.
* Les permissions d’accès du serveur web à la base de données sont minimales.
* Désactivation des modules non utilisés
* Protéger les fichiers des sites web
* On peut mettre en place Fail2Ban et RKHunter si on aura du temps (pour renforcer la sécurité des serveurs).
* Limiter les services exposés
# 7.   Les risques résiduels
* la salle des serveurs se brule.
* Vulnérabilités non corrigées : Malgré l'application de correctifs de sécurité réguliers, il existe toujours un risque résiduel de vulnérabilités non corrigées dans le serveur Nginx, les systèmes d'exploitation sous-jacents ou les images Docker utilisées. Ces vulnérabilités pourraient être exploitées par des attaquants pour compromettre la sécurité du système.
* Configurations de sécurité inappropriées : Une configuration incorrecte du serveur Nginx ou des conteneurs Docker peut créer des risques résiduels. Par exemple, si les paramètres de sécurité sont mal configurés, des failles de sécurité pourraient être exposées, permettant à un attaquant de compromettre le système.
* Attaques par déni de service (DDoS) : Bien que des contre-mesures puissent être mises en place pour atténuer les attaques DDoS, il existe toujours un risque résiduel d'impact sur la disponibilité du serveur Nginx en cas d'attaque d'envergure ou sophistiquée.
* Les attaques XSS (Cross-Site Scripting) peuvent permettre à des attaquants d'injecter du code malveillant dans des sites web, exposant les utilisateurs à des risques de sécurité.
* ...
# 8.    validation

La mise en oeuvre des contre-mesures choisies sera validée si:
* Le site accessible en HTTPS.
* Un utilisateur (sauf l'administrateur et les deux sites web) n'a pas accès à la base de données.
* Si le site web "tombe" il y a un autre serveur qui prends le relais.
* Si on écrit par exemple une requête SQL sur un champs input cette dernière n'est pas pris en compte.
* Seuls les ports nécessaires qui sont ouverts.
* Les logiciels et les serveurs ... sont à jour.
* Faire des tests de pénétration et de charge qui échouent(difficile pour ce projet)
* ...
 
# 9.    Maintenance
Pour assurer que le projet et les services marchent comme il faut: il faut mettre en place plusieurs "mesures":
* Mise à jour régulière des logiciels, OS, images...
* Avoir des backups et des serveur "remplaçants" 
* Assurer un monitoring: Visualisation des performances et tendances(ex:graphes),Alerte temps réel en cas de dysfonctionnement(mail, SMS, ...).
* Consultation régulières des logs (logs Docker, logs serveurs, Syslog...) .
* Vérifier et adapter les fichiers de configurations, ACLs... si on remarque des "failles/faiblesses" grâce aux logs par exemple. 
* Limiter les ressources des containers.
* ...





