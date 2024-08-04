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

#### Verification : 
```bash
docker images
```

## 1.2 Publication de l'image sur DockerHub
Pour publier l'image créer précédemment, on va utiliser la commande : 
```bash
docker push thivps/web:1.0
```

#### Observation : Pour vérifier si l'opération a fonctionné, vous pouvez le vérifier sur un autre VPS en utilisant la commande suivante :
```bash
docker run -p 8080:80 thivps/web:1.0
```
