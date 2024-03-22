# CONFIGURATION DU DNS
***

## preparation  
Pour commencer, nous exécutons les commandes suivantes :    
apt install bind  
apt install nano  
s'assurer que tu es loger sur docker hub    


Ensuite, nous créons un utilisateur et nous lui donnons les droits pour pouvoir exécuter les différentes configurations plus tard. ``` sudo s```

### Création d'un dossier nommé config_dns  
juste pour mettre les different fichiers de configurations  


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
@ IN SOA l2-5.ephec-ti.be. root.l2-5.ephec-ti.be. (
         2  ; Serial
         20 ; Refresh
         20 ; Retry
         20  ; Expire
         20 ) ; Negative Cache TTL
;
@ IN NS l2-5.ephec-ti.be.
@ IN A 192.168.1.100
www IN A 192.168.1.100
```

**dans le fichier named.conf.local** 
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
  file "/etc/bind/forward.ephec-ti.be";
  allow-transfer {
    none;
  };
};

zone "1.168.192.in-addr-arpa" {
  type master;
  file "/etc/bind/reverse.ephec-ti.be";
};
``` 
**dans le fichier reverse.ephec-ti.be** 
```
;
; BIND reverse data file for local loopback interface
;
$TTL 20
@ IN SOA l2-5.ephec-ti.be. root.l2-5.ephec-ti.be (
         1  ; Serial
        20  ; Refresh
        20  ; Retry
        20  ; Expire
        20 ) ; Negative Cache TTL
;
@ IN NS  l2-5.ephec-ti.be.
100 IN PTR l2-5.ephec-ti.be.
```  

## test du container 

``` 
  docker run \
		-d \
        --name=dns \
        -p 53:53/udp \
        -p 53:53/tcp \
        internetsystemsconsortium/bind9:9.18
```  

### creation d' un dossier nomme dns-config pour SOA  
touch  l2-5.zone  
       named.conf  
### contenue des fichiers

**l2-5.zone**
```
$TTL 86400
@   IN  SOA soa.l2-5.ephec-ti.be. admin.l2-5.ephec-ti.be. (
               2023112001 ; Serial
               3600       ; Refresh
               1800       ; Retry
               604800     ; Expire
               86400 )    ; Minimum TTL

; Name Servers
l2-5.ephec-ti.be.  IN  NS  soa.l2-5.ephec-ti.be.

; Machines
soa             IN  A   192.168.0.2
resolv          IN  A   192.168.0.1
dhcp            IN  A   192.168.0.3

```  
**named.conf**  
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
  file "/etc/bind/l2-5.zone";
  allow-transfer {
    none;
  };
}; 
```

mettre la commande suivant pour tester  le container 
```
sudo docker run --name bind9-dns-server  -it -v /home/zawill/config_dns/forward.ephec-ti.be:/etc/bind/forward.ephec-ti.be -v /home/zawill/config_dns/reverse.ephec-ti.be:/etc/bind/reverse.ephec-ti.be -v /home/zawill/config_dns/named.conf.local:/etc/bind/named.conf.local internetsystemsconsortium/bind9:9.18 bash

```
faire un docker start pour lancer le container : ``` docker start n°_ id ```  
### pour executer le container  :    
 ``` docker -it n°_id bash ``` 
aller dans etec/bind/named.conf et ajouter ceci 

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
  file "/etc/bind/l2-5.zone";
  allow-transfer {
    none;
  };
};
```
  

pour avoir son address ``` ip a```


