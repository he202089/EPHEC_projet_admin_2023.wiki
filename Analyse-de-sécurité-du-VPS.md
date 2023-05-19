<html>
<body>
<!--StartFragment--><h1>Biens à protéger</h1>
<p>Dans le cadre de cette analyse, je vais commencer par identifier les biens que nous devons protéger.</p>
<ul>
<li><strong>L’accès au local serveur</strong>: il faut contrôler qui peut accéder où les serveurs se trouvent.</li>
<li><strong>Authentification</strong>: il faut protéger les accès (SSH) avec une authentification forte.</li>
<li><strong>Permissions</strong>: il est essentiel que chaque utilisateur ait des permissions limitées</li>
<li><strong>Ports logiques</strong>: il faut faire attention à quels ports sont ouverts.</li>
<li><strong>Données</strong>: il faut s’assurer que si l’un des disques lâche, les données soient intactes.</li>
</ul>
<h1>Vulnérabilités et menaces</h1>
<p>Des biens à protéger découlent directement des vulnérabilités. Certaines peuvent plus facilement être abusées que d’autres, et certaines ont un impact plus important que d’autres, c’est pourquoi je vais quantifier ces derniers afin d’identifier les éléments les plus à “risque”.</p>
<ul>
<li><strong>Un individu non autorisé pénètre dans la salle serveur</strong>: il y a plusieurs façons pour un étranger de pénétrer la salle des serveurs. Par exemple, si la porte d’accès utilise un système de badges, il pourrait être très simple de voler celui d’un employé. Ou encore, s’il s’agit d’une porte à clé, il est aussi simple de voler une clé.
Un accès non autorisé à la salle des serveurs a une probabilité plutôt moyenne d’arriver, mais aura un impact important sur la sécurité.
On peut risquer le vol de données via les ports physiques, le vol de disques durs avec toutes les données dessus, la destruction d’un ou plusieurs serveurs ou encore une mise hors tension par l’attaquant.</li>
<li><strong>Brute-force du mot de passe SSH</strong>: dans le cas où l’authentification au serveur SSH se fait par mot de passe, il peut être très facile pour un attaquant d’essayer multiples mots de passe jusqu’à trouver le bon.
Un brute-force de mot de passe a une importante probabilité d’arriver, et aura un impact important sur la sécurité.
Un risque important serait que l’attaquant trouve le mot de passe et ait donc un accès complet au serveur. Il pourra donc effectuer toutes sortes d’actions et récupérer tous les fichiers du serveur, dont les données.</li>
<li><strong>Faille de sécurité car OS/service pas à jour:</strong> une autre situation à problèmes est le manque de mises à jour des services ou du système d’exploitation. En effet, des failles de sécurité sont souvent détectées et des mises à jours servent à les corriger.
Une faille de sécurité a une importante probabilité d’arriver, et aura un impact moyen sur la sécurité.
Le risque serait qu’une faille dans l’un des services permette à un attaquant de s’introduire dans le système ou de l’altérer. Le pire serait que cette faille lui permette de récupérer les données partiellement ou intégralement.</li>
</ul>


Menace | Probabilité | Impact | Estimation du risque | Contre-mesure
-- | -- | -- | -- | --
Individu non autorisé pénètre dans la salle serveur | Moyen | Important | Moyen | Protection des accès à la salle
Brute-force du mot de passe SSH | Important | Important | Important | Utilisation de clés
Faille de sécurité | Important | Moyen | Moyen | Mises à jour régulières


<h1>Contre-mesures disponibles</h1>
<p>Les menaces sont nombreuses, et il est certain que si l’une d’entre elles venait à se produire, ce serait une catastrophe. Pour éviter cela, il faut mettre en place des contremesures qui permettront d’éliminer le risque qu’une attaque ait lieu.</p>
<ul>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>Accès au local serveur…</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>
<ul>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>… restreint par une entrée verrouillée</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>: l’accès au local serveur doit se faire exclusivement par une entrée verrouillée. Aucun inconnu ne doit pouvoir passer cette entrée sans un identifiant spécifique, tel qu’un badge, par exemple.</li>
<li><strong><strong><strong><strong><strong><strong><strong><strong>… limité</strong></strong></strong></strong></strong></strong></strong></strong>: n’importe quel employé n’a pas le droit de rentrer dans le local serveur. Seule une sélection d’employés doit avoir l’accès à la salle et tous les autres doivent se le voir refuser.</li>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>… surveillé</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>: il faut mettre en place un système de monitoring. Par exemple, garder un journal avec toutes les utilisations de badge pour savoir qui est entré où et quand. Il peut être très intéressant de disposer de caméras aussi.</li>
</ul>
</li>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>Authentification SSH…</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>
<ul>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>… par paire de clés</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>: il est important de générer une paire de clés pour s’authentifier en SSH au serveur. Chaque utilisateur possède sa paire et peut l’utiliser.</li>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>… sans mot de passe</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>: dès lors que l’authentification par clés est active, il faut empêcher de pouvoir utiliser un mot de passe pour s’authentifier. L’opposé serait contre productif et seule l’authentification par clés doit être active.</li>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>… avec tentatives limitées</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>: lorsqu’une tentative de connexion échoue, il faut la compter et la mettre dans un journal afin de pouvoir bloquer l’adresse IP pendant X temps après X tentatives.</li>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>… avec des utilisateurs spécifiques</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>: quiconque souhaite s’authentifier doit avoir son propre utilisateur. Il est hors de question de tous utiliser “root”. Chaque utilisateur doit avoir des permissions limitées.</li>
</ul>
</li>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>Mises à jour…</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>
<ul>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>… régulières</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>: il faut prendre soin de mettre régulièrement à jour les services du serveur, afin d’appliquer les patchs de sécurité importants.</li>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>… étudiées</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>: il faut faire attention à toujours vérifier les mises à jour au cas par cas. Certaines pourraient casser le système voire même causer une panne.</li>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong>… à temps</strong></strong></strong></strong></strong></strong></strong></strong></strong>: lorsqu’une notice de patch de sécurité important est publiée, il faut agir au plus vite pour éliminer la menace du serveur.</li>
</ul>
</li>
</ul>
<p>Dans le cadre de notre projet, nous prendrons grand soin à utiliser une authentification forte grâce aux clés SSH, en faisant attention à bien désactiver l’authentification par mot de passe. Nous créerons aussi un utilisateur pour chaque membre, avec des permissions communes propres au projet. Nous ferons particulièrement attention à garder le système à jour en déployant les mises à jour de sécurité et/ou mises à jour de fonctionnalités si cela est nécessaire.</p>
<p>Cependant, nous n’avons aucun contrôle sur le local serveur puisque seul l’hébergeur le contrôle. Nous sommes donc dépendants de eux concernant la sécurité de notre hardware. Il y’a donc un réel risque à ce niveau là.</p>
<h1>Validation des contremesures</h1>
<h1>Maintenance</h1>
<!--EndFragment-->
</body>
</html>