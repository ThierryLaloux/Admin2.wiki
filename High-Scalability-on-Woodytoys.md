# Microservices 

nous allons utiliser la même image Docker pour plusieurs services, cela signifie que ces services partageront le même code et la même logique métier, mais ils peuvent être configurés différemment ou interagir avec des composants différents en fonction de leurs besoins spécifiques. cela se traduira par la réplication des services Flask. nous pourrions configurer deux instances pour se connecter à la base de données  et à reddis (qui fournirais les services necessitant la db) et une dernière instance qui ne se connectera qu'à reddis(pour les data statiques). 

dans un premier temps, nous allons juste utiliser la même image docker pour les différents services.
ngnix.conf de notre reverse proxy : 

server {
    listen 80;
    server_name example.com;

    # Redirection des requêtes /api/* vers le service API
    location /api/ {
        proxy_pass http://api:80/;
    }

    # Redirection des requêtes / vers le service front
    location / {
        proxy_pass http://front:80/;
    }
}
```
```
