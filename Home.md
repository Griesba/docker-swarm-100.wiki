Welcome to the docker-swarm-100 wiki!

Activate swarm  
type 'docker info' 
if you see swarm disable in the info then
type 'docker swarm init' to init swarm

`docker service create --name=viz --publish=8080:8080/tcp --constraint=node.role==manager --mount=type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock bretfisher/visualizer ` 