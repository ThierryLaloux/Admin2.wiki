ojectifs:
- Publier une image Docker sur dockerHub
- Mise en place de Swarm
- DNS Round robin

# Introduction

Docker Swarm est un outil d'orchestration de conteneurs qui simplifie la gestion et le dimensionnement de l'infrastructure Docker. Il crée un groupe (cluster) d'hôtes Docker fonctionnant en mode Swarm pour assurer une haute disponibilité. Certains de ces hôtes, appelés "node", agissent en tant que "manager" pour gérer le Swarm/cluster, tandis que d'autres agissent uniquement en tant que "workers". Cette configuration offre une résilience accrue et permet l'application de mises à jour incrémentielles sans temps d'arrêt, ce qui est essentiel pour les environnements de production.


##  Construire votre image docker  

Construction d'une image et spécification de la version associée. **web2:1.25**     
Créez un fichier Dockerfile puis ajoutez ceci 
```
FROM nginx:1.25.4

COPY ./index.html /usr/share/nginx/html/
```
Ensuite, nous avons effectué la construction de notre image à l'aide de la commande suivante :
 ```docker build -t votre_user_sur_docker_hub/image_name:version .```

pour renommer le vps de Thiery j'ai utiliser la commande suivante   ```sudo hostnamectl set-hostname thivps```

## Publication de votre Image Docker  
Après vous être connecté à votre compte Docker Hub sur votre VPS, Il faudra pousser votre image sur Docker Hub avec la commande suivante :  
```docker push votre_user_sur_docker_hub/image_name:version```   
Pour vérifier si l'opération a fonctionné, vous pouvez le vérifier **sur un autre VPS** en utilisant la commande suivante : 
```docker run -p 8080:80 user/image:version``` 

##  Mise en place de votre Swarm  

```docker swarm init``` Pour initialiser un Swarm  
Puis sur l'un de vos VPS, choisissez de taper la commande suivante, et ce VPS sera considéré comme manager. Je l'ai exécuté sur celui de Thierry.
```docker swarm join <token>```
Et j'ai reçu le jeton suivant que j'ai exécuté sur l'autre VPS.
```docker swarm join --token SWMTKN-1-6772601e02ey6ijra6xnt712m4ltfrb4fx238tqscj1lwpbaul-4fgup5hdbmpoeyli84rklyin2 54.37.13.118:2377```  
Pour voir si votre docker host fait bien partie d’un Docker Swarm, vous pouvez taper ceci. ```docker info (et regardez dans la section 'swarm')```  
Vous pouvez taper ```docker node ls``` pour lister les nodes
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/ac80ece9-14e3-4be0-ba24-b28980848b89)  

## Docker Service
Pour créer (ou modifier) un service, vous allez utiliser docker service.   
j'ai exécuté cette commande sur le vps manager ```docker service create --name web -p 8080:80 --replicas 2 votre_user/votre_image:version```   

## Résumé des commandes
```docker swarm``` pour créer et rejoindre le cluster  
```docker node``` pour gérer les nœuds constituant le cluster  
```docker service``` pour gérer les services tournant sur votre cluster  

## DNS Round robin