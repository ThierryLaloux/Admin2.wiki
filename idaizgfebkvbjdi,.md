Let's ensure all Dockerfiles are correctly updated and aligned with the expected structure and requirements.

### Updated Dockerfiles

#### `api/Dockerfile`
```Dockerfile
FROM python:3.12.3-bookworm

RUN pip install -U \
    pip \
    setuptools \
    wheel

WORKDIR /project

# Create a group and user and set it
# RUN addgroup -S appgroup && adduser -S appuser -G appgroup
# RUN chown appuser /project
# USER appuser

COPY requirements.txt ./
RUN pip install -r requirements.txt --no-cache-dir

COPY . .

ARG GIT_HASH
ENV GIT_HASH=${GIT_HASH:-dev}

CMD [ "python", "main.py" ]
```

#### `products/Dockerfile`
```Dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt /app/requirements.txt
RUN pip install -r /app/requirements.txt
COPY ./app /app
CMD ["python", "products.py"]
```

#### `worker/Dockerfile`
```Dockerfile
FROM python:3.9-slim
WORKDIR /worker
COPY requirements.txt /worker/requirements.txt
RUN pip install -r /worker/requirements.txt
COPY . /worker
CMD ["python", "worker.py"]
```

### Ensure `requirements.txt` Files Exist

Make sure each service directory contains a `requirements.txt` file with the necessary dependencies.

**`api/requirements.txt`**
```text
flask
flask-cors
mysql-connector-python
redis
pika
```

**`products/requirements.txt`**
```text
Flask==2.0.1
```

**`worker/requirements.txt`**
```text
pika
```

### Updated Build and Push Script

Update the build and push script to build the images and push them to the registry.

**`build_push.sh`**
```bash
#!/bin/bash

set -e

default_version="latest"
version=${1:-"$default_version"}

docker build -t zawil/woody_api:"$version" api
docker tag zawil/woody_api:"$version" zawil/woody_api:latest

docker build -t zawil/woody_products:"$version" products
docker tag zawil/woody_products:"$version" zawil/woody_products:latest

docker build -t zawil/woody_worker:"$version" worker
docker tag zawil/woody_worker:"$version" zawil/woody_worker:latest

docker build -t zawil/woody_rp:"$version" reverse-proxy
docker tag zawil/woody_rp:"$version" zawil/woody_rp:latest

docker build -t zawil/woody_front:"$version" front
docker tag zawil/woody_front:"$version" zawil/woody_front:latest

docker build -t zawil/woody_database:"$version" database
docker tag zawil/woody_database:"$version" zawil/woody_database:latest

# Push the images
docker push zawil/woody_api:"$version"
docker push zawil/woody_api:latest

docker push zawil/woody_products:"$version"
docker push zawil/woody_products:latest

docker push zawil/woody_worker:"$version"
docker push zawil/woody_worker:latest

docker push zawil/woody_rp:"$version"
docker push zawil/woody_rp:latest

docker push zawil/woody_front:"$version"
docker push zawil/woody_front:latest

docker push zawil/woody_database:"$version"
docker push zawil/woody_database:latest
```

### Execute the Script and Deploy

1. **Make the Script Executable:**
   ```sh
   chmod +x build_push.sh
   ```

2. **Run the Script:**
   Execute the script to build and push the Docker images:
   ```sh
   ./build_push.sh
   ```

3. **Deploy the Stack on Docker Swarm:**
   After pushing the images to the Docker registry, deploy the stack:
   ```sh
   docker stack deploy -c docker-compose.yml woodyslack
   ```

### Testing the Application

**Test the `products` Microservice:**
Open a web browser and navigate to `http://woody.l2-5.ephec-ti.be/api/products` to ensure the `products` microservice is working correctly.

**Verify RabbitMQ Worker:**
- Access the RabbitMQ management interface at `http://woody.l2-5.ephec-ti.be:15672`.
- Send a message to the `order_queue`.
- Enter the `worker` container:
  ```sh
  docker exec -it $(docker ps -q -f name=woodyslack_worker) /bin/bash
  ```
- Check for the existence of the `test.aa` file:
  ```sh
  cat /worker/test.aa
  ```

**Test NGINX Rate Limiting:**
- Rapidly access the API multiple times and observe the rate limiting in action.
- You can use a tool like `ab` (Apache Benchmark) to test:
  ```sh
  ab -n 100 -c 10 http://woody.l2-5.ephec-ti.be/api/products
  ```

By following these steps, you ensure all images are built, pushed to a Docker registry, and the services are properly deployed on Docker Swarm with the latest versions by default. This setup will enhance the scalability and performance of the `woodytoys` project. If you encounter any issues, feel free to ask for further assistance.