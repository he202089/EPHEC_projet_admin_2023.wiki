# Analyse Secu VPS

# Biens à protéger

Dans le cadre de cette analyse, je vais commencer par identifier les biens que nous devons protéger. 

- ********************************L’accès au local serveur********************************: il faut contrôler qui peut accéder où les serveurs se trouvent.
- **Authentification**: il faut protéger les accès (SSH) avec une authentification forte.
- **********************Permissions**********************: il est essentiel que chaque utilisateur ait des permissions limitées
- **************************Ports logiques**************************: il faut faire attention à quels ports sont ouverts.
- **Données**: il faut s’assurer que si l’un des disques lâche, les données soient intactes.

# Vulnérabilités et menaces

Des biens à protéger découlent directement des vulnérabilités. Certaines peuvent plus facilement être abusées que d’autres, et certaines ont un impact plus important que d’autres, c’est pourquoi je vais quantifier ces derniers afin d’identifier les éléments les plus à “risque”.

- ******************Un individu non autorisé pénètre dans la salle serveur******************: il y a plusieurs façons pour un étranger de pénétrer la salle des serveurs. Par exemple, si la porte d’accès utilise un système de badges, il pourrait être très simple de voler celui d’un employé. Ou encore, s’il s’agit d’une porte à clé, il est aussi simple de voler une clé.
Un accès non autorisé à la salle des serveurs a une probabilité plutôt moyenne d’arriver, mais aura un impact important sur la sécurité.
- ************Bruteforce du mot de passe SSH************: dans le cas où l’authentification au serveur SSH se fait par mot de passe, il peut être très facile pour un attaquant d’essayer multiples mots de passe jusqu’à trouver le bon.
Un bruteforce de mot de passe a une importante probabilité d’arriver, et aura un impact important sur la sécurité.
- ************Faille de sécurité car OS/service pas à jour:************ une autre situation à problèmes est le manque de mises à jour des services ou du système d’exploitation. En effet, des failles de sécurité sont souvent détectées et des mises à jours servent à les corriger.
Une faille de sécurité a une importante probabilité d’arriver, et aura un impact moyen sur la sécurité.

à continuer