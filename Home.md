Welcome to the docker-swarm-100 wiki!

Activate swarm  
type 'docker info' 
if you see swarm disable in the info then
type 'docker swarm init' to init swarm  

The Swarm Visualizer is a sample app that is useful as a teaching aid.
I recommend you use the service create  command below to run the visualizer.  

`docker service create --name=viz --publish=8080:8080/tcp --constraint=node.role==manager --mount=type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock bretfisher/visualizer ` 

create an overlay network called mydrupal
`docker network create --driver overlay mydrupal`

Create a service with postgres in mydrupal network  
`docker service create --name psql --network mydrupal -e POSTGRES_PASSWORD=mypass postgres`

Creation verification  
`docker service ls`  

Service status  
`docker service ps psql`  

Display container logs  
`docker container logs <name of the container>`
get the name from docker container ls