Sure, I will integrate the new microservice `products`, RabbitMQ setup, and NGINX configuration into the existing `woodytoys` project. Here’s how to adapt all necessary files and ensure the entire project works seamlessly.

### Updated Project Structure
```
woodytoys/
|-- api/
|-- database/
|-- front/
|-- products/
|   |-- app/
|   |   |-- __init__.py
|   |   |-- products.py
|   |-- Dockerfile
|   |-- requirements.txt
|-- worker/
|   |-- worker.py
|   |-- Dockerfile
|-- reverse-proxy/
|   |-- nginx.conf
|-- docker-compose.yml
```

### Step-by-Step Implementation

#### 1. Create the `products` Microservice

**`products/app/products.py`:**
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

**`products/Dockerfile`:**
```Dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY ./app /app
RUN pip install -r requirements.txt
CMD ["python", "products.py"]
```

**`products/requirements.txt`:**
```
Flask==2.0.1
```

#### 2. Set Up RabbitMQ and Worker

**`worker/worker.py`:**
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

**`worker/Dockerfile`:**
```Dockerfile
FROM python:3.9-slim
WORKDIR /worker
COPY . .
RUN pip install pika
CMD ["python", "worker.py"]
```

#### 3. Configure NGINX as API Gateway with Rate Limiting

**`reverse-proxy/nginx.conf`:**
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

#### 4. Update Docker Compose Configuration

**`docker-compose.yml`:**
```yaml
version: "3.9"

services:
  db:
    build: ./database
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'

  api:
    build: ./api
    restart: always
    links:
      - "db"

  front:
    build: ./front

  reverse:
    build: ./reverse-proxy
    ports:
      - "80:8080"
    depends_on:
      - front
      - api

  products:
    build: ./products
    ports:
      - "5002:5002"

  rabbitmq:
    image: "rabbitmq:3-management"
    ports:
      - "5672:5672"
      - "15672:15672"

  worker:
    build: ./worker
    depends_on:
      - rabbitmq
```

### Execution Steps

1. **Clone the Repository:**
   ```sh
   git clone https://github.com/xavier-dubruille/woodytoys.git
   cd woodytoys
   ```

2. **Add `products` Microservice:**
   Create the directory and files as described above.

3. **Add RabbitMQ and Worker:**
   Create the directory and files for the worker as described above.

4. **Update NGINX Configuration:**
   Create the `nginx.conf` file in the `reverse-proxy` directory as described above.

5. **Update Docker Compose File:**
   Replace the existing `docker-compose.yml` with the updated version provided above.

6. **Build and Run Docker Containers:**
   In the root directory of the `woodytoys` project, run:
   ```sh
   docker-compose up --build
   ```

7. **Test the Microservice:**
   Open a web browser and navigate to `http://localhost/api/products` to ensure the `products` microservice is working correctly.

8. **Verify RabbitMQ Worker:**
   - Access the RabbitMQ management interface at `http://localhost:15672`.
   - Send a message to the `test_queue`.
   - Enter the `worker` container:
     ```sh
     docker exec -it <worker_container_id> /bin/bash
     ```
   - Check for the existence of the `test.aa` file:
     ```sh
     cat /worker/test.aa
     ```

9. **Test NGINX Rate Limiting:**
   - Rapidly access the API multiple times and observe the rate limiting in action.
   - You can use a tool like `ab` (Apache Benchmark) to test:
     ```sh
     ab -n 100 -c 10 http://localhost/api/products
     ```

This setup should ensure the entire project works seamlessly with the new `products` microservice, RabbitMQ setup, and NGINX configuration. If you encounter any issues or need further assistance, please let me know!