Introduction to Docker Swarm 
docker swarm is a native clustering and container orchestration tool for docker.

what is container orchestation
it is the process of automatically managing and scaling containers in a group of servers.
what all things are done over here :
-> deploying 
-> managing 
-> scaling

----

-> node is a server which is running your docker host.

all the nodes together form a cluster .


suppose we have 4 instances in our local terminal with docker installed . 
so docker swarm manages all these four machines and makes them look like one docker host.
-> service is an abstraction in swarm that represents a single application.
in service we have define the entire application , a service can have a single container also or it can have multiple containers also.service is basically application in your docker.


Docker  architecture.
![alt text](Images/image6.png)
we have three machines .
Here we have docker daemon DD.
every machine has its own docker daemon .
and for interacting with these three machines we have docker CLI. every machine will require its own docker CLI.
for communicating with these three different docker host . they require their own docker CLI .


Docker Swarm architecture
![alt text](image.png)
we have 4 machines . This swarm manager is also a docker host , we will assign this docker host to become swarm manager , this will be the one which will manage entire thing in the entire cluster .
There are two types of nodes
1. worker nodes
2. manager nodes

worker nodes are the one where the actual containers run. 
manager node is the one which is managing the entire cluster.
swarm manager will interact with the CLI and after the request goes over there they will be assigning the different docker daemons .

what is the swarm manager 
it is the brain of the docker swarm , it is the one which is managing the entire cluster and doing the orchestration assiging the containers that are running accross all these different nodes 
responsibilites of swarm manager:
1.scheduling the services :  if there is a request coming from service , the swarm manager decides which node in the cluster should run the specific container .and that is based on the resource availability.
2. monitoring of the health : it ensures that the services are running as expected. 
if there is any failed container , it makes sure that there is a replacement container which is coming up.
3. scaling :  if there are currently 5 nginx container running and if we waana scale them down to 4 , the swarm manager does it . the swarm manager sends this instruction to these worker nodes and then the workernodes bring up or down the containers.based on the instructions we are giving to the swarm manager .
4. service discovery :  it tracks and registers all the services in the swarm .

what is Discovery service :
it allows the swarm manager to keep track of all the nodes in the cluster .


key features : 
1. clustering :  docker swarm groups multiple docker host into a cluster which can be manage is a single entity.
it makes it easier to deploy and manage applcation accross all these machines.
2. Service defination : 
3.load balenching : docker swarm automatically distributes the traffic among the available containers in the service.
4. rolling updates : no downtime
5.high availability : 

![alt text](image.png)



now i created 3 instances
named it manager, worker1, worker2


now the question is how to make any docker host my docker manager.
first step is to initialize the swarm
command for it is

        docker swarm init

and i will run this command in that terminal which i want to make my manager
once i run this command i can see in the output that 
there is a join token present 
To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-4iwwpehrk9wz0ib4hk9gnkcpwigk5cqjdqj2tjng5lsapg523w-d2aqeedq99umkp269vyqrn8kc 172.31.13.91:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.

now run the command in the manager machine to get the public IP of the manager machine.

        curl ifconfig.me

i want to check the connection on this particular node 2377
for this i will run the command
in the worker node 

        telnet public-ip-of-managernode 2377

see this command was previosuly not working what i did was.. in aws i went to security group and in that  i editied the inbound rules  and in that i added this connectections with their ip.
for that i wrote the command in terminal  curl ifconfig.me i got the ip and i added that ip /32  and port range 2377  for all 3 machines and then the above command worked.

        docker swarm join --token SWMTKN-1-4iwwpehrk9wz0ib4hk9gnkcpwigk5cqjdqj2tjng5lsapg523w-d2aqeedq99umkp269vyqrn8kc 65.1.148.102:2377

wrote this on the worker node
and on the master node check

        docker node ls

you will get the containers

you can change the availability of the node by

        docker node update --availability drain  ID

we have three types of availability for the nodes
1. drain : it prevents the node from receiving new task.
if i had the container running over the manager node if i change the availability from active to drain .what will happen is the container will move from the manager node to the worker node .
2. active : it allows the manager node to accept any containers

3. pause



some basic commands

        docker node promote <node-id>
        docker node demote <node-id>
        docker node rm <node-id>
