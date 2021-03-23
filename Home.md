Welcome to the docker-swarm-100 wiki!

For testing purpose we can use www.play-with-docker.com which allows user to run Docker commands online for free but with limited time.
You can use online plateform to create your node. At this point you need to install docker whith script you can found here get.docker.com

Create node with docker-machine command (create vm with busy box)
`docker-machine create node1`

connect to the machine in ssh mode
`docker-machine ssh node1`

docker-machine env node1


once connected with ssh to node1 run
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

#### Assignment 1: create multi serice multi-node web app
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

### Using secrets
`docker secret creat sql_user psql_user.txt`
echo "myDBPassword" | docker secret create psql_pass -
docker secret ls
docker secret inspect psql_user

- create service with secret
`docker service create --name psql --secret psql_user --secret psql_pass -e POSTGRES_PASSWORD_FILE=/run/secrets/psql_pass -e POSTGRES_USER_FILE=/run/secrets/psql_user postgres`

 `docker service ps psql`

 Connect interactively with bash to a service
 `docker exec -it $(docker ps -q -f name=psql) bash`

 Show logs 
 `docker logs $(docker ps -q -f name=psql)`

- Remove a secret
 `docker service update --secret=rm`
 this will stop the contaner an re-create it

 - Secrets with stack  
 See secrets-sample-2 folder for files source
 `docker service create --name search --replicas 3 -p 9200:9200 elasticsearch:2`
 docker-compose.yml

 `docker stack deploy -c docker-compose.yml mydb`


 `echo "s3cret" | docker secret create psql-pw -`
 `docker stact ps drupal`
 

### Docker compose (folder udemy-docker-mastery/secrets-sample-2)
 docker-compose is not a dev tools, it is builded for development
using files in the folder secrets-sample-2, run the command
 `docker-compose up -d`
 and then  
 `docker-compose exec psql cat /run/secrets/psql_user`
The take-away note is that we have been able to load file-base secret with docker-compose like mounting a volume.
And now we are able to display it with cat command.

### Docker compose (folder udemy-docker-mastery/swarm-stack-3)
Launch several docker compose files together
the file with extention `.override.yml` get took up automatically by docker-compose.
 So when we run  `docker-compose up -d` compse will first run docker-compose.yml and then docker-compose.override.yml
 You can inspect the created image to see all created Mounts created.
 
 start a docker compose with custom file name using -f option
 In a second time, we want to compose a configuration without mount bind. Let's do that with docker-compose.test.yml where there is no mount point because they will be throw away after the CI run. 
 `docker-compose -f docker-compose.yml -f docker-compose.test.yml up -d`
 As a result, after running inspection you will notice that the Mount aray is empty.
 
 Stop docker compose
 `docker-compose down`
 
 Compose is a dev tool, we connot use it in prod. Instead we can use config option to create new file that will be use in replacement. By running the following command we will generate the equivalent config for prod. The output is writed in output.yml file.
 `docker-compose -f docker-compose.yml -f docker-compose.prod.yml config > output.yml`

 ### Service update
 Provides rolling replacement of tasks/container in a service. Limit downtime. Will replace containers for most changes. 
 docker service create -p 8088:80 --name web nginx:1.13.7
 docker service ls
scale to 5 replicas
 `docker service scale web=5`

 Changing the image version of nginx web service
 `docker service update --image nginx:1.13.6 web`

 Changing port, it is not a direct change but a add and remove
 `docker service update --publish-rm 8088 --publish-add 9090:80`
Force an update of an service, without changing anything in the service (rebalancing)
 `docker service update --force web`


### Healthchecks in dockerfile
docker container run --name p1 -e POSTGRES_PASSWORD=mysecretpassword -d postgres

create container with health check
`docker container run --name p2 -e POSTGRES_PASSWORD=mysecretpassword -d --health-cmd="pg_isready -U postgres || exit 1" postgres`

Pour voir l'output du healthcheck il faut executer un inspect et lire la partie "Health". Ainsi peut voir combien de fois et quand (chaque 30 sec par defaut) le healthcheck s'est executé.

Creating service without healthcheck
docker service create --name s1 -e POSTGRES_PASSWORD=mysecretpassword postgres

Creating service with healh check. The service will start only after the first healthcheck is executed.
`docker service create --name s2 -e POSTGRES_PASSWORD=mysecretpassword --health-cmd="pg_isready -U postgres || exit 1" postgres`

### How controllers get place over orchestrator
3 node swarm for this section, with 1 manager and 2 workers
clean out all stack/services/container/volumes/networks exepts Swarm Visualizer

- run nginx on worker
docker service create --name app1 --constraint node.role==worker nginx

- run nginx on manager: remove app1 constraint and add new one
docker service update --constraint-rm node.role==worker --constraint-add node.role==manager app1

- add label to one node 
docker node update --label-add dmz=true node2

- forcing the creation of 2 container on node with label dmz=true
	`docker service create --name dmz-nginx --constraint node.labels.dmz==true --replicas 2 nginx`
- Service constraint in Stack files  
	Deploy mysql only on a node with label `disk == ssd`  
<pre>
`version: "3.1"`  
`services:`  
	`db:`  
		`image: mysql:5.7`  
		`deploy:`  
			`placement:`  
				`constraints:`  
					`- node.labels.disk == ssd`  
</pre>
- remove the dmz-nginx service
`docker service rm app1 dmz-nginx`
`docker node update --label-rm dmz node2`

### Service Mode
create containers in each node (global mode)
docker service create --mode=global --name test1 nginx

create containers in each node (global mode) but not on manager 
`docker service create --mode=global --name test1 --constraint=node.role==worker nginx`

exemple of Serice Modes in Stack Files
`version: "3.1"`
`services:`
	`web:`
		`image: nginx`
		`deploy:`
			`mode:global`

- Add label to nodes  
	`docker node update --label-add azone=1 node1`
	`docker node update --label-add azone=2 node2`
	`docker node update --label-add azone=2 node3`

	`docker service create --placement-pref=spread=node.labels.azone --replicas=2 --name webapp1 nginx`

	`docker service create --placement-pref=spread=node.labels.azone --replicas=2 --name webapp2 nginx`

- remove placement pref
	`docker service update --force --placement-pref-rm spread=node.labels.azone webapp1`

	scare out webservice2 to 8 replicas
	`docker serivce scale webapp2=8`  

The constraint override the placement preference. 
In this case with constraint is set to deploy container on worker only 
A preference is not a requirement. If we need to make it a requirement we need to make it a constraint
	`docker service update --constraint-add node.role==worker webapp2`

	- remove label
	docker node update --label-rm=azone node1 

### Node availability  
  * create 4 nodes
  docker service create --name wevapp1 --replicas 4 nginx
  
  * if we pause node2 it has no impact as node2 doesn't has any work yet
  docker node update --availability=pause node2
  
  * if we update service by adding more replicas, no new replicas will be added to node2
  docker service update --replicas=8 wevapp1
  
  
  * if we set back node2 to active, swarm doesn't rebalance automatically
  docker node update --availability=active node2
  
  
  * if we drain node3 all replicas will move to node1 and node2
  docker node update --availability=drain node3
  
  easiet way to fully rebalance is to  update the service in a minor way like add a container label
 
### Resourse requirement
Exemples:
	- reserve CPU and memory
		docker service create --reserve-memory 800M --reserve-cpu 1 mysql
		 this is actualy telling to swarm to set all CPU cycle to our service, that is impossble because the orchestrator need part of the CPU to do this change, so this wont be possible
		
	- limit CUP and memory
		docker service create --limit-memory 150M --limit-cpu .25 nginx
	
	- service update is the same
	- Remove them with update to 0
		docker service update --limit-memory 0 --limit-cpu 0 myservice
		
	
	Let's ask swarm to create a service with 800M of memory
		docker service create --reserve-memory 800M --name 800 nginx

	If we then ask for the creation of 4 service with 300M of memory the will be balanced on the two remaining nodes as the first node memory is 80% used (800M/1000M). 
		docker serice create --replicas 4 --reserve-memory 300M --name 300 nginx
  
	change reservation to 0 on 800, swarm will not do rebalance but we have more space available on the node now
		docker serice update --reserve-memory 0 800
		
	We don't have single node with 8 CPU , so swam is goind to wait forever before it can schedule the following command. 
		docker service create --reserve-cpu 8 --name 8 nginx
		
	Test to see the error messge, how swarm is trying to schedule	
		docker service ps 8
		
	
	testing tools user stress command to user a full 256m of ram in the image.
	swarm will fail to schedule this because there is no enough space available for 256m of ram. Each enough memory is not found it will kill itself and keep trying. run ps to see error history
		docker service create --limit-memory 100M --name 100 bretfisher/stress:256m
	
	