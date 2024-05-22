```version: "3.9"

services:
  db:
    image: zawil/woody_database:latest
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    cap_add:
      - SYS_NICE
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'
    networks:
      - woodynet

  api:
    image: zawil/woody_api:latest
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    environment:
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    ports:
      - '5000:5000'
    networks:
      - woodynet

  front:
    image: zawil/woody_front:latest
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    ports:
      - '8081:80' # Changed to avoid conflict
    networks:
      - woodynet

  reverse:
    image: zawil/woody_rp:latest
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    ports:
      - '80:80'
    networks:
      - woodynet

  products:
    image: zawil/woody_products:latest
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    ports:
      - '5002:5002'
    networks:
      - woodynet

  rabbitmq:
    image: 'rabbitmq:3-management'
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    ports:
      - '5672:5672'
      - '15672:15672'
    networks:
      - woodynet

  worker:
    image: zawil/woody_worker:latest
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    networks:
      - woodynet

  redis:
    image: 'redis:latest'
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    ports:
      - '6379:6379'
    networks:
      - woodynet

networks:
  woodynet:
    driver: overlay
```