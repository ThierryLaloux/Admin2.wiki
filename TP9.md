#Woodytoys sur swarm et mise en place du cache
nous avons commancer par cloner le repo prof
```
git clone https://github.com/xavier-dubruille/woodytoys.git
```
puis nous avons fait un ```docker-compose --build ``` suivit de ```./build_push.sh``` 

```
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

# avec le "set -e" du début, je suis assuré que rien ne sera pushé si un seul build ne c'est pas bien passé

docker push zawil/woody_api:"$version"
docker push zawil/woody_api:latest

docker push zawil/woody_rp:"$version"
docker push zawil/woody_rp:latest

docker push zawil/woody_front:"$version"
docker push zawil/woody_front:latest

docker push zawil/woody_database:"$version"
docker push zawil/woody_database:latest```
```

nous allons diviser le travail en plusieurs parties pour une meilleure organisation :

### a) Identification des limitations et ajustement du nombre de réplicas :

1. **Observation des limitations :**
   - Utilisation de la console web ou de la commande `time wget -r http://localhost:80/` pour évaluer les performances actuelles.
   - Identifier les ralentissements artificiels introduits dans chaque service.
![image](https://github.com/ThierryLaloux/Admin2/assets/67079434/27c0de68-876e-4965-b40f-6105e9328f44)


2. **Augmentation des réplicas :**
   - Modifier le fichier `docker-compose.yml` pour augmenter le nombre de réplicas.
   - Observer l'impact sur les performances.

#### Observation des Limitations :

Pour observer les limitations actuelles, exécutez la commande `time wget -r http://localhost:80/` pour chaque service. Par exemple, pour l'API :

```bash
time wget -r http://localhost:80
```

![image](https://github.com/ThierryLaloux/Admin2/assets/67079434/c5ee5b01-4c16-4ce0-8afc-e19b0b4a43ca)

puis nous avons modifier le docker-compose.yml pour que les commandes soient compatibles avec ```stack```

```                                                                                 
version: "3.9"

services:
  db:
    image: mysql:latest
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass

  redis:
    image: redis:latest
    ports:
      - "6379:6379"
    restart: always

  api:
    image: services_api
    restart: always
    depends_on:
      - db
      - redis

  front:
    image: services_front

  reverse:
    image: services_reverse
    ports:
      - "80:8080"
    depends_on:
      - front
      - api

```

![image](https://github.com/ThierryLaloux/Admin2/assets/67079434/6bfeac5c-13d4-49bc-a12c-3a7cd01137dc)



#### Augmentation des Réplicas :

1. Modifier le fichier `docker-compose.yml` pour augmenter le nombre de réplicas dans chaque service. Par exemple, pour l'API, ajoutez :

   ```yaml
   api:
     ...
     deploy:
       replicas: 3  # Augmentez le nombre de réplicas selon vos besoins
   ```

2. Redéployez le stack sans arrêter les services :

   ```bash
   docker stack deploy -c docker-compose.yml l2-5_stack
   ```

3. À l'aide de la console web ou de la commande `time wget -r http://localhost:80/`, évaluez à nouveau les performances.

### b) Amélioration des performances avec Docker Swarm :

En plus d'ajuster les réplicas, vous pouvez envisager d'autres améliorations, notamment :

- **Healthchecks pour l'API :**
  - Définissez des healthchecks dans le fichier `docker-compose.yml` pour surveiller l'état de l'API.
  - Par exemple :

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

- **Placement Constraint pour la base de données :**
  - Utilisez des contraintes de placement pour contrôler où les services s'exécutent.
  - Par exemple, pour limiter la base de données à un nœud spécifique :

    ```yaml
    db:
      ...
      deploy:
        placement:
          constraints:
            - node.hostname == zawill
    ```

Après avoir appliqué ces changements, évaluez à nouveau les performances et observez les améliorations.

En suivant ces étapes proposé par [chatgpt](https://chatgpt.com/), nous avons identifier les limitations, ajuster les réplicas et envisager des améliorations supplémentaires pour optimiser les performances de votre application sur Docker Swarm. que nous rajouterons si tout marche bien à la fin.

#CDN

#DATABASE





 Un "bottleneck" signifie un goulot d'étranglement, c'est-à-dire un point dans un système où le débit ou la performance est limitée par une ressource spécifique. Dans le cas de votre application, la base de données est identifiée comme un bottleneck, ce qui signifie qu'elle ralentit potentiellement le fonctionnement global de l'application.

Pour résoudre ce problème, une solution possible serait d'implémenter la mise en cache des données. Cela consiste à stocker temporairement des données souvent utilisées dans une mémoire cache rapide, telle que Redis, afin de réduire le nombre de requêtes nécessaires à la base de données.

Avantage : La mise en cache permet d'améliorer considérablement les performances en réduisant le temps de réponse des requêtes, ce qui peut accélérer l'ensemble de l'application.

Inconvénient : Cependant, la mise en cache peut entraîner une complexité accrue de la gestion des données, ainsi que des problèmes de cohérence si les données en cache ne sont pas correctement synchronisées avec la base de données.

Particularité : Une mise en cache efficace nécessite une analyse minutieuse des modèles d'accès aux données de l'application afin de déterminer quelles données doivent être mises en cache et pendant combien de temps.
