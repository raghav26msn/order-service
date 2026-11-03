# order-service

Please remove existing container and images for order-service on docker desktop and run below command to create new images and container.

1.  docker build -t order-service-app:1.0 .
2.  docker run -d --name order-service-v1 -p 8882:8882 order-service-app:1.0
