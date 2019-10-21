For dockerization, we are using the docker image to build up the node.js env. We have two Docker services. 

One is the base project, which is used to build up the web application service. The other is under srv, which is used to build up the api service.

Docker compose is used to combine the images into one docker container.

You can use the below commands to build and run the docker container:

```
docker-compose build
docker-compose start
```
