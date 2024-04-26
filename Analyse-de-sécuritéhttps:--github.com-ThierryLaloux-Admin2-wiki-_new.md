# Membres du groupe
| NOMS  |MATRICULE                            |
|-----|-------------------------------------|
| NOEL JUNIOR YANDO FOTSO  | HE202321    |
| Wilfried zanmo           | HE202047    |
| Thierry Laloux           | HE202119    |

# Analyse de Sécurités 

## Introduction

Dans le cadre de notre cours d'administration système, nous avons appris à déployer des services et les sécuriser. Notre architecture comprend un serveur web, une base de données, un serveur mail, un serveur DNS et un réseau Docker. Ce rapport vise à présenter les différentes étapes de cette analyse, en mettant en lumière les spécificités de notre environnement.

## 1.Identification des bien à protéger   

### Serveur VPS :
Le serveur VPS constitue l'infrastructure principale hébergeant tous les conteneurs Docker. Il est impératif de garantir sa sécurité contre tout accès non autorisé.

### Conteneurs Docker :
Chaque conteneur Docker représente un bien à protéger :

* Nginx : Serveur Web hébergeant des sites web.
* Serveur DNS (intersystemconsortuim/bind9): Assurant la résolution DNS pour le nom de domaine l2-5.ephec-ti.be.
* Serveur de messagerie : Gérant les e-mails pour le domaine.
* Base de données (Mariadb) : Stockant des données sensibles.
* Serveur PHP : Exécutant des applications web dynamiques.
* VPS (OVH): qui héberge tous les biens de notre infracteur  
### Données :
Les données stockées dans la base de données ainsi que les e-mails et les informations de configuration du serveur de messagerie sont des biens critiques à protéger.

### Réseaux Docker :
Les réseaux Docker( DMZ et Db_net, séparant Nginx, PHP et la base de données), doivent être sécurisés pour limiter l'accès non autorisé entre les conteneurs. Il en advient de positionner la base de donner dans une zone réseau non-accessible par le public, certains serveurs devront pour leur cas être positionner dans une DMZ (Zone démilitarisé).

Le schéma ci-dessous est une représentation logique de notre système:


![schéma infrastructure Domain l2-5  ](https://cdn.discordapp.com/attachments/1194961095727796255/1233422859775508621/20240426_162044.jpg?ex=662d0a0d&is=662bb88d&hm=83a6607e52ca13f90c80dce5144327bd2752cc159aa226def11c465791cf98fe&)

## 2.Vulnérabilité et ménaces

### Serveur DNS

#### Usurpation d'identité DNS (ID Spoofing)
L'usurpation d'identité DNS est une méthode utilisée par les pirates pour falsifier les réponses DNS. Cela permet de diriger le trafic légitime vers des sites malveillants. Cette attaque tire parti des faiblesses dans la façon dont les serveurs DNS traitent les identifiants de requête.

##### Possibles causes de la vulnérabilité:
- Absence de vérification d'authenticité (Il n'y a pas de moyen fiable de vérifier si une réponse DNS est authentique ou falsifiée.)
- Manque de sécurité sur le réseau (Le réseau n'est pas suffisamment protégé contre les attaques qui compromettent les échanges DNS.)

#### Corruption de cache DNS (Cache Poisoning)
La corruption de cache DNS est une attaque où les données dans le cache d'un serveur DNS sont altérées pour rediriger le trafic légitime vers des sites malveillants.

##### Possibles causes de la vulnérabilité:
- Absence de validation des réponses DNS (Le serveur DNS ne vérifie pas si les réponses qu'il reçoit sont authentiques.)
- Mauvaise définition d’autorisation (Des autorisations incorrectes peuvent permettre à des attaquants de modifier le cache DNS.)

#### Attaques par déni de service (DOS)
Les attaques par déni de service peuvent perturber le fonctionnement normal des serveurs DNS en les submergeant de demandes illégitimes.

##### Possibles vulnérabilités:
- Faiblesse dans le traitement des requêtes DNS (Les serveurs DNS peuvent ne pas être suffisamment robustes pour gérer un grand nombre de requêtes.)
- Vulnérabilités d'amplification DNS (Les attaquants peuvent exploiter des vulnérabilités dans les protocoles DNS pour amplifier leurs attaques.)
- Faille d'intégrité des hôtes serveurs (Des failles dans la sécurité des hôtes serveurs peuvent rendre le serveur DNS vulnérable aux attaques.)

#### Risques en cas de dysfonctionnement du serveur:
En cas de panne du serveur (VPS) ou du fournisseur (OVH), les données des serveurs DNS peuvent être perdues, ce qui entraîne une indisponibilité du service.

##### Possibles vulnérabilités:
- Indisponibilité des services DNS (Les utilisateurs ne peuvent pas accéder aux services Internet.)
- Perte des données web (Les configurations DNS et les données des domaines peuvent être irrémédiablement endommagées.)

### Serveur Web

#### Attaques par déni de service (DOS)
Les attaques par déni de service peuvent également cibler les serveurs Web, les rendant indisponibles pour les utilisateurs légitimes.

##### Possibles vulnérabilités:
- Vulnérabilités de traitement des requêtes HTTP (Les serveurs Web peuvent être submergés de requêtes HTTP invalides.)
- Attaques de type Slowloris ou Slow POST (Les attaques qui ralentissent délibérément la réponse du serveur Web.)
- Mauvais contrôle d'accès (Des failles dans les mécanismes de contrôle d'accès permettent aux attaquants d'accéder à des ressources sensibles.)

#### Failles cryptographiques
Les failles cryptographiques sur les serveurs Web peuvent compromettre la confidentialité des données échangées avec les clients.

##### Possibles vulnérabilités:
- Utilisation de protocoles obsolètes ou vulnérables (Les protocoles de chiffrement obsolètes peuvent être vulnérables aux attaques.)
- Faiblesse dans les paramètres de chiffrement (Des configurations de chiffrement faibles peuvent être facilement compromises.)
- Absence de chiffrement de bout en bout (Les données échangées entre le serveur et le client ne sont pas suffisamment protégées.)

#### Attaques par injection
Les attaques par injection, comme les injections SQL, exploitent les failles dans les applications Web pour compromettre la sécurité des serveurs.

##### Possibles vulnérabilités:
- Permissions excessives sur la base de données (Les utilisateurs ont plus de privilèges qu'ils n'en ont besoin.)
- Manque de sécurité au niveau du serveur de base de données (La base de données n'est pas suffisamment protégée contre les accès non autorisés.)
- Manque de validation des entrées utilisateur (Les entrées utilisateur ne sont pas correctement vérifiées avant d'être traitées.)
- Utilisation de requêtes SQL non paramétrées (Les requêtes SQL sont construites dynamiquement sans utiliser de paramètres sécurisés.)

#### Attaques de type XSS
Les attaques XSS exploitent les failles dans les applications Web pour injecter et exécuter du code malveillant dans le navigateur des utilisateurs.

##### Possibles vulnérabilités:
- Manque de validation des entrées utilisateur (Les entrées utilisateur ne sont pas suffisamment filtrées pour éliminer le code malveillant.)
- Absence de stratégies de sécurité au niveau du navigateur (Les navigateurs ne sont pas configurés pour détecter et bloquer les attaques XSS.)

## 3.Evaluation des Risques

### Serveur DNS

| Menace               | Probabilité | Impact | Estimation du Risque | Contre-mesure |
|----------------------|-------------|--------|-----------------------|---------------|
| ID Spoofing (5.2.1)  | Faible      | Fort   | Moyen                 | DNSSEC        |
| Corruption de Cache DNS (5.2.1) | Faible | Fort | Moyen                 | DNSSEC        |
| DOS (Denial Of Service) (5.2.2) | Moyenne | Fort | Elevé               | Serveur de backup |
| Intégrité des hôtes | Faible      | Fort   | Moyen                 | Serveur de backup, Sauvegarde des configurations |

### Serveur Web

| Menace               | Probabilité | Impact | Estimation du Risque | Contre-mesure |
|----------------------|-------------|--------|-----------------------|---------------|
| DOS (Denial Of Service) (5.2.2) | Moyenne | Fort | Elevé               | Serveur de backup |
| Mauvais Contrôle d'Accès (6.2) | Moyenne | Fort | Elevé                | Filtrage d'accès et isolation des services |
| Faille Cryptographique (6.2) | Haute     | Moyen  | Elevé               | Mise à jour et sécurisation HTTPS |
| Attaque par Injection | Faible     | Fort   | Moyen                 | Sécurisation des champs inputs et requêtes paramétrées |
| Scripting Inter Site (XSS) | Faible | Moyen | Moyen                 | Mise à jour, surveillance et pare-feu adéquat |
| Intégrité des hôtes | Faible     | Fort   | Moyen                 | Serveur de backup, Sauvegarde des configurations |
| Mauvaise Réputation de l'Entreprise | Faible | Fort | Faible           | Mise à jour et sécurisation HTTPS |
| Altération/Violation des Données | Moyen | Fort | Moyen               | Isolation virtuelle de la base de données, Attribution des privilèges minimum aux utilisateurs |

### Serveur Mail

| Menace               | Probabilité | Impact | Estimation du Risque | Contre-mesure |
|----------------------|-------------|--------|-----------------------|---------------|
| DOS (Denial Of Service) (5.2.2) | Moyenne | Fort | Elevé               | Serveur de backup |
| Mauvais Contrôle d'Accès (6.2) | Moyenne | Fort | Elevé                | Filtrage d'accès |
| Faille Cryptographique (6.2) | Haute    | Moyen  | Elevé                | Mise à jour et encryption TLS |
| Faille de Confidentialité | Moyenne | Moyen | Moyen                   | Encryption TLS et filtrage d'accès |
| Intégrité des Données | Haute    | Fort   | Elevé                   | Encryption TLS |
| Intégrité des Services Mails | Moyenne | Fort | Elevé                   | Pare-feu, DMZ, gestion d'accès et validation des configurations |
| Intégrité des hôtes | Faible     | Fort   | Moyen                   | Serveur de backup, Sauvegarde des configurations |
| Spam | Haute | Fort | Très élevé                                | Filtrage des mails |
| Mauvaise Réputation de l'Entreprise | Faible | Fort | Faible            | Encryption TLS, Filtrage d'accès, Signature des mails |

## 4.Choix et Mise en Œuvre des Contre-Mesures 

Notre infrastructure se trouvant sur un vps, la compagnie propose et recommande des [tutoriels et des propotocoles](https://help.ovhcloud.com/csm/fr-vps-security-tips?id=kb_article_view&sysparm_article=KB0047708)
 pour securiser son vps: 
- Désactivation du mot de passe pour se connecter et l'authentification par clé RSA a été mise en place pour SSH.  
- Fail2Ban a été installé comme mesure de prévention des attaques par force brute.     
- Création d'utilisateur avec moins de privilège que le root, pour nos taches quotidiennes.  
- configuration d'un pare-feu, et changement des ports par défaut comme celui de ssh pour éviter les attaque standards.  
N'ayant pas physiquement accès à notre vps nous partirons du postulat que tout est fait pour maximiser la sécurité physique (incendie, delestage, inondation, vadalisme)

### Pare-feu
Un pare-feu est un dispositif de sécurité réseau qui filtre le trafic en fonction de règles prédéfinies pour bloquer les menaces et les connexions non autorisées. Il protège le réseau contre les attaques telles que les scripts malveillants et les tentatives d'intrusion.

### Filtrage d'Accès
Le filtrage d'accès consiste à contrôler le trafic entrant et sortant d'un réseau en fonction de règles définies. Il restreint l'accès aux ressources uniquement aux utilisateurs autorisés, basé sur des critères tels que les adresses IP, les ports ou les protocoles.

### Isolation des Services
L'isolation des services implique la séparation des différents services pour prévenir les interactions indésirables entre eux. Elle renforce la sécurité en empêchant qu'une défaillance dans un service n'affecte les autres.

### Mises à Jour
Les mises à jour consistent à appliquer les correctifs de sécurité et les nouvelles fonctionnalités aux logiciels et aux systèmes pour garantir leur fiabilité et leur sécurité. Elles sont essentielles pour contrer les vulnérabilités connues et améliorer la protection des données.

### DNSSEC
Le DNSSEC (Domain Name System Security Extensions) est une extension du DNS qui sécurise les requêtes DNS en utilisant la cryptographie asymétrique. Il assure l'authenticité des données DNS en signant les enregistrements de ressources avec des clés publiques et privées.

### Sécurisation HTTPS
Le HTTPS (Hypertext Transfer Protocol Secure) sécurise les échanges de données sur le web en utilisant le protocole TLS (Transport Layer Security). Il assure la confidentialité et l'intégrité des données en chiffrant les communications entre le client et le serveur. Toutes les requêtes sur le port 80 sont redirigées vers le port 443 pour garantir une connexion sécurisée via HTTPS

### Encryption TLS
Le TLS (Transport Layer Security) est un protocole de cryptage utilisé pour sécuriser les échanges de données sur Internet. Il utilise des clés publiques et privées pour authentifier les parties et chiffrer les données en transit, garantissant ainsi leur confidentialité et leur intégrité. Le site web est certifié HTTPS grâce à Let's Encrypt, certifiant également le nom de domaine l2-5.ephec-ti.be pour DNS et le serveur mail.

### Filtrage Anti-Spam
Le filtrage anti-spam est une technique utilisée pour identifier et bloquer les emails non sollicités et malveillants. Il utilise diverses méthodes telles que les listes blanches, les listes noires et l'analyse heuristique pour détecter et filtrer le spam.

### Sauvegarde des Configurations de l'Hôte VPS
La sauvegarde des configurations de l'hôte VPS (Virtual Private Server) consiste à stocker des copies des paramètres et des configurations du serveur pour restaurer rapidement son état en cas de défaillance ou de perte de données.

### Mise en Paramètres des Requêtes SQL
La mise en paramètres des requêtes SQL consiste à utiliser des paramètres pour les requêtes SQL afin de prévenir les attaques par injection SQL. Elle rend les requêtes insensibles aux manipulations malveillantes en les rendant statiques et non exécutables.

### Signature des Mails
La signature des mails est une méthode qui ajoute une signature électronique aux emails sortants pour prouver leur authenticité et leur origine légitime. Elle utilise des clés publiques et privées pour signer et vérifier les messages, renforçant ainsi la confiance dans la communication par email.

### Isolation Virtuelle de la Base de Données
L'isolation virtuelle de la base de données sépare le serveur web et la base de données dans des environnements virtuels distincts pour empêcher les accès non autorisés et limiter les risques de compromission des données sensibles; grâce à nous sous-réseaux de conteneurs DMZ et DB_net.

### Attribution des Privilèges Minimum aux Utilisateurs
L'attribution des privilèges minimum aux utilisateurs consiste à limiter les autorisations d'accès aux données en fonction des besoins spécifiques de chaque utilisateur. Cela réduit les risques de violation des données en restreignant l'accès aux seules actions nécessaires. Le conteneur php se connecte non pas au root, mais à un nouvel utilisateur qui n'a accès à la base de données qu'en lecture

NB: les attaques issues de failles de securité liées à l'application web ne seront pas trop pris en compte ici car elles dépendent des develloppeurs.

## 5. Gestion des Risques Résiduels et Procédures de Détection/Réaction/Récupération

Après avoir identifié les vulnérabilités et mis en place des contre-mesures, il est essentiel de gérer les risques résiduels et d'établir des procédures de détection, de réaction et de récupération en cas d'incidents de sécurité. Cette section aborde ces aspects pour assurer la continuité opérationnelle et la sécurité des systèmes informatiques.

### Risques Résiduels

Les risques résiduels sont les risques qui subsistent même après la mise en place de mesures de sécurité. Ils nécessitent une gestion continue pour minimiser leur impact sur les systèmes et les données. Les principaux risques résiduels identifiés sont :
- Haute disponibilité
- Redondance des infrastructures
- Load balancing
- Attaques par injection SQL
- Scripts inter-site (XSS)
- Vulnérabilités dans les logiciels et les protocoles utilisés
- Altération/violation des données
- Altération/violation des données de la base de données

### Procédures de Détection

La détection précoce des incidents de sécurité est cruciale pour limiter leur impact et prévenir toute compromission des systèmes. Les procédures de détection comprennent :

- Surveillance en temps réel du trafic réseau pour détecter les activités suspectes
- Analyse des journaux système et des fichiers de logs pour repérer les anomalies
- Utilisation de systèmes de détection d'intrusion pour identifier les tentatives d'accès non autorisées
- Mise en place de scanners de vulnérabilités pour repérer les failles de sécurité potentielles

### Procédures de Réaction

En cas d'incident de sécurité avéré, des procédures de réaction doivent être mises en œuvre pour contenir la menace et restaurer l'intégrité des systèmes. Les étapes typiques de réaction comprennent :

- Isolation des systèmes compromis pour éviter la propagation de l'attaque
- Analyse approfondie de l'incident pour comprendre sa nature et son origine
- Notification des parties prenantes concernées, y compris les autorités compétentes et les clients
- Restauration des systèmes à partir des sauvegardes disponibles
- Renforcement des mesures de sécurité pour prévenir de futures attaques similaires

### Procédures de Récupération

Une fois que la menace est contenue et que les systèmes sont sécurisés, des procédures de récupération sont nécessaires pour rétablir pleinement les opérations. Cela implique :

- Vérification de l'intégrité des données et des systèmes restaurés
- Rétablissement progressif des services pour minimiser l'impact sur les utilisateurs
- Évaluation post-incident pour identifier les leçons apprises et améliorer les mesures de sécurité
- Formation du personnel sur les meilleures pratiques de sécurité et les procédures à suivre en cas d'incident similaire à l'avenir

La gestion efficace des risques résiduels et la mise en place de procédures de détection, de réaction et de récupération sont essentielles pour assurer la résilience des systèmes informatiques face aux menaces de sécurité.

## 6. Amélioration de l'infrastructure

### Serveurs de Backup
Les serveurs de backup sont des dispositifs utilisés pour maintenir la disponibilité des services en cas de panne ou d'attaque sur le serveur principal. Ils stockent également des sauvegardes des données pour garantir leur intégrité.

## Laod balancing
pouurais être utlile si l'un des serveur tombe.

# Conclusion

Cette analyse approfondie des risques et des contre-mesures associées représente une étape cruciale dans la gestion de la sécurité de notre infrastructure informatique. En identifiant avec précision les menaces potentielles et en mettant en œuvre des mesures adaptées, nous renforçons la résilience de notre système face aux cybermenaces. 

# Bibliographie && sources

 chatgpt;
 copilot;
 System Administration Ethics :
Ten Commandments for Security and Compliance in a Modern Cyber World Igor Ljubuncic, Tom Litterer 2019.
https://github.com/Correba/T206/wiki/Analyse-de-s%C3%A9curit%C3%A9-:-l1%E2%80%901
https://github.com/CiamalaKombeGreg/Sys-II/wiki/Rapport-analyse-s%C3%A9curit%C3%A9#11-serveur-vps-