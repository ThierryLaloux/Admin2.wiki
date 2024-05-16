# contexte    

Nous avons rencontré un problème avec l'un de nos VPS lors de la réalisation du TP 8. Nous avons dû désactiver notre pare-feu pour pouvoir le faire rejoindre le swarm. Une fois cela fait, nous avons réactivé notre pare-feu sans exclure notre port de connexion. Une fois notre VPS récupéré, nous n'avions plus accès à notre service DNS : toutes les requêtes vers le DNS ne nous renvoyaient rien.  

 
## Collecte des symptômes    

Tout d'abord, nous avons effectué cette commande ```dig ns.l2-5.ephec-ti.be``` pour voir si notre zone fonctionnait, et nous avons eu ceci comme réponse.     
 
 ![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/97ab0bb3-1e2c-4dd4-a0e6-1565a1882c42)     
Nous avons également fait un  ```docker ps``` pour voir si notre conteneur tournait toujours.  
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/a4c4b922-3b59-4c39-bc5f-a8dbb16bbf76)  
Ensuite, nous avons regardé le statut de Bind9. 
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/7eea6862-8be3-4434-94be-612a28d45ea7)
qui nous confirme que le service est désactivé
        

## Description du problème    

Pour tester que tout fonctionne, nous avons effectué une commande DIG sur notre domaine. Voici la commande exacte utilisée :  
```dig mail.l2-5.ephec-ti.be```   
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/2fc4ce58-8326-4df7-9e53-f05d91f612c6)  
comme retour, nous nous attendions à ce que cette commande nous renvoie notre adresse IP. Dans ce cas, en retournant à la configuration de la zone DNS, nous avons réalisé que le problème venait du numéro Serial.  
avant nous avons ceci:  

## Proposition de solution

**Modification du numéro de série**   
 
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/f2ca0e6f-d1e1-4098-8639-77546b7424fb)   
Dans ce cas, après avoir apporté des modifications, voici ce que nous avons obtenu :  
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/d199f56e-3916-49f0-979a-3366fa6405ad)  

**Vérification**    
Après avoir effectué toutes ces modifications, nous avons de nouveau utilisé la commande dig pour vérifier, et voici le résultat que nous avons obtenu :  
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/2f5d1728-2df1-47ff-9100-369aedbcf14f)  
"Nous avons effectivement reçu une réponse du **dig** qui nous a renvoyé l'adresse IP attendue.

# II- Deuxième Analyse.  

Après avoir configuré et mis en place notre serveur de messagerie, nous avons effectué un essai d'envoi d'un e-mail avec l'outil Thunderbird. Le courrier a été envoyé avec succès, mais nous avons rencontré des problèmes lors de la réponse à cet e-mail.    
 
## Collecte des symptômes  
du nous avons essayer de regarder les logs su container mailserver pour voir si on aurai une reponse face à ce probleme 












 