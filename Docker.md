
Search Image

`$docker search redis`

Run a image in background. 
Image will be downloaded to docker host from docker registry. 
Latest version will be downloaded
To specify a given version, add suffix --> <imageNmae>:3.0

`$docker run -d redis`

List running containers

`$docker ps`

Details on a running container

`$ docker inspect 8f22d6113aa2`

Get logs for a running container

`$ docker logs 8f22d6113aa2`

Run docker, map port, assign a name to container. 

`$ docker run -d --name redisHostPort -p 6379:6379 redis:latest` - Host port static

`$ docker run -d --name redisDynamic -p 6379 redis:latest`  -- Host port dynamic