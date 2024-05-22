# Rapport de TP : High Scalability on Woodytoys

## Groupe
| NOMS                      | MATRICULE |
|---------------------------|-----------|
| NOEL JUNIOR YANDO FOTSO   | HE202321  |
| Wilfried Zanmo            | HE202047  |
| Thierry Laloux            | HE202119  |

## Objectifs
- Diviser l'application Woodytoys en microservices
- Mettre en place un message broker pour la communication asynchrone
- Protéger l'API contre une utilisation abusive

# Introduction

La haute scalabilité est la capacité d’un système à s’adapter à une augmentation ou une diminution de la demande en ressources de manière fluide et efficace. Jusqu’ici, nous avons amélioré la robustesse et les performances de notre infrastructure. Maintenant, nous allons nous concentrer sur la scalabilité de l’application en adoptant une architecture de microservices et en mettant en place un broker de messages pour permettre une communication asynchrone entre les différents services.

# 1. Microservices

## Division en microservices

Pour rendre notre application scalable, nous l'avons divisée en microservices. Les microservices étant découplés et indépendants, il est possible de les scaler individuellement en fonction de leur charge respective. Cela permet d’allouer des ressources de manière plus précise et efficace aux services les plus sollicités.

Service d'authentification : pour les endpoints relatifs aux utilisateurs (/api/users/*).
Service des produits : pour les endpoints relatifs aux produits (/api/products/*).
Service des commandes : pour les endpoints relatifs aux commandes (/api/orders/*).

 créer une application Flask séparée pour chaque service. ici je n'ai cree qu'un seul mais on peut l'adapter.
```
# auth_service.py
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/api/users/<user_id>', methods=['GET'])
def get_user(user_id):
    # Logique pour obtenir les informations de l'utilisateur
    return jsonify({'user_id': user_id, 'name': 'John Doe'})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8082)
```

 Dockerfile pour chaque service (à repeter pour chaque service):

```# Dockerfile for auth-service
FROM python:3.8-slim

WORKDIR /app

COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "auth_service.py"]
```

nouveau docker-compose.yml integrant tous les services

```
version: '3.9'

services:
  auth-service:
    build:
      context: ./auth-service
    ports:
      - "8082:8082"

  product-service:
    build:
      context: ./product-service
    ports:
      - "8083:8083"

  order-service:
    build:
      context: ./order-service
    ports:
      - "8084:8084"

  db:
    build: ./database
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'

  api:
    build: ./api
    restart: always
    links:
      - "db"

  front:
    build: ./front

  reverse:
    build: ./reverse-proxy
    ports:
      - "80:8080"
    depends_on:
      - front
      - api

  redis:
    image: redis:latest
    ports:
      - "6379:6379"
    restart: always

  nginx:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - auth-service
      - product-service
      - order-service
      - db
      - api
      - front
      - redis

```


### de configuration Nginx complete 

Pour que Nginx redirige vers le bon service en fonction du endpoint demandé, nous avons adapté la configuration suivante :

```
# nginx.conf
server {
    listen 80;
    server_name api.example.com;

    # Redirection des endpoints /api/users/* vers le service d'authentification
    location ^~ /api/users/ {
        proxy_pass http://auth-service:8082;
    }

    # Redirection des endpoints /api/products/* vers le service des produits
    location ^~ /api/products/ {
        proxy_pass http://product-service:8083;
    }

    # Redirection des endpoints /api/orders/* vers le service des commandes
    location ^~ /api/orders/ {
        proxy_pass http://order-service:8084;
    }

    # Configuration par défaut pour les autres requêtes
    location / {
        root /var/www/html;
        index index.html index.htm;
    }
}

```

## Observation et Scalabilité

Bien que les microservices présentent de nombreux avantages en matière de scalabilité, la migration vers une architecture de microservices implique une planification, une conception et une mise en œuvre soigneuses. Cela ajoute également de la complexité, qui n’est parfois pas nécessaire.

# 2. Communication Asynchrone

## Mise en place de RabbitMQ

RabbitMQ est un service de messagerie basé sur des files d’attente où des services peuvent envoyer et recevoir des messages.

### Avantages de RabbitMQ
- **Décloupler les services** : Les microservices deviennent plus indépendants.
- **Résilience accrue** : L'application peut continuer à fonctionner même si un service est hors service.
- **Gestion des pics de demande** : Les pics remplissent juste la file d’attente sans 'noyer' le système.
- **Scalabilité indépendante** : Un service peut remplir la file d'attente, et plusieurs autres peuvent traiter les messages.

### Exemple d'utilisation de RabbitMQ en Python
Installer RabbitMQ :
Ajoutez le service RabbitMQ à votre fichier docker-compose.yml.

Ajouter les scripts d'envoi et de réception de messages :
Créez des scripts Python pour envoyer et recevoir des messages.

Modifier les scripts pour vérifier la réception des messages :
Adaptez le script de réception pour créer un fichier nommé test.aa lorsque le message est lu.

Voici comment on a fait:

1. Ajouter RabbitMQ à docker-compose.yml
Ajoutez le service RabbitMQ à votre fichier docker-compose.yml :

yaml
Copy code
version: '3.9'

services:
  auth-service:
    build:
      context: ./auth-service
    ports:
      - "8082:8082"

  product-service:
    build:
      context: ./product-service
    ports:
      - "8083:8083"

  order-service:
    build:
      context: ./order-service
    ports:
      - "8084:8084"

  db:
    build: ./database
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'

  api:
    build: ./api
    restart: always
    links:
      - "db"

  front:
    build: ./front

  reverse:
    build: ./reverse-proxy
    ports:
      - "80:8080"
    depends_on:
      - front
      - api

  redis:
    image: redis:latest
    ports:
      - "6379:6379"
    restart: always

  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"
      - "15672:15672"
    restart: always

  nginx:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - auth-service
      - product-service
      - order-service
      - db
      - api
      - front
      - redis
      - rabbitmq
2. Créer les scripts Python pour RabbitMQ
Créez deux fichiers Python : send.py pour envoyer des messages et receive.py pour recevoir des messages.

send.py :

python
Copy code
#!/usr/bin/env python
import pika

connection = pika.BlockingConnection(pika.ConnectionParameters('rabbitmq'))
channel = connection.channel()

channel.queue_declare(queue='hello')

channel.basic_publish(exchange='',
                      routing_key='hello',
                      body='Hello World!')
print(" [x] Sent 'Hello World!'")
connection.close()
receive.py :

python
Copy code
#!/usr/bin/env python
import pika
import os

connection = pika.BlockingConnection(pika.ConnectionParameters('rabbitmq'))
channel = connection.channel()

channel.queue_declare(queue='hello')

def callback(ch, method, properties, body):
    print(" [x] Received %r" % body)
    os.system('touch test.aa')

channel.basic_consume(queue='hello',
                      on_message_callback=callback,
                      auto_ack=True)

print(' [*] Waiting for messages. To exit press CTRL+C')
channel.start_consuming()
3. Ajouter les dépendances nécessaires
Créez un fichier requirements.txt pour les dépendances Python :

Copy code
pika
4. Dockeriser les scripts
Créez un Dockerfile pour les scripts d'envoi et de réception de messages.

Dockerfile pour le service RabbitMQ client (par exemple, dans un dossier rabbitmq-client) :

dockerfile
Copy code
FROM python:3.8-slim

WORKDIR /app

COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "receive.py"]
5. Ajouter le service RabbitMQ client à docker-compose.yml
Ajoutez le service RabbitMQ client à votre fichier docker-compose.yml :

yaml
Copy code
  rabbitmq-client:
    build:
      context: ./rabbitmq-client
    depends_on:
      - rabbitmq
6. Exécuter Docker Compose
Lancez tous les services avec Docker Compose :

bash
Copy code
docker-compose up --build
7. Tester l'envoi et la réception de messages
Envoyer un message :
Ouvrez un terminal dans le conteneur du client RabbitMQ et exécutez send.py :
bash
Copy code
docker-compose exec rabbitmq-client python send.py
Vérifier la réception :
Le script receive.py doit automatiquement recevoir le message et créer un fichier nommé test.aa dans le conteneur du client RabbitMQ. Vous pouvez vérifier cela en ouvrant un terminal dans le conteneur et en listant les fichiers :
bash
Copy code
docker-compose exec rabbitmq-client ls
Vous devriez voir test.aa dans la liste des fichiers, confirmant que le message a été reçu et que le fichier a été créé.



# 3. API Gateway

## Protection de l'API

Une API Gateway bien conçue est essentielle pour atteindre une haute scalabilité. Nous avons utilisé Nginx pour implémenter plusieurs aspects importants, tels que HTTPS et les redirections en fonction des URL.

Pour implémenter la protection de votre API contre une utilisation abusive en limitant le nombre de requêtes par minute avec Nginx, vous pouvez utiliser le module `ngx_http_limit_req_module`, qui est disponible dans la version gratuite de Nginx. Voici comment vous pouvez procéder pour configurer cette limitation de requêtes dans votre projet actuel.

### Étapes de l'implémentation

1. **Configurer le module de limitation de requêtes dans Nginx** :
   - Modifiez le fichier de configuration Nginx pour inclure la directive de limitation de requêtes.

2. **Tester la configuration** :
   - Testez la configuration pour s'assurer qu'elle fonctionne correctement en simulant des requêtes abusives.

### 1. Configurer le module de limitation de requêtes dans Nginx

Modifiez votre fichier `nginx.conf` pour inclure les directives nécessaires à la limitation des requêtes. Voici un exemple de configuration pour limiter les requêtes à 10 par minute par adresse IP :

```nginx
http {
    # Define a rate limit zone named "one" with a 10MB shared memory zone
    limit_req_zone $binary_remote_addr zone=one:10m rate=10r/m;

    server {
        listen 80;
        server_name api.example.com;

        location / {
            # Apply the rate limit defined above
            limit_req zone=one burst=20 nodelay;
            
            proxy_pass http://backend_service;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # Other location blocks for different services...
    }
}
```

### Explication des directives

- `limit_req_zone $binary_remote_addr zone=one:10m rate=10r/m;` : Crée une zone de limitation de requêtes appelée "one" avec une taille de mémoire partagée de 10MB, permettant jusqu'à 10 requêtes par minute par adresse IP.
- `limit_req zone=one burst=20 nodelay;` : Applique la limite de requêtes définie dans la zone "one". Le paramètre `burst=20` permet un certain nombre de requêtes en rafale avant de commencer à limiter, et `nodelay` empêche toute attente pour les requêtes dépassant la limite.

### 2. Tester la configuration

Pour tester cette configuration, vous pouvez utiliser des outils comme `curl` ou écrire un script pour envoyer des requêtes répétées à votre API. Voici un exemple de script en Python pour tester les limites de requêtes :

```python
import requests
import time

url = "http://api.example.com/your_endpoint"

for i in range(30):
    response = requests.get(url)
    print(f"Request {i+1}: {response.status_code}")
    if response.status_code == 429:
        print("Rate limit exceeded. Sleeping for a while...")
        time.sleep(10)  # Sleep for 10 seconds before sending more requests
```

### 3. Intégrer avec Docker Compose

Assurez-vous que votre fichier `nginx.conf` est correctement monté dans votre conteneur Nginx via Docker Compose. Voici un extrait de votre `docker-compose.yml` pour le service Nginx :

```yaml
  nginx:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - auth-service
      - product-service
      - order-service
      - db
      - api
      - front
      - redis
      - rabbitmq
```
