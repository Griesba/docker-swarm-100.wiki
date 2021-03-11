Welcome to the docker-swarm-100 wiki!

For testing purpose we can use www.play-with-docker.com which allows user to run Docker commands online for free but with limited time.

Create node with docker-machine command (create vm with busy box)
`docker-machine create node1`

connect to the machine in ssh mode
`docker-machine ssh node1`

docker-machine env node1



You can use online plateform to create your node. At this point you need to install docker whith script you can found here get.docker.com

once connected with ssh to nod1 run
docker swarm init (to init swarm and get join token )

if IP address is requested: docker swarm init --advertise-addr

copy join command and paste it to node2

come back to node1 and run <> and you should see node2

docker node update --role manager node2

docker swarm join-token manager

create service: (always connected to node1 in ssh mode)
docker service create --replicas 3 alpine ping 8.8.8.8
test with : docker service ls
docker serice ps

#### Activate swarm  
type `docker info` 
if you see swarm disable in the info then
To init docekr  swarm  
`docker swarm init` 
If IP address is requested: 
`docker swarm init --advertise-addr <IP>`

The Swarm Visualizer is a sample app that is useful as a teaching aid.
I recommend you use the service create  command below to run the visualizer.  

`docker service create --name=viz --publish=8080:8080/tcp --constraint=node.role==manager --mount=type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock bretfisher/visualizer ` 

An overlay multi-host network is used for container-to-container traffic inside a single Swarm. IPSec encryption can be enabled on the network. Each service can be connected to multiple networks.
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

Whatch change every 2 second (linux only)
`watch docker service ls`

connect to drupal
With your browser, go to http://192.168.99.103:80/, select postgresSql as database and fill the form according to information used to create postgres service. In this case for instance, we used:  
database name: psql  password: mypass  host: psql  port: 54default one (depend if database is postgresSql or Mysql)  

Routing Mesh  
It is the routes ingress (incoming) packet for a service to a proper task. It span all nodes in swarm and used VIPS from Linux Kernel. It is a load balancer of the Swarm services across their tasks. It works in two ways:
- container-to-container in an Overlay network (user VIP (virtual IP))
- External traffic incoming to published ports (all nodes listen)  
Routing Mesh is stateless locadbalancing and is OSI layer 3 (TCP), not layer 4(DNS). If you do care about session, cache ... you need overcome these limitation by using tools like: Nginx, HAProxy or Docker Enterprise Editon, which comes with build-in L4 web proxy.

Create elasticsearch service with 3 replicas on port 9200  
elasticsearch is a database accessible with json web api, easy to curl
`docker service create --name search --replicas 3 -p 9200:9200 elasticsearch:2`  

To get elasticsearch basic info  
`curl 192.168.99.103:9200`  
query that several time and you will have different info based on replicas

####Assignment 1: create multi serice multi-node web app
docker network create --driver overlay backend
docker network create --driver overlay frontend

docker service create --name vote -p 80:80 --network frontend --replicas 2 bretfisher/examplevotingapp_vote

docker service create --name redis --network frontend --replicas 2 redis:3.2

docker service create --name worker --network frontend --network backend bretfisher/examplevotingapp_worker:java

docker service create --name db --network backend -e POSTGRES_PASSWORD=password -e POSTGRES_USER=postgres --mount type=volume,source=db-data,target=/var/lib/postgresql/data --replicas 1 postgres:9.4

docker service create --name result --network backend -p 5001:80 --replicas 1 bretfisher/examplevotingapp_result

#### Stack

Example of stack compose file: https://github.com/Griesba/udemy-docker-mastery/blob/main/swarm-stack-1/example-voting-app-stack.yml

- Deploy
`docker stack deploy -c example-voting-app-stack.yml`

`docker stack ps vote`
`docker stack ls`
- List all services 
`docker stack services voteapp`
`docker stack ps voteapp`
`docker network ls`
list all service s with replicas
`docker stack services voteapp` 

Using secrets
docker secret creat sql_user psql_user.txt
echo "myDBPassword" | docker secret create psql_pass -
docker secret ls
docker secret inspect psql_user

create service with secret
`docker service create --name psql --secret psql_user --secret psql_pass -e POSTGRES_PASSWORD_FILE=/run/secrets/psql_pass -e POSTGRES_USER_FILE=/run/secrets/psql_user postgres`

 `docker service ps psql`

 Connect interactively with bash to a service
 `docker exec -it $(docker ps -q -f name=psql) bash`

 Show logs 
 `docker logs $(docker ps -q -f name=psql)`

Remove a secret
 `docekr service update --secret=rm`
 this will stop the contaner an re-create it

 Secrets with stack
 See secrets-sample-2 folder for files source
 `docker service create --name search --replicas 3 -p 9200:9200 elasticsearch:2`
 docker-compose.yml

 `docker stack deploy -c docker-compose.yml mydb`


 `echo "s3cret" | docker secret create psql-pw -`
 `docker stact ps drupal`