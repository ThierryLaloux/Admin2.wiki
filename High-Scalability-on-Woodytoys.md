# Microservices 

nous allons utiliser la même image Docker pour plusieurs services, cela signifie que ces services partageront le même code et la même logique métier, mais ils peuvent être configurés différemment ou interagir avec des composants différents en fonction de leurs besoins spécifiques. cela se traduira par la réplication des services Flask. nous pourrions configurer deux instances pour se connecter à la base de données  et à reddis (qui fournirais les services necessitant la db) et une dernière instance qui ne se connectera qu'à reddis(pour les data statiques). 

nous avoons déjà une architecture de microservices en place avec trois services Flask distincts (l2-5_stack_api.1, l2-5_stack_front.1, et l2-5_stack_redis.1), chacun traitant des requêtes spécifiques et communiquant avec différents composants comme Redis et MySQL. Pour faire en sorte que Nginx redirige les requêtes vers le bon service en fonction de l'endpoint demandé nous allons utilier cette configuration:
