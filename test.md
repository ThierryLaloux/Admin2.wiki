```import redis

# Initialiser la connexion Redis
r = redis.Redis(host='redis', port=6379, db=0)

WAITING_TIME = 10


def do_woody_stuff_with_data(data:str) -> str:
    # Vérifier d'abord si les données sont dans le cache Redis
    cached_result = r.get(data)
    if cached_result:
        return cached_result.decode('utf-8')  # Retourner les données du ca$
    # Si les données ne sont pas dans le cache, effectuer le traitement
    sleep(WAITING_TIME)
    result = f"woody woody: {data}"

    # Enregistrer le résultat dans le cache pour une durée de 60 secondes
    r.setex(data, 60, result)

    return result


def run_server_with_woody_needs(app):
    app.run()```