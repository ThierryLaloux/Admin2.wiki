Voici la structure que nous vous proposons de suivre pour les rapports de troubleshooting :
# Collecte des symptômes  
Quels outils sont intéressants dans cette situation ? Pour chacun d'eux :    
• Nommez-le  
• Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres  
• Donnez un screenshot de l'output obtenu   
• Indiquez ce que vous déduisez de cet output   
Liste des outils : pinge traceroute, ip a, dig/nslookup, nmap, netstat, links, mutt, affichage de fichiers systèmes,
affichage de logs, ...  
# Description du problème   
• Où se trouve l'erreur?     
Quel est le lien entre les symptômes et cette erreur?   
# Proposition de solution   
• Que faire pour régler le problème?   
• Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver
que le bug est résolu en montrant l'output obtenu.      



# Collecte des symptômes    

Ici, il était demandé de définir un enregistrement de ressource de type MX  et de l'ajouter à notre zone DNS et également envoyer cette information au professeur afin qu'il puisse configurer le PTR  au niveau du fournisseur du VPS. De plus, nous devons nous assurer de la présence d'un enregistrement A pour la machine qui joue le rôle de serveur mail, qui figure ci-dessous.     
``` 
@               IN  MX  10  mail.l2-5.ephec-ti.be.     
mail            IN  A       54.37.12.148
 ```  
Une fois ajouté à notre zone DNS, il ressemblait à ceci :  
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/cfe4f4f1-07b6-4082-a9f6-d19d29dd10ec)   

# Description du problème    

Pour tester que tout fonctionne, nous avons effectué une commande DIG sur notre domaine. Voici la commande exacte utilisée :  
```dig mail.l2-5.ephec-ti.be```   
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/c7136ca0-c837-4b1b-ac6d-96041396557b)  
comme retour, nous nous attendions à ce que cette commande nous renvoie notre adresse IP. Dans ce cas, en retournant à la configuration de la zone DNS, nous avons réalisé que le problème venait du numéro Serial.  
avant nous avons ceci:  

# Proposition de solution

**Modification du numéro de série**   
 
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/f2ca0e6f-d1e1-4098-8639-77546b7424fb)   
Dans ce cas, après avoir apporté des modifications, voici ce que nous avons obtenu :  
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/d199f56e-3916-49f0-979a-3366fa6405ad)  

**Vérification**    
Après avoir effectué toutes ces modifications, nous avons de nouveau utilisé la commande dig pour vérifier, et voici le résultat que nous avons obtenu :  
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/2c792b0b-ffd2-4907-b781-8483cd96764a)   
"Nous avons effectivement reçu une réponse du **dig** qui nous a renvoyé l'adresse IP attendue.








 