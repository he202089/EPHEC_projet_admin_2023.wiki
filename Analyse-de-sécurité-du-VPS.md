# Biens à protéger

Dans le cadre de cette analyse, je vais commencer par identifier les biens que nous devons protéger.

- **L’accès au local serveur**: il faut contrôler qui peut accéder où les serveurs se trouvent.
- **Authentification**: il faut protéger les accès (SSH) avec une authentification forte.
- **Permissions**: il est essentiel que chaque utilisateur ait des permissions limitées
- **Ports logiques**: il faut faire attention à quels ports sont ouverts.
- **Données**: il faut s’assurer que si l’un des disques lâche, les données soient intactes.

# Vulnérabilités et menaces

Des biens à protéger découlent directement des vulnérabilités. Certaines peuvent plus facilement être abusées que d’autres, et certaines ont un impact plus important que d’autres, c’est pourquoi je vais quantifier ces derniers afin d’identifier les éléments les plus à “risque”.

- **Un individu non autorisé pénètre dans la salle serveur**: il y a plusieurs façons pour un étranger de pénétrer la salle des serveurs. Par exemple, si la porte d’accès utilise un système de badges, il pourrait être très simple de voler celui d’un employé. Ou encore, s’il s’agit d’une porte à clé, il est aussi simple de voler une clé.
Un accès non autorisé à la salle des serveurs a une probabilité plutôt moyenne d’arriver, mais aura un impact important sur la sécurité.
On peut risquer le vol de données via les ports physiques, le vol de disques durs avec toutes les données dessus, la destruction d’un ou plusieurs serveurs ou encore une mise hors tension par l’attaquant.
- **Bruteforce du mot de passe SSH**: dans le cas où l’authentification au serveur SSH se fait par mot de passe, il peut être très facile pour un attaquant d’essayer multiples mots de passe jusqu’à trouver le bon.
Un bruteforce de mot de passe a une importante probabilité d’arriver, et aura un impact important sur la sécurité.
Un risque important serait que l’attaquant trouve le mot de passe et ait donc un accès complet au serveur. Il pourra donc effectuer toutes sortes d’actions et récupérer tous les fichiers du serveur, dont les données.
- **Faille de sécurité car OS/service pas à jour:** une autre situation à problèmes est le manque de mises à jour des services ou du système d’exploitation. En effet, des failles de sécurité sont souvent détectées et des mises à jours servent à les corriger.
Une faille de sécurité a une importante probabilité d’arriver, et aura un impact moyen sur la sécurité.
Le risque serait qu’une faille dans l’un des services permette à un attaquant de s’introduire dans le système ou de l’altérer. Le pire serait que cette faille lui permette de récupérer les données partiellement ou intégralement.

# Contremesures disponibles

Les menaces sont nombreuses, et il est certain que si l’une d’entre elles venait à se produire, ce serait une catastrophe. Pour éviter cela, il faut mettre en place des contremesures qui permettront d’éliminer le risque qu’une attaque ait lieu.

- ****************************************************Accès au local serveur…****************************************************
    - ********************************… restreint par une entrée verrouillée********************************: l’accès au local serveur doit se faire exclusivement par une entrée verrouillée. Aucun inconnu ne doit pouvoir passer cette entrée sans un identifiant spécifique, tel qu’un badge, par exemple.
    - ****************… limité****************: n’importe quel employé n’a pas le droit de rentrer dans le local serveur. Seule une sélection d’employés doit avoir l’accès à la salle et tous les autres doivent se le voir refuser.
    - **********************… surveillé**********************: il faut mettre en place un système de monitoring. Par exemple, garder un journal avec toutes les utilisations de badge pour savoir qui est entré où et quand. Il peut être très intéressant de disposer de caméras aussi.
- ****************************************Authentification SSH…****************************************
    - ********************************************************… par paire de clés********************************************************: il est important de générer une paire de clés pour s’authentifier en SSH au serveur. Chaque utilisateur possède sa paire et peut l’utiliser.
    - ********************… sans mot de passe********************: dès lors que l’authentification par clés est active, il faut empêcher de pouvoir utiliser un mot de passe pour s’authentifier. L’opposé serait contre productif et seule l’authentification par clés doit être active.
    - ****************************************************… avec tentatives limitées****************************************************: lorsqu’une tentative de connexion échoue, il faut la compter et la mettre dans un journal afin de pouvoir bloquer l’adresse IP pendant X temps après X tentatives.
    - **********************************************************************… avec des utilisateurs spécifiques**********************************************************************: quiconque souhaite s’authentifier doit avoir son propre utilisateur. Il est hors de question de tous utiliser “root”.