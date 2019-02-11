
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

`$docker run -d --name my-production-running-app -e NODE_ENV=production -p 3000:3000 my-nodejs-app` - pass environment variable

`$ docker run -d --name redisMapped -v /opt/docker/data/redis:/data redis` -- mount container directory(/data) to host directory (/opt/docker/data/redis)

Get access to bash prompt inside container.

`$ docker run -it ubuntu bash`

`$ docker run ubuntu ps` - List processes running inside a container..

Build docker image using docker file present in current folder.

`$docker build -t webserver-image:v1 .`

# Docker Networking
`$docker network list`

`$docker network inspect bridge`

bridge driver - single host networking

- creates an isolated network and switches that exists within a single host..

` apt-get install bridge-utils`

`brctl show`
