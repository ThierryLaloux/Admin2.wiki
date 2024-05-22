# Rapport de TP : Woodytoys sur Swarm et Mise en Place du Cache

## Groupe
| NOMS                      | MATRICULE |
|---------------------------|-----------|
| NOEL JUNIOR YANDO FOTSO   | HE202321  |
| Wilfried Zanmo            | HE202047  |
| Thierry Laloux            | HE202119  |

## Objectifs
- Déployer Woodytoys sur Docker Swarm
- Mettre en place un système de cache avec Redis
- Identifier et améliorer les limitations de performance

# Introduction

L'objectif de ce TP est de déployer l'application Woodytoys sur Docker Swarm et d'optimiser ses performances en mettant en place un cache. Docker Swarm permet de gérer facilement des conteneurs en mode cluster, assurant ainsi la haute disponibilité et la scalabilité des services. En complément, l'utilisation de Redis comme cache peut considérablement améliorer les temps de réponse des services.

# 1. Déploiement de Woodytoys sur Docker Swarm

Nous avons commencé par cloner le dépôt du professeur :

```bash
git clone https://github.com/xavier-dubruille/woodytoys.git
```

Puis, nous avons construit les images Docker nécessaires avec la commande :

```bash
docker-compose --build
```

Ensuite, nous avons exécuté le script `build_push.sh` pour pousser les images sur DockerHub :

```bash
#!/bin/bash

set -e

default_version="3"
version=${1:-"$default_version"}

docker build -t zawil/woody_api:"$version" api
docker tag zawil/woody_api:"$version" zawil/woody_api:latest

docker build -t zawil/woody_rp:"$version" reverse-proxy
docker tag zawil/woody_rp:"$version" zawil/woody_rp:latest

docker build -t zawil/woody_database:"$version" database
docker tag zawil/woody_database:"$version" zawil/woody_database:latest

docker build -t zawil/woody_front:"$version" front
docker tag zawil/woody_front:"$version" zawil/woody_front:latest

# avec le "set -e" du début, je suis assuré que rien ne sera pushé si un seul build ne s'est pas bien passé

docker push zawil/woody_api:"$version"
docker push zawil/woody_api:latest

docker push zawil/woody_rp:"$version"
docker push zawil/woody_rp:latest

docker push zawil/woody_front:"$version"
docker push zawil/woody_front:latest

docker push zawil/woody_database:"$version"
docker push zawil/woody_database:latest
```

## Identification des limitations et ajustement du nombre de réplicas

### a) Observation des limitations

Pour observer les limitations actuelles, nous avons utilisé la console web et la commande suivante pour évaluer les performances des services :

```bash
time wget -r http://localhost:80/
```

**Observation :**

![image](https://github.com/ThierryLaloux/Admin2/assets/67079434/27c0de68-876e-4965-b40f-6105e9328f44)  

### b) Augmentation des réplicas

Nous avons modifié le fichier `docker-compose.yml` pour augmenter le nombre de réplicas des services.

**Exemple de modification :**

```yaml
api:
  ...
  deploy:
    replicas: 3  # Augmentez le nombre de réplicas selon vos besoins
```

Ensuite, nous avons redéployé le stack sans arrêter les services existants :

```bash
docker stack deploy -c docker-compose.yml l2-5_stack
```

### c) Vérification des performances

Nous avons réévalué les performances avec la même commande :

```bash
time wget -r http://localhost:80/
```

**Observation :**

![image](https://github.com/ThierryLaloux/Admin2/assets/67079434/c5ee5b01-4c16-4ce0-8afc-e19b0b4a43ca)

## 2. Amélioration des performances avec Docker Swarm

### a) Healthchecks pour l'API

Nous avons défini des healthchecks dans le fichier `docker-compose.yml` pour surveiller l'état de l'API :

```yaml
api:
  ...
  deploy:
    replicas: 3
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:80/health"]
      interval: 10s
      timeout: 5s
      retries: 3
```

### b) Placement Constraint pour la base de données

Nous avons utilisé des contraintes de placement pour contrôler où les services s'exécutent. Par exemple, pour limiter la base de données à un nœud spécifique :

```yaml
db:
  ...
  deploy:
    placement:
      constraints:
        - node.hostname == zawill
```

Après avoir appliqué ces changements, nous avons évalué à nouveau les performances et observé les améliorations.

# Mise en place du Cache

## Stratégie de cache aside avec Redis

Nous avons ajouté un service Redis dans notre fichier `docker-compose.yml` et adapté le code backend pour utiliser Redis comme cache.

### Ajout de Redis dans `docker-compose.yml`

```yaml
redis:
  image: redis:latest
  ports:
    - "6379:6379"
  restart: always
```

### Adaptation du code backend

Exemple de code en Python pour utiliser Redis comme cache :

```python
import redis

r = redis.Redis(host='redis', port=6379, db=0)

# Enregistre la value 'value' dans la clé 'key' pour une durée de 60 secondes
r.setex('key', 60, 'value')

# Récupère la valeur de 'key' (renvoie None si elle n'existe pas/plus)
value = r.get('key')
```

### Évaluation de l'amélioration des performances

Après avoir mis en place le cache, nous avons observé une amélioration des temps de réponse des services. L'amélioration exacte dépend des données mises en cache et des requêtes effectuées.

# CDN

## Utilisation d'un CDN pour les ressources statiques

Un CDN (Content Delivery Network) est un réseau de serveurs répartis géographiquement qui permet de livrer du contenu plus rapidement en utilisant un serveur proche de l'utilisateur. Nous avons configuré un CDN pour les ressources statiques de notre application.

### Mise en place du CDN avec Gcore

Nous avons créé un compte sur Gcore et suivi les étapes pour configurer un CDN. Nous avons ensuite adapté notre code HTML pour utiliser les URLs du CDN.  

![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/600092cf-f9a2-4bd4-b670-bcaaf98d4811)   

![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/fe818b76-fc9d-478c-aac6-37844ed6a310)


### Évaluation de l'impact du CDN

Nous avons constaté une réduction significative du temps de chargement des ressources statiques, améliorant ainsi l'expérience utilisateur globale.

# Database

La base de données reste un goulot d'étranglement potentiel dans notre application. Une solution pour améliorer les performances serait d'implémenter la mise en cache des données avec Redis, comme décrit précédemment.

**Avantage :** La mise en cache réduit les temps de réponse en diminuant le nombre de requêtes vers la base de données.

**Inconvénient :** La mise en cache peut entraîner des problèmes de cohérence des données si elle n'est pas correctement gérée.

**Particularité :** Une analyse minutieuse des modèles d'accès aux données est nécessaire pour déterminer quelles données doivent être mises en cache et pour combien de temps.

En suivant ces étapes, nous avons pu déployer Woodytoys sur Docker Swarm, mettre en place un cache avec Redis et améliorer les performances globales de l'application.