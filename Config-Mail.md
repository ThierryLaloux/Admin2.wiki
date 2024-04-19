# Récupération  des fichiers pour le container mail 
```
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
wget "${DMS_GITHUB_URL}/compose.yaml" 
wget "${DMS_GITHUB_URL}/mailserver.env"
```
**aller dans le fichier mailserver.env ajouter ceci**
```
   SSL_TYPE = letsencrypt
```
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/be66963d-0d71-4dda-bbc0-de86893d1a2f)

## certificats TLS  
nous avons utiliser les certificats générer pour le www.   
Nous avons effectuer un docker compose up pour démarrer le server mail
