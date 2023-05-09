# Analyse Sec VPS

# Biens à protéger

Dans le cadre de cette analyse, je vais commencer par identifier les biens que nous devons protéger. 

- **L’accès au local serveur**: il faut contrôler qui peut accéder où les serveurs se trouvent.
- **Authentification**: il faut protéger les accès (SSH) avec une authentification forte.
- **Permissions**: il est essentiel que chaque utilisateur ait des permissions limitées
- **Ports logiques**: il faut faire attention à quels ports sont ouverts.
- **Données**: il faut s’assurer que si l’un des disques lâche, les données soient intactes.

# Vulnérabilités et menaces

Des biens à protéger découlent directement des vulnérabilités. Certaines peuvent plus facilement être abusées que d’autres, et certaines ont un impact plus important que d’autres, c’est pourquoi je vais quantifier ces derniers afin d’identifier les éléments les plus à “risque”.

- **Un individu non autorisé pénètre dans la salle serveur**: il y a plusieurs façons pour un étranger de pénétrer la salle des serveurs. Par exemple, si la porte d’accès utilise un badge, il pourrait être très simple de voler celui d’un employé. Ou encore, s’il s’agit de portes à clés, il est aussi simple de voler une clé.
Un accès non autorisé à la salle des serveurs a une probabilité plutôt moyenne d’arriver, mais aura un impact important sur la sécurité.