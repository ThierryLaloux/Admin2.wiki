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

 créer une application Flask séparée.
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

 Dockerfile pour chaque service:

```# Dockerfile for auth-service
FROM python:3.8-slim

WORKDIR /app

COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "auth_service.py"]
```

nouveau docker-compose.yml 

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


### Exemple de configuration Nginx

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

Dans le cadre de ce TP, nous avons utilisé RabbitMQ pour permettre une communication asynchrone entre les microservices. RabbitMQ est un service de messagerie basé sur des files d’attente où des services peuvent envoyer et recevoir des messages.

### Avantages de RabbitMQ
- **Décloupler les services** : Les microservices deviennent plus indépendants.
- **Résilience accrue** : L'application peut continuer à fonctionner même si un service est hors service.
- **Gestion des pics de demande** : Les pics remplissent juste la file d’attente sans 'noyer' le système.
- **Scalabilité indépendante** : Un service peut remplir la file d'attente, et plusieurs autres peuvent traiter les messages.

### Exemple d'utilisation de RabbitMQ en Python

```python
import pika

# Connexion à RabbitMQ
connection = pika.BlockingConnection(pika.ConnectionParameters('localhost'))
channel = connection.channel()

# Déclaration de la file d'attente
channel.queue_declare(queue='hello')

# Envoi d'un message
channel.basic_publish(exchange='', routing_key='hello', body='Hello World!')
print(" [x] Sent 'Hello World!'")

# Fermeture de la connexion
connection.close()
```

## Identification des Points d'Intégration

Nous avons identifié des points dans le code où l'utilisation de RabbitMQ pourrait améliorer la scalabilité. Par exemple, la gestion des commandes des utilisateurs peut être asynchrone, permettant une meilleure gestion des pics de demandes.

# 3. API Gateway

## Protection de l'API

Une API Gateway bien conçue est essentielle pour atteindre une haute scalabilité. Nous avons utilisé Nginx pour implémenter plusieurs aspects importants, tels que HTTPS et les redirections en fonction des URL.

### Limitation des Requêtes

Pour protéger l'API contre une utilisation abusive, nous avons implémenté une limitation du nombre de requêtes par minute.

```nginx
http {
    ...
    limit_req_zone $binary_remote_addr zone=one:10m rate=1r/s;

    server {
        ...
        location /api/ {
            limit_req zone=one burst=5 nodelay;
            proxy_pass http://api_backend;
        }
    }
}
```

### Test de la Limitation

Nous avons testé la limitation en envoyant plusieurs requêtes simultanées à l'API et observé que Nginx bloque les requêtes dépassant la limite configurée.

# Conclusion

En suivant ces étapes, nous avons divisé l'application Woodytoys en microservices, mis en place un message broker avec RabbitMQ pour la communication asynchrone, et protégé l'API contre une utilisation abusive. Ces améliorations permettent à l'application d'être plus scalable, résiliente et performante.