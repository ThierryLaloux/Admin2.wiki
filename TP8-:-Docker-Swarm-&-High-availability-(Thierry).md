# Rapport de TP : Docker Swarm et Haute Disponibilité fait par Thierry (seconde session)

## Groupe 
| NOMS                      | MATRICULE |
|---------------------------|-----------|
| NOEL JUNIOR YANDO FOTSO   | HE202321  |
| Wilfried Zanmo            | HE202047  |
| Thierry Laloux            | HE202119  |

## Objectif 
- Deployer une image Docker sur le DockerHub
- Initialiser le Docker Swarm
- Exécuter et mettre à jour un service sur votre cluster

# Introduction 
Maintenant que l'on possède un environnement complet et sécurisé, il est maintenant le temps de le rendre plus robustes au pannes

Dans ce TP, on va s'attarder sur la partie Web. Pour simplifier, dans ce TP, on ne va pas toucher l'infrastructure existant et on va déployer un serveur web indépendant, sur un autre port (8080) afin de ne pas perturber l'infrastructure existante

Docker Swarm est un outil d’orchestration de conteneurs qui facilite la gestion et la mise à l’échelle de l’infrastructure Docker existante. Il permet une haute disponibilité en utilisant un groupe (cluster) d’hôtes Docker fonctionnant en mode Swarm. Certains de ces hosts (‘node’) vont agir en tant que ‘manager’ (pour gérer le Swarm/cluster) et d’autres vont uniquement agir en tant que ‘workers’. Cette configuration assure une résilience accrue et la possibilité d’appliquer des mises à jour incrémentielles sans temps d’arrêt, ce qui est essentiel pour les environnements de production.

# 1. Publier une image Docker sur DockerHub
DockerHub est une plateforme en ligne, où on peut stocker, partager et gérer des conteneur Docker. C'est comme une bibliothèque numérique pour les conteneurs, où on peut trouver des conteneurs pré-construits prêts à être utilisés dans vos projets, ainsi que publier vos propres conteneurs pour les réutiliser ou pour que d'autres personnes puissent les utiliser.

## 1.1 Construire votre image docker
Pour cette partie nous allons procéder par étapes :

### 1.1.a. Creation du Dockerfile
Un "Dockerfile" est un fichier texte qui contient les instructions pour construire une image. On y spécifie les dépendances, les commandes à exécuter, etc. Il est très important de spécifier une image de base à partir de laquelle construire la votre, puis ajouter les étapes nécessaires pour configurer l'environnement.

```Dockerfile
FROM nginx:1.25.4
COPY ./index.html /usr/share/nginx/html/
``` 

### 1.1.b. Construire l'image
On va utiliser la commande :
```bash
docker build -t thivps/web:1.0 .
```
Le point à la fin indique que le Dockerfile se trouve dans le répertoire actuel. J'étais déjà connectés à mon compte DockerHub.

Docker a téléchargé et installé les dépendances nécessaires, puis a exécuté chaque instruction dans notre Dockerfile pour construire l'image.

**Verification :** 
```bash
docker images
```

## 1.2 Publication de l'image sur DockerHub
Pour publier l'image créer précédemment, on va utiliser la commande : 
```bash
docker push thivps/web:1.0
```

**Observation :** Pour vérifier si l'opération a fonctionné, vous pouvez le vérifier sur un autre VPS en utilisant la commande suivante :
```bash
docker run -p 8080:80 thivps/web:1.0
```

# 2. Mise en place de votre Swarm
Avant de commencer à travailler sur Swarm, on a renommé nos VPS pour qu'ils aient des noms plus parlants sur Swarm.
```bash
sudo hostnamectl set-hostname thivps
```

## 2.1. Initialiser Swarm
Nous avons initialiser Swarm avec : 
```bash
docker swarm init
```

L’output de cette commande nous a fourni la commande et le token à utiliser pour inviter d'autres machines à rejoindre le Swarm que nous venions d'initialiser :
```bash
docker swarm join --token SWMTKN-1-6772601e02ey6ijra6xnt712m4ltfrb4fx238tqscj1lwpbaul-4fgup5hdbmpoeyli84rklyin2 54.37.13.118:2377
```
**Observation :** Le VPS qui initialise le Swarm est d'office master et seuls les masters peuvent ajouter des configurations sur Swarm.

### Verification
```bash
docker info
``` 
**Observation :** Regardez dans la section 'Swarm'.

## 2.2 Gestions des Nodes 
Dans Swarm, il y a différents node : le node *worker* et le node *manager*. Seul les nodes *manager* peuvent gérer et configurer les choses concernant le Swarm.

Pour lister les nodes utilisant Swarm : 
```bash
docker node ls
```
**Observation :**
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/ac80ece9-14e3-4be0-ba24-b28980848b89)

## 2.3. Docker Service
Pour créer (ou modifier) un service, vous allez utiliser `docker service`. J'ai exécuté cette commande sur le VPS manager :
```bash
docker service create --name web -p 8080:80 --replicas 2 thivps/web:1.0
```
**Observation :** Cette commande crée un service nommé "web" avec 2 réplicas. Les réplicas assurent la haute disponibilité.

**Vérification :**
```bash
docker service ls
```
```bash
docker service --pretty inspect web
```
```bash
docker ps
```
Une commande très intéressante est `docker update` pour éviter de supprimer le service (`docker service rm ...`) pour la moindre modification.
```bash
docker service update --image=<votre_nouvelle_image> <votre_service>
```

# 3. DNS Round Robin
Le round robin est une méthode de répartition de charge utilisée dans les systèmes informatiques pour distribuer le trafic entre plusieurs serveurs de manière équilibrée. Dans cette approche, plusieurs enregistrements de ressources (RR) de type A sont associés à un nom de domaine pleinement qualifié (FQDN), chacun avec une adresse IP différente. Lorsqu'un client effectue une requête vers ce FQDN, le serveur DNS répond en fournissant successivement différentes adresses IP dans un ordre cyclique. Ainsi, le trafic est distribué entre les différentes adresses IP, ce qui peut améliorer la disponibilité et la performance des services en répartissant la charge entre les serveurs.