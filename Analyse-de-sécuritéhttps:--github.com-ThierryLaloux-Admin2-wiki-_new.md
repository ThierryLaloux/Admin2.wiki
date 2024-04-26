# Membres du groupe
| NOMS  |MATRICULE                            |
|-----|-------------------------------------|
| NOEL JUNIOR YANDO FOTSO  | HE202321    |
| Wilfried zanmo           | HE202047    |

# Analyse de Sécurités 

## Introduction

Dans le cadre de notre cours d'administration système, nous avons appris à déployer des services et les sécuriser. Notre architecture comprend un serveur web, une base de données, un serveur mail, un serveur DNS et un réseau Docker. Ce rapport vise à présenter les différentes étapes de cette analyse, en mettant en lumière les spécificités de notre environnement.

## identification des bien à protéger   

### Serveur VPS :
Le serveur VPS constitue l'infrastructure principale hébergeant tous les conteneurs Docker. Il est impératif de garantir sa sécurité contre tout accès non autorisé.

### Conteneurs Docker :
Chaque conteneur Docker représente un bien à protéger :

* Nginx : Serveur Web hébergeant des sites web.
* Serveur DNS : Assurant la résolution DNS pour l'infrastructure.
* Serveur de messagerie : Gérant les e-mails pour le domaine.
* Base de données (DB) : Stockant des données sensibles.
* Serveur PHP : Exécutant des applications web dynamiques.
* VPS : qui héberge tous les biens de notre infracteur  
### Données :
Les données stockées dans la base de données ainsi que les e-mails et les informations de configuration du serveur de messagerie sont des biens critiques à protéger.

### Réseaux Docker :
Les réseaux Docker, comme ceux séparant Nginx, PHP et la base de données, doivent être sécurisés pour limiter l'accès non autorisé entre les conteneurs. Il en advient de positionner la base de donner dans une zone réseau non-accessible par le public, certains serveurs devront pour leur cas être positionner dans une DMZ (Zone démilitarisé).

Le schéma ci-dessous est une représentation logique de notre système:


![image](https://github.com/ThierryLaloux/Admin2/assets/67079434/df5a7e81-fad1-4714-83b2-b4bc471c7393)

## 2.Vulnérabilité et ménaces

### Serveur DNS

#### Usurpation d'identité DNS (ID Spoofing)
L'usurpation d'identité DNS est une méthode utilisée par les pirates pour falsifier les réponses DNS. Cela permet de diriger le trafic légitime vers des sites malveillants. Cette attaque tire parti des faiblesses dans la façon dont les serveurs DNS traitent les identifiants de requête.

##### Possibles causes de la vulnérabilité:
- Prédictibilité des IDs DNS (Les identifiants de requête DNS peuvent être devinés facilement.)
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

### analyse des vulnérabilités

nous avons sélectionné et mis en œuvre des contre-mesures appropriées. Cela comprend l'utilisation de TLS pour sécuriser nos communicationssur tous les services. La mise en place de mesures de sécurité supplémentaires telles que les filtres anti-spam pour nos services mail, ainsi que l'application de bonnes pratiques de sécurité dans la configuration de nos serveurs.

| #   | Menace                              | Probabilité | Impact                    | Estimation du Risque | Contre-mesure                                    |
|-----|-------------------------------------|-------------|---------------------------|----------------------|--------------------------------------------------|
| 1   | Perte de données (panne disque)    | Moyenne     | Fort                      | Élevé                | Backup hors site                                 |
| 2   | Injections SQL                     | Moyen       | Faible (pas d'info critique)| Moyen               | Sécurisation des champs d'input                  |
| 3   | Accès non autorisé depuis le réseau| Moyenne     | Fort                      | Élevé                | Sécurisation des accès administrateur et ségrégation en VLANs |
| 4   | Intrusion physique                 | Moyenne     | Fort                      | Élevé                | Accès protégé au local                          |
| 5   | Déni de service (interne)          | Faible      | Faible (service non essentiel)| Faible            | Système de détection de DoS                     |
| 6   | Bruteforce                          | Moyenne     | Moyen                     | Moyen                | Renforcement de l'authentification et des politiques de mots de passe |
| 7   | Erreur de configuration             | Moyenne     | Moyen                     | Moyen                | Mise en place de processus de gestion des configurations sécurisées |
| 8   | Attaques de reconnaissance          | Moyenne     | Moyen                     | Moyen                | Surveillance du réseau et utilisation de pare-feu et de systèmes de détection d'intrusion |
| 9   | Modification de fichiers critiques  | Faible      | Fort                      | Moyen                | Surveillance des modifications de fichiers et utilisation de contrôles d'accès |
| 10  | Attaque de DNS spoofing             | Faible      | Fort                      | Moyen                | Configuration sécurisée du serveur DNS et surveillance du trafic DNS |
| 11  | Attaque par cache poisoning         | Faible      | Moyen                     | Faible               | Mise à jour régulière des serveurs DNS et surveillance du trafic DNS |
| 12  | Faille du système d'exploitation    | Faible      | Fort                      | Moyen                | Application des correctifs de sécurité et configuration sécurisée du système |
| 13  | Intrusion physique sur le site      | Faible      | Fort                      | Moyen                | Mise en place de mesures physiques de sécurité telles que les alarmes et les contrôles d'accès |

## 4.Contres mesures 
*ces contre mesures sont des proposition de chatgpt*

Afin de contrer les risques identifiés, nous avons pris les mesures suivantes :

### contrer les ménaces sur la confidentialité :

Bruteforce: Renforcement des politiques de mots de passe avec des exigences de complexité et des verrouillages automatiques après un certain nombre de tentatives infructueuses. en s'aidant de plateforme spécialisée de gestion de mot de passe.
Erreur de configuration: Révision régulière des configurations pour s'assurer qu'elles sont conformes aux normes de sécurité et aux meilleures pratiques. utiliser des commandes de checking des configuration, pour verifier nos fichiers de configurations.
Attaques de reconnaissance: Surveillance du trafic réseau et mise en place de firewalls pour détecter et bloquer les activités de reconnaissance suspectes.

### contrer les ménaces sur l'intégrité :

Modification de fichiers critiques: Mise en place de contrôles d'intégrité des fichiers pour détecter toute altération non autorisée. en utilisant des scripts qui par exple compare les hash des fichiers de configuration après des période regulières.
Attaque de DNS spoofing et Cache poisoning: Utilisation de solutions de DNSSEC pour garantir l'authenticité et l'intégrité des enregistrements DNS.

### contrer les ménaces sur la disponibilité :

Attaque par déni de services (DDoS): Déploiement de solutions de détection et de mitigation des attaques DDoS pour minimiser l'impact des tentatives de saturation. comme les reverse proxy.
Faille du système d'exploitation: Application régulière de correctifs de sécurité et de mises à jour pour combler les vulnérabilités connues.
Intrusion physique sur le site: Renforcement des mesures de sécurité physique telles que des systèmes de surveillance et de contrôle d'accès pour limiter les risques d'intrusion.

## 5.Gestion des risques résiduels et procédures de détection/réaction/récupération

Bien que nous ayons pris des mesures pour atténuer les risques, il est essentiel de reconnaître l'existence de risques résiduels. Pour anticiper ces derniers, nous avons développé des procédures complètes de détection, de réaction et de récupération en cas d'incident. Ces procédures comprennent :

### Détection proactive: 
Mise en place de systèmes de surveillance continue pour détecter les activités anormales ou les tentatives d'intrusion. Mise en place d'une surveillance en temps réel avec Nmap et wireshark combiné.

### Réaction immédiate: 
Activation de plans d'intervention prédéfinis pour répondre rapidement aux incidents et limiter leur propagation.

### Récupération efficace: 
Utilisation de stratégies de sauvegarde régulières et de plans de reprise d'activité pour restaurer les services affectés et garantir la continuité des opérations.

# 6.Amélioration continue

Nous nous engageons dans un processus d'évaluation continue de nos contre-mesures de sécurité. Cela inclut la surveillance de l'efficacité des mesures mises en œuvre, la correction des éventuelles lacunes et la mise à jour des procédures en fonction de l'évolution des menaces et des technologies.

# Conclusion

Cette analyse approfondie des risques et des contre-mesures associées représente une étape cruciale dans la gestion de la sécurité de notre infrastructure informatique. En identifiant avec précision les menaces potentielles et en mettant en œuvre des mesures adaptées, nous renforçons la résilience de notre système face aux cybermenaces. 

# Bibliographie && sources

 chatgpt;
 copilot;
 System Administration Ethics :
Ten Commandments for Security and Compliance in a Modern Cyber World Igor Ljubuncic, Tom Litterer 2019.