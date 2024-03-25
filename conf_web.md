# config web
***

# Réalisation d'un TP : Configuration d'un serveur web avec Nginx

## 1. Configuration de base d’un serveur web

### 1.1. Site web statique

- **Lancement d'un container Nginx :**  
  - Utilisation de l'image Nginx depuis Docker Hub.
  - Commande : `docker run -d -p 80:80 --name web-con nginx`
  - *Commentaire : Assurez-vous d'avoir téléchargé l'image Nginx (et d'^tre connecter à docker hub)à l'aide de `docker pull nginx` avant de lancer le container.*

- **Vérification de l'accès au site web :**  
  - Vérifiez l'accès en utilisant le FQDN www.l2-5.ephec-ti.be et [blog.l2-5.ephec-ti.be](http://blog.l2-5.ephec-ti.be/) dans votre navigateur.

- **Personnalisation de la configuration Nginx avec Dockerfile :**  
  - Création d'un Dockerfile personnalisé pour configurer Nginx.
    - Nom du fichier : Dockerfile
    - Contenu :
      ```
      # Utiliser l'image Nginx comme base
      FROM nginx
      
      # Copier le fichier de configuration personnalisé dans le conteneur
      COPY nginx.conf /etc/nginx/nginx.conf
      
      # Créer un volume pour les fichiers HTML
      VOLUME /var/www/html/www
      
      # Définir une page d'accueil personnalisée
      COPY index.html /var/www/html/www/
      
      # Exposer le port 80
      EXPOSE 80
      ```
  - Configuration du fichier nginx.conf pour définir le site web et la page d'accueil.
    - Nom du fichier : nginx.conf 
    - Contenu :
      ```
      events {
      }
      
      http {
          server {
              listen          80;
              server_name     www.l2-5.ephec-ti.be;
              index           index.html;
              root            /var/www/html/www/;
          }
      }
      ```
  - Création de la page d'accueil index.html.
    - Nom du fichier : index.html 
    - Contenu :
      ```
	l2-5
      ```

### 1.2. Virtual Hosting

- **Utilisation du principe du Virtual Hosting :**  
  - Configuration de plusieurs sites web sur un seul container Nginx.
  - Mise à jour de la zone DNS pour pointer le nom DNS du virtual host vers la bonne IP.

- **Configuration d'un second virtual host (blog) :**  
  - Ajout d'un nouveau bloc server dans le fichier de configuration nginx.conf.
    - Contenu ajouté dans nginx.conf :
      ```
      server {
          listen          80;
          server_name     blog.l2-5.ephec-ti.be; # Nom DNS du virtual host de blog
          index           blog.html;
          root            /var/www/html/blog/;
      }
      ```

### 1.3. Logging

- **Définition d'un nouveau format de log :**  
  - Utilisation de la directive log_format pour définir un format personnalisé.
    - Contenu ajouté dans nginx.conf :
      ```
      log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status '
                      '"$request" $body_bytes_sent';
      ```

  - Configuration de l'access_log pour utiliser le nouveau format.
    - Contenu ajouté dans nginx.conf :
      ```
      access_log /dev/stdout log_per_virtualhost;
      ```

- **Vérification des logs :**  
  - Utilisation de la commande `docker logs -f web` pour afficher les logs en temps réel.
    - *Commentaire : Assurez-vous que des requêtes sont effectuées vers votre serveur Nginx pour voir les logs en action.*


