# CONFIGURATION DU DNS
Pour commencer, nous exécutons les commandes suivantes :  

Ensuite, nous créons un utilisateur et lui donnons les droits pour pouvoir exécuter les différentes configurations plus tard.

### Création d'un dossier nommé config_dns
### Création des différents fichiers de configurations dans config_dns:

touch forward.ephec-ti.be  
      named.conf.local  
      named.conf.options  
      reverse.ephec-ti.be 
***
 
### Ajout des configurations dans les différents fichiers créés  

**dans le fichier forward.ephec-ti.be**
```
;
; BIND data file for local loopback interface
;
$TTL 20
@ IN SOA paulpjoby.com. root.paulpjoby.com. (
         2  ; Serial
         20 ; Refresh
         20 ; Retry
         20  ; Expire
         20 ) ; Negative Cache TTL
;
@ IN NS ephec-ti.be.
@ IN A 192.168.1.100
www IN A 192.168.1.100
```

**dans le fichier named.conf.local**  

**dans le fichier reverse.ephec-ti.be** 