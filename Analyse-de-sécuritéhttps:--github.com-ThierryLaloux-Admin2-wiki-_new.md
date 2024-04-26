# Membres du groupe
| NOMS  |MATRICULE                            |
|-----|-------------------------------------|
| NOEL JUNIOR YANDO FOTSO  | HE202321    |
| Wilfried Zanmo           | HE202047    |
| Thierry Laloux           | HE202119    |

# Analyse de Sécurités 

## Introduction

Dans le cadre de notre cours d'administration système, nous avons appris à déployer des services et les sécuriser. Notre architecture comprend un serveur web, une base de données, un serveur mail, un serveur DNS et un réseau Docker. Ce rapport vise à présenter les différentes étapes de cette analyse, en mettant en lumière les spécificités de notre environnement.

## I- Identification des bien à protéger   

### Serveur VPS :
Vu que le serveur VPS va hébergé tous les logiciels et les données nécessaires au fonctionnement de notre infrastructure. Il est impératif de garantir sa sécurité contre tout accès non autorisé.   

**1- bien à protéger**     

* Nginx : Serveur Web hébergeant des sites web.
* Serveur DNS (intersystemconsortuim/bind9): Assurant la résolution DNS pour le nom de domaine l2-5.ephec-ti.be.
* Serveur de messagerie : Gérant les e-mails pour le domaine.
* Base de données (Marida DB) : Stockant des données sensibles.
* Serveur PHP : Exécutant des applications web dynamiques.
* VPS (OVH): qui héberge tous les biens de notre infrastructure   
 
Le schéma ci-dessous est une représentation logique de notre système:


![schéma infrastructure Domain l2-5  ](https://cdn.discordapp.com/attachments/1194961095727796255/1233422859775508621/20240426_162044.jpg?ex=662d0a0d&is=662bb88d&hm=83a6607e52ca13f90c80dce5144327bd2752cc159aa226def11c465791cf98fe&)

## II- Vulnérabilités et Menaces

Ici nous allons présentés les vulnérabilités est les menaces de chaque bien  

### Serveur DNS  

**1.1- Vulnérabilités**

* Le défaut de vérification d'authenticité et les lacunes en matière de sécurité réseau exposent les systèmes DNS à des risques de falsification de réponses et à des attaques potentielles qui compromettent l'intégrité des échanges DNS.    
* Les serveurs DNS peuvent être vulnérables en raison de faiblesses dans le traitement des requêtes, de vulnérabilités d'amplification DNS et de failles de sécurité sur les hôtes serveurs, exposant ainsi les systèmes à des attaques potentielles.  
* L'indisponibilité des services DNS peut empêcher l'accès à Internet, tandis que la perte de données web due à des configurations altérées peut causer des dommages irréparables.  

**1.2- Menaces** 

* Usurpation d'identité DNS (ID Spoofing)  
* Corruption de cache DNS (Cache Poisoning)     
* Attaques par déni de service (DOS)  
* Risques en cas de dysfonctionnement du serveur       

### Serveur Web    

**1.1- Vulnérabilités**  

* Les vulnérabilités de traitement des requêtes HTTP, telles que les attaques Slowloris ou Slow POST, ainsi que les lacunes dans le contrôle d'accès, peuvent permettre aux attaquants de submerger les serveurs web avec des requêtes invalides et d'accéder à des ressources sensibles.
* L'utilisation de protocoles obsolètes ou vulnérables, des paramètres de chiffrement faibles et l'absence de chiffrement de bout en bout exposent les communications à des risques de compromission et de vulnérabilité aux attaques.  
* Les permissions excessives sur la base de données, le manque de sécurité au niveau du serveur, l'absence de validation des entrées utilisateur et l'utilisation de requêtes SQL non paramétrées exposent la base de données à des risques d'accès non autorisés et de compromission des données.  
* Le défaut de validation des entrées utilisateur et l'absence de stratégies de sécurité au niveau des navigateurs exposent les systèmes aux risques d'exécution de code malveillant et d'attaques XSS (Cross-Site Scripting).   

**1.2- Menaces**

* Attaques par déni de service (DOS)  
* Failles cryptographiques  
* Attaques par injection  
* Attaques de type XSS    

### Server Mail  

**1.1- Vulnérabilités**  

* Des erreurs de configuration peuvent entraîner la fuite d'informations sensibles stockées sur le serveur de messagerie.  
* Les serveurs de messagerie sont susceptibles d'être attaqués par force brute pour accéder aux comptes e-mail.  
* Les serveurs de messagerie peuvent être utilisés pour envoyer du spam ou des courriers de phishing, affectant leur réputation et entraînant un blocage.  
* Les logiciels de serveur de messagerie peuvent contenir des vulnérabilités exploitées par des attaquants.  

**1.2- Menaces**  

* Menaces sur la confidentialité  
* Menaces sur l’intégrité  
* Menaces sur la disponibilité  
* Le courrier indésirable

### server VPS 
 
**1.1- Vulnérabilités** 
  
* Vulnérabilités réseau : Les ports ouverts et mal sécurisés ainsi que les configurations de pare-feu inappropriées peuvent rendre le serveur vulnérable aux attaques réseau.  
* Manque de mises à jour de sécurité : Le défaut de mise à jour régulière du système d'exploitation et des logiciels peut laisser le serveur exposé à des vulnérabilités connues.  
* Accès non autorisés : Les accès non autorisés aux ressources système ou aux données stockées sur le serveur peuvent compromettre sa sécurité.  
* Fuites d'informations sensibles : Les informations sensibles stockées sur le serveur, telles que les mots de passe ou les données clients, peuvent être exposées en cas de faille de sécurité.  

**1.2- Menaces**   

* Exploitation des vulnérabilités logicielles : Les logiciels sur le serveur VPS peuvent contenir des vulnérabilités qui peuvent être exploitées par des attaquants pour accéder au système ou aux données.  
* Attaques par exploit zero-day : Les attaquants peuvent utiliser des exploits zero-day, qui sont des vulnérabilités logicielles fraîchement découvertes et non corrigées, pour compromettre la sécurité du serveur.    
* Fuites d'informations sensibles : Les données stockées sur le serveur VPS, telles que les informations clients, les mots de passe ou les données financières, peuvent être exposées en cas de faille de sécurité.  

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