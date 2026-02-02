what are physical machines ?
=> physical machines.. they are traditional servers or computers which have some dedicated hardware  and they are running the single operating system  and their entire application stack which is present on the physical machine .
-> single OS
-> dedicated hardware
-> entire application runs on them 

![alt text](Images/image.png)

what are virtual machines ?
==>> virtual machines 

Hypervisor ? 
=> its a software that is used for abstracting(hiding or simplifying the underlying hardware resource) different hardware resources .
means this hypervisor is the one which is responsible for managing the different virtual machines.
There are two different types of hypervisors ...
1.  type 1 :  Bare metal : it runs directly on the hardware  eg : VMware , ESXi
2.  type 2 :  hostOS : it is running on some operating system eg : virtual box 


How do we create a virtual machine on our laptop ?
=> first of all we will install a type 2 hypervisor which is virtual box then we will allocate different resources to it , we will tell the number of CPUs , we will talk about the  number or RAM , we will talk about the differnt storage size , the network interface and after that what we do is we use an ISO image example : if we want linux or ubuntu we specify the image in virtual box , that this is the image which we want and then we have that particular operating system.



what are the advantages of virtual machines over physcial machines ?
=> advantage => resource utilization, isolation, portabibilty. what portability here means  that we can move virtual machines between different physical host .we can take a backup of the virtual machines and then we can move all the asocitaed resources onsome physical hardware.
=> disadvantage => each appliction requires its own operating system. and this will be eliminated when containers will come into picture.
Boot time , comeplexity (we have to manage hypervisor also)



to overcome all this challenges ... containers came into picture 
![alt text](Images/image2.png)

we can see that we do not have hypervisor over here.
defination of container is => containers are lightweight , portable and executable units of a software  that package application code along with its dependencies , running on a shared operating system kernel. 
characterstics of the container => 
1. lightweight => containers share the host OS and that is why they are lighter than virtual machines . the entire application would be lighter if they are sharing one operating system. 
the advantage of being lightweight is it makes the container small and it is faster to starte.. so spinning up of containers is easy.
2. selfcontained => everything that the application needs to run is included in the container. the code , the libraries, the configuration files . 
3. portable => container can run on any platforms that supports the container runtime. 
4. isolated => each container operates in its own isolated environment. we are ensuring that the processes inside one container do not interfare with the processes of the other container eventough they are running on the same operating system.
5. consistent => container running on one machine behaves identically on the other.



---
now in image we can see container engine instead of hypervisor .
what is this container engine ?
=> docker is a container engine. The container engine is the one which is responsible for bringing up containers , managing these containers , running these containers  and docker is the one which will run the containers 
different container engines are 
=> docker, CRI-O (it is designed specifically for kubernetes ), podman, Containerd

---



---
now lets talk about the architecture of docker 

![alt text](Images/image3.png)

docker client =>
its the user interface that interacts with docker daemon .
its a command line interface that is used for interacting with the docker daemon.
docker run, docker build , docker pull all commands are sent by docker client to docker daemon .
docker daemon =>
it is the heart or brain of the docker it is the one which is responsible for doing a lot of things, it is the service which is running in the background , it is responsible for managing docker objects such as images, containers , networks , volumes.
If you want to pull some specific image , if you want to get the nginx image or ubuntu image 
if you write the command docker pull .. it will go to the docker daemon and docker daemon will go to the docker registry and fetch that image and put it in your local and when you run the command docker run then docker daemon will fetch this particular image and then it will run it . that is how docker daemon is utilized .

docker daemon main responsibilites =>
building images 
running containers 
managing netwroks, volumes used by containers 
handling container orchestration 


---

what is registry ?
=> registry is where we store all our images  the most famous registry which we use is docker hub registry.

---

what are docker images ?
=> docker images are blueprint . they are the templates for your application . 
these images they are read only . which means i cannot modify these images i can only add a layer to it. and Images are in layers .
when we run these templates the containers are formed . and these containers are your running application .


see... 
docker file is used for creating an image and image is a template that when it is run it becomes a container and container is a running instance of your application . It is a set of instruction that needs to be present in your image 

----

now comes Namespaces and Cgroups

now here comes the famous interview question ?
=> how does docker provide isolation to different applications even though they are running  on the same operating system. (here comes the concept of namespaces and cgroups).


different types of namespaces
1. PID names : it isolates the process ids. every container which is running it will have its own process id trees . The container will be running on process id 1 there could be another container which is running on process id 1  although they are running on the base operating system only but everybody feels because of this namespace concept in linux that they have their own process id .
2. network namespace : this isolates the network interfaces and the ip addresses . each container will have its own network stack including ip addresses , routing tables and ports .
3. mount namespaces :  this will isolate the entire filesystem , every container will have its own  filesystem  hierarchy.
4. user namespaces :  this isolates the user ids and the group ids 
5. IPC namespaces : it isolates the  inter process communication  between the different containers . we cannot use the shared memory of one container in another container . 

we can image this in such a way that docker creates a sandbox environment for each container . it ensures that containers do not interfare with each other for even with the host operating system.
and this is achieved by different types of namespaces.

---

Control groups Cgroups
they are linux kernel features that allows administrator to allocate and limit resources (here resources means :  CPU, disk , memory , network , input output ) to a particular container . 

features : 
1. resource limiting : we can limit the maximum amount of resources that our container can use. 
2. resource prioritization :  
3. accounting  :  monitoring and measungin the resource usage. which containers utilize how much resource 


---

practical


create an instance on aws ... and then connect it to your local machine... 
then we have to install docker in our ubuntu machine.. so go to docker documentation and follow the steps to download docker in ubuntu.

and  after following all these steps..
write docker --version to check whether it is downloaded or not.

        systemctl status docker.service

this will give us the information whether docker is running or not.

see since we are writing all our commands on ubuntu so we have to use sudo in every command..
if we dont want to use sudo in every command 

        sudo usermod -aG docker $USER

now for this change to take place .
we have to exit from our ubuntu instance and relogin again.
Now after logging in again we will run our first container

        docker run hello-world

now we will do 

        docker ps 

this command is used for listing the container which are currently running

        docker ps -a

this command will show all the container running and stopped.
see if we run the command docker images.. we will see the image is being pulled in our local machine.
but the question is where is this image in our local machine...
to find out we will.. 

        sudo su -
        cd /var/lib/docker 
        ls -lr
        cd rootfs
        
now when we will do here ls... 
we will get overlayfs 
this is the storage driver : storage driver is the one which is responsible for managing how data is being stored and accessed within your container.
there are different types of storage drivers..
1. overlayfs (default)
2. device mapper (advanced volume management )
3. btrfs
4. zfs

to check which is your storage driver . below is the command

        docker info | grep Storage

---

our first task : 

pulling an image 
 
        docker pull ubuntu:latest

now we will run this ubuntu container

        docker run -it ubuntu:latest

-it stands for interactive terminal

to run this container in the background we will write

        docker run -d ubuntu bash  -c "while true; do echo "hello $(date)" ; sleep1; done"

with -it we are going inside the container and as soon as i am exiting i do not see the container running
and now in the above command i am trying to 

---
to get inside the container 

        docker exec -it container_id /bin/bash

---

        docker stats containerid

it tells me the different things , how much memory it is using how much limit does it have and many more .


