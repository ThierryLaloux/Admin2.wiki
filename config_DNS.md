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
une fois le container lancer on s'introduit en exécutant la commande suivante  ``` docker exec -it dns bash ```
puis une fois dedans on crée notre fichier je l'ai nommé ``` l2-5.zone``` et le contenue 
``` $TTL 86400
@   IN  SOA ns.ephec-ti.be. admin.ephec-ti.be. (
               2023112040 ; Serial
               3600       ; Refresh
               1800       ; Retry
               604800     ; Expire
               86400 )    ; Minimum TTL

; Name Servers
l2-5.ephec-ti.be.  IN  NS  ns.l2-5.ephec-ti.be.

; Machines
ns              IN  A   54.37.12.148
www             IN  A   54.37.12.148
mail            IN  A   192.173.12.1
```



# Délégation de la zone  

```
l2-5    IN    NS    ns.l2-5.ephec-ti.be. 
ns.l2-5 IN    A     54.37.12.148
```

puis dans le fichier ```named.conf``` on a ceci comme config 
```
options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;

};

zone "l2-5.ephec-ti.be." {
  type master;
  file "/etc/bind/l2-5/l2-5.zone";
  dnssec-policy default;
  inline-signing yes;
  allow-transfer {
    none;
  };
};
```


dans le container créer un dossier dans ```etec/bind```  pour introduit votre fichier de zone moi je l'ai nommé **l2-5** et **lui donné tous les droits**  

![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/01661e89-52d2-4ff0-9fc2-6167c53d136e)

## Génération des clés et signature de la zone  

dans le container sur  le fichier named.conf ajouter les lignes suivante au niveau de la zone 

```
  inline-signing yes;
  dnssec-policy default;

```
une fois les lignes insérer votre zone devrais être comme ceci : 
```
};

zone "l2-5.ephec-ti.be." {
  type master;
  file "/etc/bind/l2-5/l2-5.zone";
  dnssec-policy default;
  inline-signing yes;
  allow-transfer {
    none;
  };
};
```
pour générer la clef utiliser cette commande ``` dnssec-dsfromkey <fichier de la clé privée> ```  
puis on obtient ceci.
```
l2-5.ephec-ti.be. IN DS 1062 13 2 05BBCA1C2AA869A4B0F5612CBAE04D5DCF75BE22D53F4EC544486A151C372B69 
```


![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/c9ee15a6-3145-4302-854c-866519fe78c4)
