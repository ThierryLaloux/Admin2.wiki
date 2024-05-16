
| NOMS  |MATRICULE                            |
|-----|-------------------------------------|
| NOEL JUNIOR YANDO FOTSO  | HE202321    |
| Wilfried Zanmo           | HE202047    |
| Thierry Laloux           | HE202119    |

ojectifs:
- Publier une image Docker sur dockerHub
- Mise en place de Swarm
- DNS Round robin

# Introduction

Docker Swarm est un outil d'orchestration de conteneurs qui simplifie la gestion et le dimensionnement de l'infrastructure Docker. Il crée un groupe (cluster) d'hôtes Docker fonctionnant en mode Swarm pour assurer une haute disponibilité. Certains de ces hôtes, appelés "node", agissent en tant que "manager" pour gérer le Swarm/cluster, tandis que d'autres agissent uniquement en tant que "workers". Cette configuration offre une résilience accrue et permet l'application de mises à jour incrémentielles sans temps d'arrêt, ce qui est essentiel pour les environnements de production.

# 1. Publier une image Docker sur dockerHub
DockerHub est une plateforme en ligne où vous pouvez stocker, partager et gérer des conteneurs Docker. C'est comme une bibliothèque numérique pour les conteneurs, où vous pouvez trouver des conteneurs pré-construits prêts à être utilisés dans vos projets, ainsi que publier vos propres conteneurs pour les reutiliser ou que d'autres personnes puissent les utiliser.

##  1.1. Construire votre image docker  
nous avons procédé par étape: 
### 1.1.a. Écrire un Dockerfile :
C'est un fichier texte nommé "Dockerfile" qui contient les instructions pour construire votre image. Vous y spécifiez les dépendances, les commandes à exécuter, etc. il est très important de spécifier une image de base à partir de laquelle construire la vôtre (web2:1.25), puis ajoutez les étapes nécessaires pour configurer votre environnement.

```
FROM nginx:1.25.4

COPY ./index.html /usr/share/nginx/html/
```

### 1.1.b Construire l'image :
 Nous avons utilisé la commande ```docker build -t zawil/web:1.0 .``` . (Le point à la fin indique que le Dockerfile se trouve dans le répertoire actuel). Nous étion déjà connecté à notre compte dockerhub.

Docker a téléchargé et installé les dépendances nécessaires, puis a exécuté chaque instruction dans notre Dockerfile pour construire l'image.

Vérification : ```docker images```
    
Créez un fichier Dockerfile puis ajoutez ceci 

## 1.2. Publication de l'image sur dockerhub
nous avons effectué la Publication de notre image à l'aide de la commande suivante :
```docker push zawill/web:1.0```

Pour vérifier si l'opération a fonctionné, vous pouvez le vérifier **sur un autre VPS** en utilisant la commande suivante : 
```docker run -p 8080:80 zawil/web:1.0```

# 2. Mise en place de votre Swarm  
Avant de commencer à travailler sur swarm nous avon renommé nos vps pour que sur swarm il ait des nom plus potable. ```sudo hostnamectl set-hostname thivps```

ceci fait, nous avon initialisé  swarm: ```docker swarm init```
l’output de cette commande nous a fourni la commande et le token a utiliser pour inviter d'autres machine à rejoindre le swwarm que nous venions d'initialiser. ```docker swarm join --token SWMTKN-1-6772601e02ey6ijra6xnt712m4ltfrb4fx238tqscj1lwpbaul-4fgup5hdbmpoeyli84rklyin2 54.37.13.118:2377```
NB: le vps qui initialise le swarm est d'office master et seul les masters peuvent ajouter des configuration sur swarm.

### verification

```docker info (et regardez dans la section 'swarm')```  
Vous pouvez taper ```docker node ls``` pour lister les nodes
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/ac80ece9-14e3-4be0-ba24-b28980848b89)  


## Docker Service
Pour créer (ou modifier) un service, vous allez utiliser docker service.   
j'ai exécuté cette commande sur le vps manager ```docker service create --name web -p 8080:80 --replicas 2 votre_user/votre_image:version```   

## Résumé des commandes de gestion de swarm
- ```docker swarm``` pour créer (init) et rejoindre (join) le cluster  
- ```docker node``` pour gérer les nœuds constituant le cluster (promote/demote); lister les membre de la swarm (ls) 
- ```docker service``` pour gérer les services tournant sur votre cluster  
test : ```docker service create --name web -p 8080:80 --replicas 2 zawil/web:1.0```
- docker service ls : fournit le listing des services
- docker service --pretty inspect web

- une commande très intéressante est ```docker update``` pour eviter de supprimer le service (docker service rm ...) pour la moindre modofication
```docker service update --image=<votre_nouvelle_image> <votre_service>```

## DNS Round robin
Le round robin est une méthode de répartition de charge utilisée dans les systèmes informatiques pour distribuer le trafic entre plusieurs serveurs de manière équilibrée. Dans cette approche, plusieurs enregistrements de ressources (RR) de type A sont associés à un nom de domaine pleinement qualifié (FQDN), chacun avec une adresse IP différente. Lorsqu'un client effectue une requête vers ce FQDN, le serveur DNS répond en fournissant successivement différentes adresses IP dans un ordre cyclique. Ainsi, le trafic est distribué entre les différentes adresses IP, ce qui peut améliorer la disponibilité et la performance des services en répartissant la charge entre les serveurs.