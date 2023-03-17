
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

Nous avons besoin d'un Nom de domaine pour l'envoi et la reception de mail. Le TLD peut-être aux choix et être prit chez un fournisseur aux choix.   
Il faut un serveur où nous pouvons stocker les différents services nécéssaire (serveur mail et stockage des mails,....).   
Il faut un serveur dns paramétrer avec les MX, A, et CNAME nécéssaire.  
Il faut un ou des services qui permettent de s'occuper de la gestions de l'envoi des mails et de la receptions des mails vers les différentes adresses.  
Il faut une adresse IP statique fournie par votre FAI ou le prestataire de service cloud. 
Il faut un certificat ssl afin de pouvoir sécuriser les communications durant l'envoi ou la reception de mail.
Il faut un firewall afin de s'occuper de l'exposition des ports sur internet 



## Identification de candidats : 

* PostFix : gratuit, open-source et documentation variée. SMTP uniquement. 
* Exim : gratuit, open-source et documentation moins dense SMTP uniquement. 
* Dovecot : gratuit, open-source et documentation présente en suffisance. IMAP(s) POP3(s).  
* SurgeMail : payant (jusqu’à 10000$) et documentation peu présente IMAP ET POP.  
* Agixen : payant(534€ pour 10 user’s puis 23€ par user) documentation peu présente. IMAP ET POP. 

## Identification des critères de choix : 

* Le Prix: dans le cadre de ce projet il y a pas de budget pour la license donc il faut un freeware ou logiciel open source gratuit sans restriction commerciale. 
* Sa documentation: il faut un serveur mail avec une documentation variée afin de facilité la compréhension et la maintenance. 
* les Mise à jour: il faut un serveur mail avec des mise à jours régulière afin de pouvoir assurer le bon fonctionnement dans le temps et la sécurité.
* Prise en charge de DMARC SPF, DKIM afin de garantir la sécurité en vérifiant si le mail vient bien d'un serveur autorisé et que le mail a bien garder son intégrité durant son envoi.
* Prise en charge de SPAMASSASSIN: pour limiter les spams

## Comparatif des logiciels Serveurs Mail: 

surgeMail est une solution tout en un avec une configuration simple mais le prix est beaucoup trop élevé et c’est peu flexible. Dans le cadre d'une entreprise comme WoodyToys le rapport coût / bénéfice. Il n'est pas léger en ressources et possèdes donc une plus grande consommation énergétique. La conséquence de son manque de flexibilité demande aux entreprise de payer un package pour des options non nécéssaire et non personalisable. Format Propriétaire stockage des mails ce qui rends plus difficile en cas de changement

Agixen est peu utilisé dans le monde de l’entreprise et le prix n’est pas fixe si jamais un user se rajoute. c’est peu flexible. il est assez lourd comparé au solution comme postfix et Dovecot. Format Propriétaire stockage des mails ce qui rends plus difficile en cas de changement

Exim : est gratuit flexible mais ne possède que le SMTP. Il est peu utilisé et possède moins de documentation. Il n'a pas d'addon natif comme ses concurents. Format maildir pour le stockage des mails


PostFix : est gratuit flexible facile d’administration. SMTP uniquement. Facilité de mise en place. Beacoup de fichier de configuration et une grande communautée. Gère les mécanisme de sécurité comme SPF, DKIM et DMARC. Performant dans l'envoi de plusieurs mail en même temps. Peut être adapté via des addons pour correspondre au attente utilisateurs spécifique via des addons. Des fournisseurs Externes peuvent s'occuper du support commerical pour la maintenance ou upgrade.Format maildir pour le stockage des mails

Dovecot :gratuit facile d’administration documentation présente. IMAP(S) et Pop3(S) disponible. Protocol IMAP et POP3. Demande peu de ressources (donc moins de consomation et moins de CO2). Possibilité de sécurisation par SSL/TLS. Possibilité de mise en place d'anti spam avec SPAMASSASIN. Support facile de la gestion de quota par user. Emplacement des mails.Format maildir pour le stockage des mails

##  **Notre Solutions**:

Compte tenu des exigences du client et de nos connaissances ainsi que des critères mentionné plus haut, nous avons également évalué d'autres options telles que EximMail et SurgeMail. Cependant, nous avons fini par choisir PostFix et Dovecot comme solution de serveur de messagerie. Les deux logiciels sont gratuits et bien documentés pour assurer une maintenance dans le temps. De plus, leur facilité de gestion est un gros plus pour notre équipe technique.
PostFix est connu pour sa fiabilité, sa sécurité et sa capacité à gérer un grand volume de courriels. Il est également compatible avec une grande variété de systèmes d'exploitation, ce qui le rend adaptable aux besoins de nos clients. Quant à Dovecot, il est largement utilisé comme serveur de messagerie IMAP et POP3. Il est souvent utilisé par en duo avec POSTFIX. Ce duo est compatible avec les besoins en sécurité de woodytoys. 

**Client Mail** : 

Pour l’accès aux mails depuis l’application Outlook me semble la solution la plus adapté comme client mail.[3]
Elle permet d’y avoir accès sur Mac/Windows/Android/iOS/IpadsOS. Elle a des fonctions intégré d’insertion rapide de documents PDF WORD et autres. Elle a la possibilité d’avoir accès aux contacts depuis le répertoire du device ( Android/IOS/IpadOS) [1]
 Pour les adeptes linux ou retissant à l’application Outlook, une alternative existe Mozilla Thunderbird.  Elles permettent tous deux de recevoir mail depuis l’extérieur et de recevoir des notifications en cas de mails entrants. [2]


## Indications pour la configuration : 
Il faut mettre à jour la machine ainsi que le gestionnaire de paquet
Il faut tout d'abord installer postfix, ensuite il faut installer dovecot
il faut modifier les fichiers de configuration en fonction du besoin. 

Il faut installer Mysql ( table contenant les users)

Pour terminer il faut ajouter dans un fichier de zone un enregistrement MX pour woodytoys.com,
et d'autres en cname vers MX comme imap stmp et mail




## Schémas réseaux

![](linkschemas.png)

Notre serveur mail se trouve en DMZ pour qu'il soit accessible depuis l'extérieur. De plus ce service ne doit pas être dans le même réseaux que la DB.

les ports utilisés sont 965 et 465 ( C'est ports seront exposés vers l'extérieur vers internet)








# X. Bibliographie.

[1] Contributeurs aux projets Wikimedia. (2023a, janvier 23). Microsoft Outlook. https://fr.wikipedia.org/wiki/Microsoft_Outlook  
[2] Contributeurs aux projets Wikimedia. (2023b, mars 15). Mozilla Thunderbird. https://fr.wikipedia.org/wiki/Mozilla_Thunderbird.  
[3] Crépieux, J. (2023, 8 mars). Outlook Thunderbird comparison of the 2 email clients. Unipile. https://unipile.com/fr/outlook-thunderbird-comparatif/.  
[4] Dovecot manual — Dovecot documentation. (s. d.). https://doc.dovecot.org/.  
[5] G. (2022, 17 octobre). Thunderbird vs Outlook : Complete Comparison. Outlook Transfert. https://www.outlooktransfer.com/fr/thunderbird-vs-outlook-complete-comparison/#:~:text=Alors%20que%20Thunderbird%20est%20simple,que%20ce%20soit%20d'autre.  
[6] H, M. (2023, 19 février). 14 Best Linux Mail Servers in 2023 (Free + Open Source). https://cloudzy.com/best-linux-mail-servers/
[7] Mail Server Software | Axigen. (s. d.). https://www.axigen.com/.  
[8] Postfix Documentation. (s. d.). https://www.postfix.org/documentation.html.  
Pricing | Axigen. (s. d.). https://www.axigen.com/buy/.    
Raphaël Andrieu. (s. d.). Mise en place d’un serveur de messagerie sous PostFix. andri.fr. https://andri.fr/wp-content/uploads/2020/01/PostFix.pdf.   
[9] SurgeMail. (2022, 2 février). Mail Server Software - SurgeMail. https://surgemail.com/.  
Wikipedia contributors. (2023, 19 janvier). Comparison of mail servers. Wikipedia. https://en.wikipedia.org/wiki/Comparison_of_mail_servers.   
 
Intelligence Artificielle: 
Dans le cadre de cette analyse, j'ai recueilli des informations à l'aide de OpenAI et chat GPT Plus.  
voici les inputs données:





***
> Analyse rédigée par EVERARD Matthew.