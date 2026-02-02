Introduction :: 

why kubernetes  ? 
=> if we have 1000 containers we have to schedule manually, then you have to manually allocate resources for this. if we are using docker to manage all your containers. you have to manually relocate the failed node to the new node .

this manual process is time consuming , error prone  and difficult to scale efficiently.

assume amazon site... 
it has 3 services
1.add to cart
2. review cart
3. placing the order.

so here comes the question that. do all these three services require equal amount of containers ?
we need different amounts of containers for each service.
but in case of a sale.. so we have to again manually change the amount of containers for these ..
does docker swarm allow autoscaling ?->it does not allow the autoscaling.

therefore kubernetes comes into picture.
it is a central controller. it automatically scales container on available nodes. it will reschedule container if a node breaks down.
it can scale more nodes.and containers. this will be cost efficient
health monitoring
portability.


K8s architecture :

![alt text](Images/image9.png)

pod => it is the smallest unit of deployment.
unsually 1 pod is running only one container. but sometimes not... for example in thr case of side car design pattern.
we have control plane which is called master node also .. and worker node which is called data plane also.

what is Kube API server ?
=> it acts as the cluster's frontend and it handles all the API request .
It is the backbone of the kubernetes control plane., it acts as the central point for communication between users , clusters and all the components within kubernetes , as in image all the pointers are pointing towards KUBE API server, everything which i want the kubernetes cluster  to do, it goes through the API server. API server is the gateway to cluster's internal state and functionality.

what all things does the API server do ?
=> it validates and processes each request that is coming to the server. 
It does authentication and authorization .
for interacting with the kubernetes cluster we use kubectl.

Scheduler :
it is responsible for assigning workloads , here pods are the workloads , its work is to assign the pods to the most suitable node in the cluster.
- it ensures optimal resource utilization
- it ensures workload distribution.and trying to meet the application requirement.
if i want a pod to be created, with certain kinds of limit, certain kinds of resources, what scheduler will do is it will check whether the node has the availability or not , based on that it will assign the pod to that particular node .

when a user creates a pod , it intially remains in the pending state .this indicates that the pod is not yet being assigned to any node . the scheduler will continuesly monitor for unscheduled pods in the cluseter.it evaluates all nodes to determine the best match for each pod based on several factors these factors are pod affinity , node affinity and tolerations .
then comes in picture the kubelet, 
the kubelet is the one which will run the pod 

controller manager : 
it runs the collection of controller that are responsible for mainiting the desired state of the cluster . there are multiple kinds of controllers
- node controller : 
    - monitors the state of nodes.
    -marks a node as "unavailable" if it stops responding.
    -deletes pods running on a  failed node after a timeout.

- replication controller : 
    -ensures that a specified number of  replicas for a pod  are running at all times.
    -deletes or creates pods to maintain the desired count.

- endpoint controller : 
    -populates the endpoints object with pod IPs  to support  services.

- service account and token controller : 
    - manages default service accounts and API tokens for namespaces.

- namespaces controller : 
    - cleans up resources in a namespace marked for deletion.

- persistant volume : 
    - manages the lifecycle of persistent volumes and persistent volume claims.

- job controller : manages the execution of job and ensures their completion.

these are all inside the controller manager .


what is ETCD :
-> Elastic Transient Consistent Database.
It is a distributed key-value store used in kubernetes to store everything related to the cluster.all cluster related data.
Pod data is not stored in ETCD , only cluster data is stored in ETCD.
ETCD is highly reliable , consistent , and designed to provide distributed coordination and state management for clusters.

cloud controller manager :
manages cloud specific components
integrates k8s with underlying cloud provider.



now lets move on to the worker node
what hppenns in the worker node is
worker node is where the actual work happens..
they are responsible for running the containerized application., these node are the ones who are doing heavy lifting, they are the ones who are handling request processing workloads and running the containers . 
each wroker node can run several pods

what is kubelet ?
=>there is one kubelet which runs on every node.
it is responsible for ensuring that containers are running as expected on its node and for communicating with the control plane to report the nodes status 

what is CRI ?
-> CRI is container runtime interface. plugin which enables kubelet to use wide variety of container runtimes.
it is a critical component which is responsible for managining and running node on the cluster.
it does
it is responsible for pulling container images from the registry and keeping it on the node., it ensures that the right version of the container image is downloaded and available to use  
1. image management
2. container lifecycle management 
3. networking
4. storage management 


kubeproxy : it is the component that manages the network traffic , routing , it ensures that the request send to the pods are correctly directed. it runs on every node in the cluster and ensures that network traffic is correctly routed to the appropriate pods.


summary of the entire architecture ...

=>> kubernetes ability to manage your application relies on the interplay between the master node and the worker node , so when you submit an application to kubernetes like deploying a web application , the master node decides which worker node will run the application.the scheduler allocates the pods to specific worker nodes based on their available resources and the controller manager ensures that the desired number of pods are running on your worker node.
for example : if you deploy the newer version of your applciation and specify that 3 replicas should always running kuberneter will ensure that there will be always three pods of your application running across different worker nodes , so if one worker node goes down , the controller manager will ensure the lost pod is rescheduled on another worker node to maintain the desired state .



types of k8s
1. vanilla k8s
2. k8s for developers
3. managed k8s

see we will be using k8s for developers
and in that we will use kind which is kubernetes in docker 
there is minikube also 
thers is microk8s also 

first we will create instance  and then connect it to our terminal and then we will install docker .

        docker ps
        curl -fsSL https://get.docker.com -o get-docker.sh
        sudo sh get-docker.sh
        sudo su
        systemctl status docker 

now we will be downloading some binary executable url
this command will install Kind on terminal


        curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64


now make this binary file executable

        chmod +x ./kind
        sudo mv ./kind /usr/local/bin/kind
        kind --version


we moved this kind folder to usr/local/bin
and then we checked its version this will tell that whether its installed or not.

what is kubectl ?
=> it is a commandline tool that is used for interacting with the kubernetes cluster any command which you write in kubectl , it goes to the kubeapi server based on that certai actions happen


how we have docker ps -> this would list all the running container .
similarly would be kubectl get pods 

how we had docker run nginx -> similar would be kubectl run nginx  --image=nginx


now we will download kubectl 
        curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

        chmod +x kubectl
        sudo mv kubectl /usr/local/bin

        kubectl version --client 
        
now we will create a kind cluster

        kind create cluster 

now affter running this command we will get line which we  will copy.. which will tell we can use the cluster with 
         
         kubectl cluster-info --context kind-kind

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
