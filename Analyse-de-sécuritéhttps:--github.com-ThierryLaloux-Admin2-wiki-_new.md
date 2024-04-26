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
les principales vulnérabilités que nous avons identifiées et regroupées en trois grand groupes (confidentialité, intégrité, vulnérabilité) sont: 

### Ménaces sur la confidentialité

Bruteforce: Tentatives répétées et automatiques de deviner un mot de passe en essayant différentes combinaisons.
Erreur de configuration: Configuration incorrecte des paramètres de sécurité, ce qui peut entraîner une exposition involontaire de données sensibles.
Attaques de reconnaissance pour récupérer la topologie du réseau de l'infrastructure: Tentatives visant à identifier les systèmes, les services et les utilisateurs présents sur le réseau afin de planifier des attaques ultérieures.

### Ménaces sur l'intégrité

Modification de fichiers critiques: Altération non autorisée des fichiers système ou de données sensibles, compromettant ainsi leur intégrité.
Attaque de DNS spoofing: Falsification de la résolution DNS pour rediriger les utilisateurs vers des serveurs malveillants, compromettant l'intégrité des données échangées.
Attaque par cache poisoning: Modification du contenu du cache DNS pour diriger les utilisateurs vers des ressources malveillantes, menaçant ainsi l'intégrité des données.

### Ménaces sur la disponibilité

Attaque par déni de services (DDoS): Saturation délibérée des ressources d'un système, rendant les services inaccessibles aux utilisateurs légitimes.
Faille du système d'exploitation du service: Vulnérabilité du système d'exploitation utilisé par le service, pouvant être exploitée pour compromettre sa disponibilité.
Intrusion physique sur le site où sont hébergés les services: Accès physique non autorisé aux locaux où les serveurs sont hébergés, pouvant entraîner des interruptions de service ou des compromissions de données.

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