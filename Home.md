Welcome to the docker-swarm-100 wiki!

Create node with docker-machine command
docker-machine create node1 (create vm with busy box)

docker-machine ssh node1 (connect to the machine in ssh mode)

docker-machine env node1

Another option is to use www.play-with-docker.com which allows user to run Docker commands online for free but limited time session.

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
type 'docker info' 
if you see swarm disable in the info then
type 'docker swarm init' to init swarm  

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
It is the routes ingress (incoming) packet for a service to a proper task. It span all nodes in swarm and used VIPS from Linuz Kernel. It is a load balancer of the Swarm services across their tasks. It works two ways:
- container-to-container in a Overlay network (user VIP (virtual IP))
- External traffic incoming to published ports (all nodes listen)  
Routing Mesh is stateless locadbalancing and is OSI layer 3 (TCP), not layer 4(DNS). If you do care about session, cache ... you need overcome these limitation by using tools like: Nginx, HAProxy or Docker Enterprise Editon, which comes with build-in L4 web proxy.

Create elasticsearch service with 3 replicas on port 9200  
elasticsearch is a database accessible with json web api, easy to curl
`docker service create --name search --replicas 3 -p 9200:9200 elasticsearch:2`  

To get elasticsearch basic info  
`curl 192.168.99.103:9200`  
query that several time and you will have different info based on replicas