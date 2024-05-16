# contexte    

Nous avons rencontré un problème avec l'un de nos VPS lors de la réalisation du TP 8. Nous avons dû désactiver notre pare-feu pour pouvoir le faire rejoindre le swarm. Une fois cela fait, nous avons réactivé notre pare-feu sans exclure notre port de connexion. Une fois notre VPS récupéré, nous n'avions plus accès à notre service DNS : toutes les requêtes vers le DNS ne nous renvoyaient rien.  

 
## Collecte des symptômes    

Tout d'abord, nous avons effectué cette commande ```dig ns.l2-5.ephec-ti.be``` pour voir si notre zone fonctionnait, et nous avons eu ceci comme réponse.     
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/97ab0bb3-1e2c-4dd4-a0e6-1565a1882c42)     
Nous avons également fait un  ```docker ps``` pour voir si notre conteneur tournait toujours.
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/e6db74db-4d96-42b5-977f-1a5fb698439e)    
Ensuite, nous avons regardé le statut de Bind9. 
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/7eea6862-8be3-4434-94be-612a28d45ea7)
qui nous confirme que le service est désactivé

## Description du problème    

Nous avons donc conclu que notre problème est dû à l'absence de Bind9, puisqu'il est à l'origine de la résolution des noms de domaine. BIND9 répond aux requêtes DNS en traduisant les noms de domaine en adresses IP et en fournissant des enregistrements DNS associés, tels que les enregistrements MX (Mail Exchange) pour le routage des e-mails, et les enregistrements NS (Name Server) pour la délégation de domaine. Nous nous sommes donc penchés sur la résolution de ce problème.   


## Proposition de solution
Nous avons lancé Bind9 mais nous avons rencontré un conflit avec les ports, car Bind9 utilise le port UDP 53 pour fonctionner. Nous avons donc effectué une vérification des ports.
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/03dc38ac-b9c4-4856-97ae-9ab6179fb543) 
On se rend compte que le port 53 est déjà occupé par un autre service, qui est notre DNS. Par conséquent, nous avons jugé approprié de changer le numéro de port de Bind9.  
Donc, nous sommes allés dans le fichier de configuration named.conf et avons ajouté une option pour charger le port d'écoute par défaut de Bind9, auquel nous avons attribué un nouveau port.   
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/c3487c62-fe27-475a-a32f-b69235cae4f4)


**Vérification**    
Après avoir effectué toutes ces modifications, nous avons de nouveau utilisé la commande dig pour vérifier, et voici le résultat que nous avons obtenu :  
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/2f5d1728-2df1-47ff-9100-369aedbcf14f)  
"Nous avons effectivement reçu une réponse du **dig** qui nous a renvoyé l'adresse IP attendue.













 