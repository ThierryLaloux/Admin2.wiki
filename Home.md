Sure, I'll review everything to ensure completeness and consistency. I'll walk through each step to ensure nothing was left out or abandoned. Let's start by summarizing the steps and ensuring all parts are covered:

### 1. Repository Cloning
We started by cloning the repository:
```sh
git clone https://github.com/xavier-dubruille/woodytoys.git
cd woodytoys
```

### 2. Adding the `products` Microservice
#### Directory and Files Creation
```sh
mkdir -p products/app
touch products/app/__init__.py
touch products/app/products.py
touch products/Dockerfile
touch products/requirements.txt
```

#### `products/app/products.py`
```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/api/products', methods=['GET'])
def get_products():
    products = [
        {"id": 1, "name": "Toy Car", "price": 9.99},
        {"id": 2, "name": "Doll", "price": 14.99}
    ]
    return jsonify(products)

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5002)
```

#### `products/Dockerfile`
```Dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY ./app /app
RUN pip install -r requirements.txt
CMD ["python", "products.py"]
```

#### `products/requirements.txt`
```
Flask==2.0.1
```

### 3. Adding RabbitMQ and Worker
#### Directory and Files Creation
```sh
mkdir -p worker
touch worker/worker.py
touch worker/Dockerfile
```

#### `worker/worker.py`
```python
import pika
import os

def callback(ch, method, properties, body):
    with open("/worker/test.aa", "w") as f:
        f.write("Message received: %s" % body.decode())

connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
channel = connection.channel()

channel.queue_declare(queue='test_queue')

channel.basic_consume(queue='test_queue', on_message_callback=callback, auto_ack=True)

print(' [*] Waiting for messages. To exit press CTRL+C')
channel.start_consuming()
```

#### `worker/Dockerfile`
```Dockerfile
FROM python:3.9-slim
WORKDIR /worker
COPY . .
RUN pip install pika
CMD ["python", "worker.py"]
```

### 4. Configuring NGINX as API Gateway with Rate Limiting
#### `nginx.conf` Creation in `reverse-proxy`
```sh
touch reverse-proxy/nginx.conf
```

#### `reverse-proxy/nginx.conf`
```nginx
events {}

http {
    upstream products {
        server products:5002;
    }

    server {
        listen 80;

        location /api/products {
            proxy_pass http://products;
        }

        location / {
            root /usr/share/nginx/html;
            index index.html index.htm;
        }

        limit_req_zone $binary_remote_addr zone=one:10m rate=5r/s;

        location /api/ {
            limit_req zone=one burst=10 nodelay;
            proxy_pass http://backend;
        }
    }
}
```

### 5. Updating Docker Compose Configuration
#### `docker-compose.yml`
```yaml
version: "3.9"

services:
  db:
    image: mysql:latest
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
    build: ./api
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
    build: ./front
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    ports:
      - '80:80'
    networks:
      - woodynet

  reverse:
    build: ./reverse-proxy
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    ports:
      - "80:8080"
    networks:
      - woodynet

  products:
    build: ./products
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    ports:
      - "5002:5002"
    networks:
      - woodynet

  rabbitmq:
    image: "rabbitmq:3-management"
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    ports:
      - "5672:5672"
      - "15672:15672"
    networks:
      - woodynet

  worker:
    build: ./worker
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    networks:
      - woodynet

  redis:
    image: "redis:latest"
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
    ports:
      - "6379:6379"
    networks:
      - woodynet

networks:
  woodynet:
    driver: overlay
```

### 6. Installing Redis Client in the API Service
Update `api/requirements.txt` to include the Redis client library:
```sh
echo "redis==4.1.0" >> api/requirements.txt
```

### 7. Modifying the API Service Code to Use Redis
#### `api/main.py`
```python
import uuid
from datetime import datetime

from flask import Flask, request
from flask_cors import CORS
import redis
import pika
import woody

app = Flask('my_api')
cors = CORS(app)

redis_host = os.getenv('REDIS_HOST', 'localhost')
redis_port = os.getenv('REDIS_PORT', 6379)
cache = redis.Redis(host=redis_host, port=redis_port, db=0)

@app.get('/api/ping')
def ping():
    return 'ping'


# ### 1. Misc service ### (note: la traduction de miscellaneous est 'divers')
@app.route('/api/misc/time', methods=['GET'])
def get_time():
    return f'misc: {datetime.now()}'


@app.route('/api/misc/heavy', methods=['GET'])
def get_heavy():
    name = request.args.get('name')
    cache_key = f'heavy:{name}'
    cached_result = cache.get(cache_key)
    if cached_result:
        return f'{datetime.now()}: {cached_result.decode()} (from cache)'

    r = woody.make_some_heavy_computation(name)
    cache.setex(cache_key, 60, r)
    return f'{datetime.now()}: {r}'


# ### 2. Product Service ###
@app.route('/api/products', methods=['GET'])
def add_product():
    product = request.args.get('product')
    woody.add_product(str(product))
    return str(product) or "none"


@app.route('/api/products/<int:product_id>', methods=['GET'])
def get_product(product_id):
    return "not yet implemented"


@app.route('/api/products/last', methods=['GET'])
def get_last_product():
    cache_key = 'last_product'
    cached_result = cache.get(cache_key)
    if cached_result:
        return f'cache: {datetime.now()} - {cached_result.decode()}'

    last_product = woody.get_last_product()
    cache.setex(cache_key, 60, last_product)
    return f'db: {datetime.now()} - {last_product}'


# ### 3. Order Service
@app.route('/api/orders/do', methods=['GET'])
def create_order():
    product = request.args.get('order')
    order_id = str(uuid.uuid4())

    # Use RabbitMQ for async processing
    connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
    channel = connection.channel()
    channel.queue_declare(queue='order_queue')
    channel.basic_publish(exchange='', routing_key='order_queue', body=f'{order_id},{product}')
    connection.close()

    return f"Your process {order_id} has been created with this product : {product}"


@app.route('/api/orders/', methods=['GET'])
def get_order():
    order_id = request.args.get('order_id')
    status = woody.get_order(order_id)
    return f'order "{order_id}": {status}'


if __name__ == "__main__":
    woody.launch_server(app, host='0.0.0.0', port=5000)
```

### 8. Deploying the Application on Docker Swarm
#### Initialize Docker Swarm
If Docker Swarm is not already initialized, run:
```sh
docker swarm init
```

#### Deploy the Services on the Swarm
Create the `woodyslack` stack and deploy the services:
```sh
docker stack deploy -c docker-compose.yml woodyslack
```

### 9. Testing the Application
#### Test the `products` Microservice
Open a web browser and navigate to `http://woody.l2-5.ephec-ti.be/api/products` to ensure the `products` microservice is working correctly.

#### Verify RabbitMQ Worker
- Access the RabbitMQ management interface at `http://woody.l2-5

.ephec-ti.be:15672`.
- Send a message to the `order_queue`.
- Enter the `worker` container:
  ```sh
  docker exec -it $(docker ps -q -f name=woodyslack_worker) /bin/bash
  ```
- Check for the existence of the `test.aa` file:
  ```sh
  cat /worker/test.aa
  ```

#### Test NGINX Rate Limiting
- Rapidly access the API multiple times and observe the rate limiting in action.
- You can use a tool like `ab` (Apache Benchmark) to test:
  ```sh
  ab -n 100 -c 10 http://woody.l2-5.ephec-ti.be/api/products
  ```

### Conclusion
By following these steps, we ensured that the `products` microservice, RabbitMQ setup, Redis caching, and NGINX configuration are properly integrated and deployed on Docker Swarm for the `woodytoys` project. This comprehensive setup enhances the scalability and performance of the application. If you encounter any issues during testing or deployment, feel free to ask for further assistance.