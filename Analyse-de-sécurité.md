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


![schéma infrastructure Domain l2-5  ]
(https://cdn.discordapp.com/attachments/1194961095727796255/1233422859775508621/20240426_162044.jpg?ex=662d0a0d&is=662bb88d&hm=83a6607e52ca13f90c80dce5144327bd2752cc159aa226def11c465791cf98fe&)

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

## III- Evaluation Des Risques

### Serveur DNS

| Menace               | Probabilité | Impact | Estimation du Risque | Contre-mesure |
|----------------------|-------------|--------|-----------------------|---------------|
| ID Spoofing   | Faible      | Fort   | Moyen                 | DNSSEC        |
| Corruption de Cache DNS  | Faible | Fort | Moyen                 | DNSSEC        |
| DOS (Denial Of Service)  | Moyenne | Fort | Elevé               | Serveur de backup |
| Intégrité des hôtes | Faible      | Fort   | Moyen                 | Serveur de backup, Sauvegarde des configurations |

### Serveur Web

| Menace               | Probabilité | Impact | Estimation du Risque | Contre-mesure |
|----------------------|-------------|--------|-----------------------|---------------|
| DOS (Denial Of Service)  | Moyenne | Fort | Elevé               | Serveur de backup |
| Mauvais Contrôle d'Accès  | Moyenne | Fort | Elevé                | Filtrage d'accès et isolation des services |
| Faille Cryptographique  | Haute     | Moyen  | Elevé               | Mise à jour et sécurisation HTTPS |
| Attaque par Injection | Faible     | Fort   | Moyen                 | Sécurisation des champs inputs et requêtes paramétrées |
| Scripting Inter Site (XSS) | Faible | Moyen | Moyen                 | Mise à jour, surveillance et pare-feu adéquat |
| Intégrité des hôtes | Faible     | Fort   | Moyen                 | Serveur de backup, Sauvegarde des configurations |
| Mauvaise Réputation de l'Entreprise | Faible | Fort | Faible           | Mise à jour et sécurisation HTTPS |
| Altération/Violation des Données | Moyen | Fort | Moyen               | Isolation virtuelle de la base de données, Attribution des privilèges minimum aux utilisateurs |

### Serveur Mail

| Menace               | Probabilité | Impact | Estimation du Risque | Contre-mesure |
|----------------------|-------------|--------|-----------------------|---------------|
| DOS (Denial Of Service)  | Moyenne | Fort | Elevé               | Serveur de backup |
| Mauvais Contrôle d'Accès  | Moyenne | Fort | Elevé                | Filtrage d'accès |
| Faille Cryptographique  | Haute    | Moyen  | Elevé                | Mise à jour et encryption TLS |
| Faille de Confidentialité | Moyenne | Moyen | Moyen                   | Encryption TLS et filtrage d'accès |
| Intégrité des Données | Haute    | Fort   | Elevé                   | Encryption TLS |
| Intégrité des Services Mails | Moyenne | Fort | Elevé                   | Pare-feu, DMZ, gestion d'accès et validation des configurations |
| Intégrité des hôtes | Faible     | Fort   | Moyen                   | Serveur de backup, Sauvegarde des configurations |
| Spam | Haute | Fort | Très élevé                                | Filtrage des mails |
| Mauvaise Réputation de l'Entreprise | Faible | Fort | Faible            | Encryption TLS, Filtrage d'accès, Signature des mails |

## IV- Choix Et Mise En Œuvre Des Contre-Mesures 

Ces contre-mesures, visant à renforcer la sécurité de l'infrastructure, peuvent être appliquées à différents composants, notamment :

**Nginx (Serveur Web) :**  
 
* Utiliser HTTPS pour chiffrer les communications avec les sites web.  
* Configurer des règles de pare-feu pour limiter l'accès au serveur.  
* Mettre en place des journaux d'accès pour surveiller l'activité et détecter les anomalies.    

**Serveur DNS (Bind9) :**  

* Appliquer les mises à jour régulières pour corriger les vulnérabilités connues.  
* Configurer correctement les zones DNS et les enregistrements pour éviter les attaques de déni de service et de détournement.    

**Serveur de messagerie :**  

* Utiliser des filtres anti-spam et anti-phishing pour protéger les utilisateurs contre les e-mails malveillants.  
* Configurer la validation des certificats pour sécuriser les connexions SMTP et IMAP.    

**Base de données (MariaDB) :**  

* Appliquer le principe du moindre privilège en limitant les droits d'accès aux utilisateurs.  
* Chiffrer les données sensibles stockées dans la base de données.  
* Mettre en œuvre des sauvegardes régulières pour prévenir la perte de données en cas d'incident.    

**Serveur PHP :**  

* Mettre à jour régulièrement PHP et les frameworks utilisés pour éviter l'exploitation de vulnérabilités connues.  
* Utiliser des mécanismes de validation des entrées utilisateur pour prévenir les attaques par injection de code.    

**VPS (OVH) :**  

Notre infrastructure se trouvant sur un vps, la compagnie propose et recommande des [tutoriels et des propotocoles](https://help.ovhcloud.com/csm/fr-vps-security-tips?id=kb_article_view&sysparm_article=KB0047708)    

* Renforcer l'accès au VPS en utilisant des clés SSH pour l'authentification et en désactivant l'accès root.  
* Configurer des règles de pare-feu pour limiter l'accès au VPS depuis des adresses IP autorisées.  
* Mettre en place une surveillance systématique des journaux pour détecter les activités suspectes.  

NB: les attaques issues de failles de securité liées à l'application web ne seront pas trop pris en compte ici car elles dépendent des develloppeurs.

## V- Gestion des Risques Résiduels et Procédures de Détection/Réaction/Récupération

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

## VI- Amélioration de l'infrastructure

### Serveurs de Backup
Les serveurs de backup sont des dispositifs utilisés pour maintenir la disponibilité des services en cas de panne ou d'attaque sur le serveur principal. Ils stockent également des sauvegardes des données pour garantir leur intégrité.

## Laod balancing
pouurais être utlile si l'un des serveur tombe.

# Conclusion

Cette analyse approfondie des risques et des contre-mesures associées représente une étape cruciale dans la gestion de la sécurité de notre infrastructure informatique. En identifiant avec précision les menaces potentielles et en mettant en œuvre des mesures adaptées, nous renforçons la résilience de notre système face aux cybermenaces. 

# Bibliographie && sources

**chatgpt**;  
**copilot**;     
**System Administration Ethics** :  Ten Commandments for Security and Compliance in a Modern Cyber World Igor Ljubuncic, Tom Litterer 2019.   
https://github.com/Correba/T206/wiki/Analyse-de-s%C3%A9curit%C3%A9-:-l1%E2%80%901   
**cours d'administration et réseaux :**  https://epheclln.github.io/admin-II/th%C3%A9orie/4.1.%20Analyse%20de%20s%C3%A9curit%C3%A9.html