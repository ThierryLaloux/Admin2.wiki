# Récupération  des fichiers pour le container mail 
```
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
wget "${DMS_GITHUB_URL}/compose.yaml" 
wget "${DMS_GITHUB_URL}/mailserver.env"
```
** aller dans le fichier mailserver.env ajouter ceci **  
```
   SSL_TYPE = letsencrypt
```