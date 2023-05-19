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
Un accès non autorisé à la salle des serveurs a une probabilité plutôt moyenne d’arriver, mais aura un impact important sur la sécurité. Le risque est donc moyen.
On peut risquer le vol de données via les ports physiques, le vol de disques durs avec toutes les données dessus, la destruction d’un ou plusieurs serveurs ou encore une mise hors tension par l’attaquant.</li>
<li><strong>Brute-force du mot de passe SSH</strong>: dans le cas où l’authentification au serveur SSH se fait par mot de passe, il peut être très facile pour un attaquant d’essayer multiples mots de passe jusqu’à trouver le bon.
Un brute-force de mot de passe a une importante probabilité d’arriver, et aura un impact important sur la sécurité. Le risque est donc important.
Un risque important serait que l’attaquant trouve le mot de passe et ait donc un accès complet au serveur. Il pourra donc effectuer toutes sortes d’actions et récupérer tous les fichiers du serveur, dont les données.</li>
<li><strong>Faille de sécurité car OS/service pas à jour:</strong> une autre situation à problèmes est le manque de mises à jour des services ou du système d’exploitation. En effet, des failles de sécurité sont souvent détectées et des mises à jours servent à les corriger.
Une faille de sécurité a une importante probabilité d’arriver, et aura un impact moyen sur la sécurité. Le risque est donc moyen.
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
<h1>Mise en place et validation des contre-mesures</h1>
<h2>Mise en place</h2>
<p>La première étape consiste en l’activation de l’authentification par clés du serveur SSH. Pour ce faire, il va d’abord falloir créer des clés. Cela peut être fait avec la commande <code>ssh-keygen -t ed25519</code> . On en récupère une clé publique et une clé privée. Ces dernières se trouvent dans le répertoire <code>~/.ssh</code>. On distribue ensuite la clé privée à l’utilisateur, elle lui permettra de se connecter au serveur. Il faut ensuite désactiver l’authentification par mot de passe pour une protection maximale. Pour cela, il suffit d’ouvrir le fichier <code>/etc/ssh/sshd_config</code> et de définir <code>PasswordAuthentication</code> en <code>no</code>. Une fois fait, il n’est plus possible de s’authentifier avec un mot de passe et seules les clés seront acceptées. Pour plus de sécurité, on peut installer un paquet qui permettra de ne donner qu’un nombre limité de tentative à une certaine adresse IP. Pour ce faire, on installe le paquet avec <code>apt install fail2ban</code>. On le démarre ensuite avec <code>systemctl start fail2ban</code>. L’authentification n’autorisera ensuite plus que 3 tentatives erronées toutes les 10 minutes, au risque d’être bloqué pendant 24 heures.</p>
<p>Ensuite, concernant les mises à jour, cela dépendra principalement de quand elles sont disponibles et s’il faut réellement les installer ou non. Il est possible de le vérifier en mettant à jour la liste de paquets du serveur, avec la commande <code>apt update</code>. Le serveur nous dira si des paquets peuvent être mis à jour ou si les dernières versions sont déjà installées. On peut ensuite mettre à jour le ou les paquets avec la commande <code>apt upgrade</code>, en précisant le ou les paquets à mettre à jour.</p>
<h2>Validation</h2>
<p>On pourra considérer que les contre-mesures ont bien été mises en place lorsque…</p>
<ul>
<li>le serveur possède différents utilisateurs, chacun avec des permissions limitées étant uniquement ce dont il a besoin.</li>
<li>le serveur accepte la clé privée de chaque utilisateur lors d’une tentative d’authentification.</li>
<li>le serveur n’accepte plus l’authentification par mot de passe et affiche une erreur à l’utilisateur s’il essaie de s’authentifier ainsi.</li>
<li>le serveur ne possède aucun paquets qui contient des failles de sécurité.</li>
</ul>
<h1>Risques résiduels</h1>
<p>Certains risques résident et sont incontrôlables de notre part. Même si nous voulions faire en sorte de trouver des contre-mesures, elles seraient inefficaces.</p>
<ul>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>Panne d’hébergeur</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>: dès lors qu’une panne survient chez l’hébergeur, nous nous retrouverons impuissant le temps que les services reviennent à leur état habituel.</li>
</ul>
<h1>Maintenance</h1>
<p>Certains points doivent très particulièrement être respectés afin que les contre-mesures soient le plus efficace possible.</p>
<ul>
<li>Faire les mises à jour régulièrement. L’idéal serait de mettre à jour la liste de paquets toutes les semaines. Ainsi, pas de surprise, les patchs de sécurité sont très rapidement appliqués.</li>
</ul>
<!--EndFragment-->
</body>
</html>