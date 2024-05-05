Construction d'une image et spécification de la version associée. **web2:1.25**     
Créez un fichier Dockerfile puis ajoutez ceci 
```
FROM nginx:1.25.4

COPY ./index.html /usr/share/nginx/html/
```
pour renommer le vps de Thiery j'ai utiliser la commande suivante   ```sudo hostnamectl set-hostname thivps```