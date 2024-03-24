# CONFIGURATION DU DNS  
***


# Construction d’une image pour votre serveur autoritaire  


# Délégation de la zone  

```
l2-5    IN    NS    ns.l2-5.ephec-ti.be. 
ns.l2-5 IN    A     54.37.12.148
```




Génération des clés et signature de la zone

dans le container créer un dossier dans ```etec/bind```  pour introduit votre fichier de zone 

![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/01661e89-52d2-4ff0-9fc2-6167c53d136e)

pour générer la clef utiliser cette commande ``` dnssec-dsfromkey <fichier de la clé privée> ```  
puis on obtient ceci.
```
l2-5.ephec-ti.be. IN DS 1062 13 2 05BBCA1C2AA869A4B0F5612CBAE04D5DCF75BE22D53F4EC544486A151C372B69 
```