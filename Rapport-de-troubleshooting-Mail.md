# contexte    

Nous avons rencontré un problème avec l'un de nos VPS lors de la réalisation du TP 8. Nous avons dû désactiver notre pare-feu pour pouvoir le faire rejoindre le swarm. Une fois cela fait, nous avons réactivé notre pare-feu sans exclure notre port de connexion. Une fois notre VPS récupéré, nous n'avions plus accès à notre service DNS : toutes les requêtes vers le DNS ne nous renvoyaient rien.  

Nous avons rencontré des problèmes lors de l'ajout des enregistrements MX dans notre fichier config de pour la zone DNS.
 
## Collecte des symptômes    

Ici, il était demandé de définir un enregistrement de ressource de type MX  et de l'ajouter à notre zone DNS et également envoyer cette information au professeur afin qu'il puisse configurer le PTR  au niveau du fournisseur du VPS. De plus, nous devons nous assurer de la présence d'un enregistrement A pour la machine qui joue le rôle de serveur mail, qui figure ci-dessous.     
``` 
@               IN  MX  10  mail.l2-5.ephec-ti.be.     
mail            IN  A       54.37.12.148
 ```  
Une fois ajouté à notre zone DNS, il ressemblait à ceci :  
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/cfe4f4f1-07b6-4082-a9f6-d19d29dd10ec)   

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












 