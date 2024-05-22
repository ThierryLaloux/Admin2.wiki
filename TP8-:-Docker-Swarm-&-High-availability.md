
# Rapport de TP : Docker Swarm et Haute Disponibilité

## Groupe
| NOMS                      | MATRICULE |
|---------------------------|-----------|
| NOEL JUNIOR YANDO FOTSO   | HE202321  |
| Wilfried Zanmo            | HE202047  |
| Thierry Laloux            | HE202119  |

## Objectifs
- Publier une image Docker sur DockerHub
- Mise en place de Swarm
- DNS Round Robin

# Introduction

Docker Swarm est un outil d'orchestration de conteneurs qui simplifie la gestion et le dimensionnement de l'infrastructure Docker. Il crée un groupe (cluster) d'hôtes Docker fonctionnant en mode Swarm pour assurer une haute disponibilité. Certains de ces hôtes, appelés "nodes", agissent en tant que "managers" pour gérer le Swarm/cluster, tandis que d'autres agissent uniquement en tant que "workers". Cette configuration offre une résilience accrue et permet l'application de mises à jour incrémentielles sans temps d'arrêt, ce qui est essentiel pour les environnements de production.

# 1. Publier une image Docker sur DockerHub
DockerHub est une plateforme en ligne où vous pouvez stocker, partager et gérer des conteneurs Docker. C'est comme une bibliothèque numérique pour les conteneurs, où vous pouvez trouver des conteneurs pré-construits prêts à être utilisés dans vos projets, ainsi que publier vos propres conteneurs pour les réutiliser ou pour que d'autres personnes puissent les utiliser.

## 1.1. Construire votre image Docker
Nous avons procédé par étapes :

### 1.1.a. Écrire un Dockerfile
C'est un fichier texte nommé "Dockerfile" qui contient les instructions pour construire votre image. Vous y spécifiez les dépendances, les commandes à exécuter, etc. Il est très important de spécifier une image de base à partir de laquelle construire la vôtre, puis ajouter les étapes nécessaires pour configurer votre environnement.

```dockerfile
FROM nginx:1.25.4
COPY ./index.html /usr/share/nginx/html/
```

### 1.1.b. Construire l'image
Nous avons utilisé la commande :

```bash
docker build -t zawil/web:1.0 .
```
Le point à la fin indique que le Dockerfile se trouve dans le répertoire actuel. Nous étions déjà connectés à notre compte DockerHub.

Docker a téléchargé et installé les dépendances nécessaires, puis a exécuté chaque instruction dans notre Dockerfile pour construire l'image.

**Vérification :**

```bash
docker images
```

## 1.2. Publication de l'image sur DockerHub
Nous avons effectué la publication de notre image à l'aide de la commande suivante :

```bash
docker push zawil/web:1.0
```

**Observation :** Pour vérifier si l'opération a fonctionné, vous pouvez le vérifier sur un autre VPS en utilisant la commande suivante :

```bash
docker run -p 8080:80 zawil/web:1.0
```

# 2. Mise en place de votre Swarm

Avant de commencer à travailler sur Swarm, nous avons renommé nos VPS pour qu'ils aient des noms plus parlants sur Swarm.

```bash
sudo hostnamectl set-hostname thivps
```

## 2.1. Initialiser Swarm
Nous avons initialisé Swarm avec :

```bash
docker swarm init
```

L’output de cette commande nous a fourni la commande et le token à utiliser pour inviter d'autres machines à rejoindre le Swarm que nous venions d'initialiser :

```bash
docker swarm join --token SWMTKN-1-6772601e02ey6ijra6xnt712m4ltfrb4fx238tqscj1lwpbaul-4fgup5hdbmpoeyli84rklyin2 54.37.13.118:2377
```

**Observation :** Le VPS qui initialise le Swarm est d'office master et seuls les masters peuvent ajouter des configurations sur Swarm.

### Vérification

```bash
docker info
```

**Observation :** Regardez dans la section 'Swarm'. Vous pouvez aussi taper :

```bash
docker node ls
```

Pour lister les nodes.

![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/ac80ece9-14e3-4be0-ba24-b28980848b89)

## 2.2. Docker Service
Pour créer (ou modifier) un service, vous allez utiliser `docker service`. J'ai exécuté cette commande sur le VPS manager :

```bash
docker service create --name web -p 8080:80 --replicas 2 zawil/web:1.0
```

**Observation :** Cette commande crée un service nommé "web" avec 2 réplicas. Les réplicas assurent la haute disponibilité.

**Vérification :**

```bash
docker service ls
```

```bash
docker service --pretty inspect web
```

Une commande très intéressante est `docker update` pour éviter de supprimer le service (`docker service rm ...`) pour la moindre modification.

```bash
docker service update --image=<votre_nouvelle_image> <votre_service>
```

# 3. DNS Round Robin
Le round robin est une méthode de répartition de charge utilisée dans les systèmes informatiques pour distribuer le trafic entre plusieurs serveurs de manière équilibrée. Dans cette approche, plusieurs enregistrements de ressources (RR) de type A sont associés à un nom de domaine pleinement qualifié (FQDN), chacun avec une adresse IP différente. Lorsqu'un client effectue une requête vers ce FQDN, le serveur DNS répond en fournissant successivement différentes adresses IP dans un ordre cyclique. Ainsi, le trafic est distribué entre les différentes adresses IP, ce qui peut améliorer la disponibilité et la performance des services en répartissant la charge entre les serveurs.