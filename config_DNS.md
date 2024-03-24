# CONFIGURATION DU DNS  
***


# Construction d’une image pour votre serveur autoritaire  
```
docker run \
        -d \
        --name=dns \
        -p 53:53/udp \
        -p 53:53/tcp \
        --mount type=bind,source=/home/zawill/dns-config/named.conf,target=/etc/bind/named.conf \
        --mount type=bind,source=/home/zawill/dns-config/l2-5.zone,target=/etc/bind/l2-5.zone \
        internetsystemsconsortium/bind9:9.18
```  



# Délégation de la zone  

```
l2-5    IN    NS    ns.l2-5.ephec-ti.be. 
ns.l2-5 IN    A     54.37.12.148
```




Génération des clés et signature de la zone

dans le container créer un dossier dans ```etec/bind```  pour introduit votre fichier de zone moi je l'ai nommé **l2-56**  

![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/01661e89-52d2-4ff0-9fc2-6167c53d136e)

pour générer la clef utiliser cette commande ``` dnssec-dsfromkey <fichier de la clé privée> ```  
puis on obtient ceci.
```
l2-5.ephec-ti.be. IN DS 1062 13 2 05BBCA1C2AA869A4B0F5612CBAE04D5DCF75BE22D53F4EC544486A151C372B69 
```