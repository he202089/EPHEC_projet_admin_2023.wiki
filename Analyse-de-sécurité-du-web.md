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




