# Rapport de Troubleshooting

## Contexte

Nous avons rencontré un problème avec l'un de nos VPS lors de la réalisation du TP 8. Nous avons dû désactiver notre pare-feu pour pouvoir le faire rejoindre le swarm. Une fois cela fait, nous avons réactivé notre pare-feu sans exclure notre port de connexion. Une fois notre VPS récupéré, nous n'avions plus accès à notre service DNS : toutes les requêtes vers le DNS ne nous renvoyaient rien.

## Collecte des Symptômes

### Commande `dig`
Nous avons effectué cette commande pour vérifier si notre zone fonctionnait :

```bash
dig ns.l2-5.ephec-ti.be
```

**Résultat :**
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/97ab0bb3-1e2c-4dd4-a0e6-1565a1882c42)

### Commande `docker ps`
Nous avons vérifié si notre conteneur DNS tournait toujours :

```bash
docker ps
```

**Résultat :**
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/e6db74db-4d96-42b5-977f-1a5fb698439e)

### Statut de Bind9
Nous avons regardé le statut de Bind9 pour vérifier son état :

```bash
sudo systemctl status bind9
```

**Résultat :**
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/7eea6862-8be3-4434-94be-612a28d45ea7)
Le service Bind9 est désactivé.

## Description du Problème

Le problème semble être dû à l'absence de Bind9, qui est essentiel pour la résolution des noms de domaine. Bind9 répond aux requêtes DNS en traduisant les noms de domaine en adresses IP et en fournissant des enregistrements DNS associés, tels que les enregistrements MX (Mail Exchange) pour le routage des e-mails, et les enregistrements NS (Name Server) pour la délégation de domaine. 

## Proposition de Solution

### Relance de Bind9

Nous avons essayé de relancer Bind9 mais nous avons rencontré un conflit de ports. Bind9 utilise le port UDP 53 pour fonctionner. Nous avons donc vérifié les ports utilisés :

```bash
sudo netstat -tulnp | grep :53
```

**Résultat :**
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/03dc38ac-b9c4-4856-97ae-9ab6179fb543)
Le port 53 est déjà occupé par un autre service, qui est notre DNS.

### Changement du Port de Bind9

Pour résoudre le conflit, nous avons modifié le fichier de configuration `named.conf` de Bind9 pour changer le port d'écoute par défaut.

#### Modification du fichier de configuration

Nous avons ajouté une option pour définir un nouveau port d'écoute :

```bash
options {
    listen-on port 5353 { any; };
    ...
}
```

**Fichier de configuration mis à jour :**
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/c3487c62-fe27-475a-a32f-b69235cae4f4)

### Redémarrage de Bind9

Après avoir modifié le fichier de configuration, nous avons redémarré Bind9 :

```bash
sudo systemctl restart bind9
```

## Vérification

Après avoir effectué les modifications, nous avons vérifié le fonctionnement de Bind9 avec la commande `dig` :

```bash
dig @localhost -p 5353 ns.l2-5.ephec-ti.be
```

**Résultat :**
![image](https://github.com/ThierryLaloux/Admin2/assets/104717728/2f5d1728-2df1-47ff-9100-369aedbcf14f)
Nous avons effectivement reçu une réponse de **dig** qui nous a renvoyé l'adresse IP attendue.

## Conclusion

En modifiant le port d'écoute de Bind9 et en redémarrant le service, nous avons résolu le conflit de port et restauré le fonctionnement de notre service DNS. La commande `dig` a confirmé que le service DNS répondait correctement aux requêtes, assurant ainsi la résolution des noms de domaine comme attendu.