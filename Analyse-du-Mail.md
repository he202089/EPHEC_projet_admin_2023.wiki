
# _**Analyse service Mail**_ : 

#  Identification des fonctionnalités depuis le CdC

Le client Woodytoys a besoin d’un serveur mail. Les employées sont susceptibles d’utiliser leur mail professionnel en déplacement. Donc pour répondre à ses besoins nous aurons besoin d’ouvrir les ports. Il faut une redirection de l’adresse mail contact (alias) vers le mail du secrétariat ou de la secrétaire. Il faut une redirection de B2B vers les mails des différents commerciaux disponible dans la boite.


## _**Demandes fonctionnelles**_ :

•	Mettre en place un serveur mail sous linux.  
•	Mettre en place des adresses mails pour chacun des employés sous un format défini.  
•	Possibilité d’utiliser les adresses mails en dehors du site.  
•	Possibilité d’envoyer des mails via un client mail classique.  
•	Possibilité de consulter le courrier électronique.



## _**Identification des besoins techniques**_ :
• Haute disponibilitée: Nous avons besoin d'un serveur connecté 24/7 afin de recevoir les mails à toutes heures.  
• Sécurisé: Nous avons besoin d'un server mail sécurisé sous les normes SSL/TLS et d'un firewall.  
• Accessible partout: le serveur mail doit être accessible depuis partout grâce à internet et les ports adéquats doivent être ouvert.  
• Compatible avec les protocols POP3 IMAP SMTP





## Identification de candidats : 

PostFix : gratuit, open-source et documentation variée. SMTP :deux port disponible(25 & 587)

Exim : gratuit, open-source et documentation moins dense SMTP : 1 port disponible (25)

Dovecot : gratuit, open-source et documentation présente en suffisance. IMAP(s) POP3(s)

SurgeMail : payant (jusqu’à 10000$) et documentation peu présente IMAP ET POP 

Agixen : payant(534€ pour 10 user’s puis 23€ par user) documentation peu présente. IMAP ET POP




## Comparatif des logiciels Serveurs Mail :

surgeMail est une solution tout en un avec une configuration simple mais le prix est beaucoup trop élevé et c’est peu flexible. Dans le cadre d'une entreprise comme WoodyToys le rapport coût / bénéfice. Il n'est pas léger en ressources et possèdes donc une plus grande consomation énergétique. La conséquence de son manque de fléxibilité demande aux entreprise de payer un package pour des options non nécéssaire et non personalisable. Format Propriétaire stockage des mails ce qui rends plus difficile en cas de changement


Agixen est peu utilisé dans le monde de l’entreprise et le prix n’est pas fixe si jamais un user se rajoute. c’est peu flexible. il est assez lourd comparé au solution comme postfix et Dovecot. Format Propriétaire stockage des mails ce qui rends plus difficile en cas de changement



Exim : est gratuit flexible mais ne possède que le SMTP. Il est peu utilisé et possède moins de documentation. Il n'a pas d'addon natif comme ses concurents. Format maildir pour le stockage des mails


PostFix : est gratuit flexible facile d’administration. SMTP uniquement. Facilité de mise en place. Beacoup de fichier de configuration et une grande communautée. Gère les mecasnisme de securité comme SPF, DKIM et DMARC. Perfomant dans l'envoi de plusieurs mail en même temps. Peut être adapté via des addons pour correspondre au attente utilisateurs spécifique via des addons. Des fournisseurs Externes peuvent s'occuper du support commerical pour la maintenance ou upgrade.Format maildir pour le stockage des mails

Dovecot :gratuit facile d’administration documentation présente. IMAP(S) et Pop3(S) disponible. Protocol IMAP et POP3. Demande peu de ressources (donc moins de consomation et moins de CO2). Possibilité de sécurisation par SSL/TLS. Possibilité de mise en place d'anti spam avec SPAMASSASIN. Support facile de la gestion de quota par user. Emplacement des mails.Format maildir pour le stockage des mails

##  **Notre Solutions**:

Compte tenu des exigences du client et de nos connaissances, nous avons également évalué d'autres options telles que EximMail et SurgeMail. Cependant, nous avons fini par choisir PostFix et Dovecot comme solution de serveur de messagerie. Les deux logiciels sont gratuits et bien documentés pour assurer une maintenance dans le temps. De plus, leur facilité de gestion est un gros plus pour notre équipe technique.
PostFix est connu pour sa fiabilité, sa sécurité et sa capacité à gérer un grand volume de courriels. Il est également compatible avec une grande variété de systèmes d'exploitation, ce qui le rend adaptable aux besoins de nos clients. Quant à Dovecot, il est largement utilisé comme serveur de messagerie IMAP et POP3 

**Client Mail** : 

Pour l’accès aux mails depuis l’application Outlook me semble la solution la plus adapté comme client mail. Elle permet d’y avoir accès sur Mac/Windows/Android/iOS/IpadsOS. Elle a des fonctions intégré d’insertion rapide de documents PDF WORD et autres. Elle a la possibilité d’avoir accès aux contacts depuis le répertoire du device ( Android/IOS/IpadOS)
 Pour les adeptes linux ou retissant à l’application Outlook, une alternative existe Mozilla Thunderbird.  Elles permettent tous deux de recevoir mail depuis l’extérieur et de recevoir des notifications en cas de mails entrants. 


## Indications pour la configuration : 
Il faut mettre à jour la machine ainsi que le gestionnaire de paquet
Il faut tout d'abord installer postfix, ensuite il faut installer dovecot
il faut modifier les fichiers de configuration en fonction du besoin. 

Il faut installer Mysql ( table contenant les users)

Pour terminer il faut entrer les valeurs @ et mail dans le serveur Dns

et modifier le fichier /etc/hosts.



## Schémas reseaux

![](linkschemas.png)

Notre serveur mail se trouve en DMZ pour qu'il soit accessible depuis l'extérieur. De plus ce service ne doit pas être dans le même réseaux que la DB.

les ports utilisés sont 965 et 465








# X. Bibliographie.

Contributeurs aux projets Wikimedia. (2023a, janvier 23). Microsoft Outlook. https://fr.wikipedia.org/wiki/Microsoft_Outlook  
Contributeurs aux projets Wikimedia. (2023b, mars 15). Mozilla Thunderbird. https://fr.wikipedia.org/wiki/Mozilla_Thunderbird.  
Crépieux, J. (2023, 8 mars). Outlook Thunderbird comparison of the 2 email clients. Unipile. https://unipile.com/fr/outlook-thunderbird-comparatif/.  
Dovecot manual — Dovecot documentation. (s. d.). https://doc.dovecot.org/.  
G. (2022, 17 octobre). Thunderbird vs Outlook : Complete Comparison. Outlook Transfert. https://www.outlooktransfer.com/fr/thunderbird-vs-outlook-complete-comparison/#:~:text=Alors%20que%20Thunderbird%20est%20simple,que%20ce%20soit%20d'autre.  
H, M. (2023, 19 février). 14 Best Linux Mail Servers in 2023 (Free + Open Source). https://cloudzy.com/best-linux-mail-servers/
Mail Server Software | Axigen. (s. d.). https://www.axigen.com/.  
Postfix Documentation. (s. d.). https://www.postfix.org/documentation.html.  
Pricing | Axigen. (s. d.). https://www.axigen.com/buy/.    
Raphaël Andrieu. (s. d.). Mise en place d’un serveur de messagerie sous PostFix. andri.fr. https://andri.fr/wp-content/uploads/2020/01/PostFix.pdf.   
SurgeMail. (2022, 2 février). Mail Server Software - SurgeMail. https://surgemail.com/.  
Wikipedia contributors. (2023, 19 janvier). Comparison of mail servers. Wikipedia. https://en.wikipedia.org/wiki/Comparison_of_mail_servers.   
 




***
> Analyse rédigée par EVERARD Matthew.