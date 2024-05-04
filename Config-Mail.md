**le PTR du VPS**    
```
IP : 54.37.12.148
FQDN : mail.l2-5.ephec-ti.be.
```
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
Nous avons généré de nouveaux certificats dans le conteneur web en Bash, puis nous les avons transférés du côté du serveur de messagerie à l'aide de la commande Docker Copy.
```certbot --nginx -d mail.lx-y.ephec-ti.be.```   
```docker cp web:/home/zawill/mail/etc/letsencrypt/live```        
Nous avons effectuer un docker compose up pour démarrer le server mail  

### SPF  
Ajoutez cette ligne à votre fichier de zone. ```l2-5.ephec-ti.be. IN TXT "v=spf1 mx -all``` 

### DKIM   
Exécutez la commande suivante pour vous assurer que l'e-mail provient bien du serveur de domaine et n'a pas été modifié, puis récupérez le résultat et ajoutez le au fichier de zone.  ```docker exec -it mailserver(nom du container) setup config dkim```
On obtient quelque chose comme ceci.
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/d9c516ab-9c06-471d-ae18-ab8d9300b326)  

### DMARC
permet d’annoncer aux autres serveurs mail ce qu’il faut faire en cas de réception de mail "douteux"  

![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/2d2232db-5cd4-489b-920b-c138e6c4d8bd)  

Voici le contenu final du fichier de zone.      
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/b09755f0-a53c-4918-adc0-e9425242d623)


