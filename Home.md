Great! Let's review the current directory structure and ensure that all necessary files and configurations are correctly set up. Based on your directory structure, it looks like everything is in place. I will summarize and confirm the relevant files and configurations, making sure they are consistent with our discussion.

### Directory Structure and Files

#### 1. Repository Structure
```
woodytoys/
├── libs
│   └── woody_business
│       ├── main.py
│       └── setup.py
├── README.md
└── services
    ├── api
    │   ├── Dockerfile
    │   ├── main.py
    │   ├── requirements.txt
    │   └── woody.py
    ├── build_push.sh
    ├── database
    │   ├── custom.cnf
    │   ├── Dockerfile
    │   └── sql-scripts
    │       └── init.sql
    ├── docker-compose.yml
    ├── front
    │   ├── 5mo.jpg
    │   ├── Dockerfile
    │   └── index.html
    ├── products
    │   ├── app
    │   │   ├── __init__.py
    │   │   └── products.py
    │   ├── Dockerfile
    │   └── requirements.txt
    ├── reverse-proxy
    │   ├── default.conf
    │   ├── Dockerfile
    │   └── nginx.conf
    └── worker
        ├── Dockerfile
        ├── requirements.txt
        └── worker.py
```

### Files and Configurations

#### 2. `api` Service
**`services/api/Dockerfile`**
```Dockerfile
FROM python:3.12.3-bookworm
RUN pip install -U pip setuptools wheel
WORKDIR /project
COPY requirements.txt /project/requirements.txt
RUN pip install -r /project/requirements.txt --no-cache-dir
COPY . /project
CMD ["python", "main.py"]
```

**`services/api/requirements.txt`**
```
flask
flask-cors
mysql-connector-python
redis
pika
```

**`services/api/main.py`**
```python
import uuid
from datetime import datetime
from flask import Flask, request
from flask_cors import CORS
import redis
import pika
import os
import woody

app = Flask('my_api')
cors = CORS(app)

redis_host = os.getenv('REDIS_HOST', 'localhost')
redis_port = os.getenv('REDIS_PORT', 6379)
cache = redis.Redis(host=redis_host, port=redis_port, db=0)

@app.get('/api/ping')
def ping():
    return 'ping'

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
    if (cached_result):
        return f'cache: {datetime.now()} - {cached_result.decode()}'

    last_product = woody.get_last_product()
    cache.setex(cache_key, 60, last_product)
    return f'db: {datetime.now()} - {last_product}'

@app.route('/api/orders/do', methods=['GET'])
def create_order():
    product = request.args.get('order')
    order_id = str(uuid.uuid4())

    connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
    channel = connection.channel()
    channel.queue_declare(queue='order_queue')
    channel.basic_publish(exchange='', routing_key='order_queue', body=f'{order_id},{product}')
    connection.close()

    return f"Your process {order_id} has been created with this product: {product}"

@app.route('/api/orders/', methods=['GET'])
def get_order():
    order_id = request.args.get('order_id')
    status = woody.get_order(order_id)
    return f'order "{order_id}": {status}'

if __name__ == "__main__":
    woody.launch_server(app, host='0.0.0.0', port=5000)
```

**`services/api/woody.py`**
Ensure this file exists and includes necessary functions such as `make_some_heavy_computation`, `add_product`, `get_last_product`, and `get_order`.

#### 3. `products` Microservice
**`services/products/app/products.py`**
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

**`services/products/Dockerfile`**
```Dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt /app/requirements.txt
RUN pip install -r /app/requirements.txt
COPY ./app /app
CMD ["python", "products.py"]
```

**`services/products/requirements.txt`**
```
Flask==2.0.1
```

#### 4. RabbitMQ and Worker

**`services/worker/worker.py`**
```python
import pika
import os

def callback(ch, method, properties, body):
    with open("/worker/test.aa", "w") as f:
        f.write("Message received: %s" % body.decode())

connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
channel = connection.channel()

channel.queue_declare(queue='order_queue')

channel.basic_consume(queue='order_queue', on_message_callback=callback, auto_ack=True)

print(' [*] Waiting for messages. To exit press CTRL+C')
channel.start_consuming()
```

**`services/worker/Dockerfile`**
```Dockerfile
FROM python:3.9-slim
WORKDIR /worker
COPY requirements.txt /worker/requirements.txt
RUN pip install -r /worker/requirements.txt
COPY . /worker
CMD ["python", "worker.py"]
```

**`services/worker/requirements.txt`**
```
pika
```

#### 5. Reverse Proxy (NGINX)

**`services/reverse-proxy/nginx.conf`**
```nginx
server {
  listen 80;

  location /api {
    proxy_pass http://api:5000;
  }

  location /api/products {
    proxy_pass http://products:5002;
  }

  location / {
    proxy_pass http://front:80;

    # This limit has to stay because it's used to simulate a high traffic situation
    limit_rate 300k;
  }

  # Rate limiting configuration for all /api/ endpoints
  limit_req_zone $binary_remote_addr zone=api_zone:10m rate=5r/s;

  location /api/ {
    limit_req zone=api_zone burst=10 nodelay;
    proxy_pass http://api:5000;
  }
}
```

**`services/reverse-proxy/Dockerfile`**
```Dockerfile
FROM nginx:alpine
COPY nginx.conf /etc/nginx/nginx.conf
```

#### 6. Docker Compose

**`services/docker-compose.yml`**
```yaml
version: "3.9"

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
      - '8081:80'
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
    environment:
      - RABBITMQ_DEFAULT_USER=admin
      - RABBITMQ_DEFAULT_PASS=admin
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

### Steps to Redeploy and Test

1. **Build and Push Docker Images:**
   Use the updated `build_push.sh` script:
   ```sh
   chmod +x build_push.sh
   ./build_push.sh
   ```

2. **Deploy the Docker Stack:**
   ```sh
   docker stack deploy -c docker-compose.yml woodyslack
   ```

3. **Verify Services:**
   Ensure all services are running:
   ```sh
   docker stack ps woodyslack
   ```

4. **Access and Test the Application:**
   - Open a browser and navigate to `http://woody.l2-5.ephec-ti.be/api/products`.

By following these steps and ensuring all configurations are correctly set up, you should be able to deploy and test the application effectively. If you encounter any issues, please provide additional details for further assistance.