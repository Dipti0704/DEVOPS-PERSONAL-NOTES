
what is this kind cluster ?
=> 
what is kubectx ?
=> if we just run kubectx it will just show us the current context. 
see we have credentials we have username we have cluster name all things which are needed to access that particular cluster.and its present in which file ... its present in kubeconfig file.


view current context 

        kubectl config current-context

list all contexts

        kubectl config get-contexts

switch context

        kubectl config use-context context-name
        or
        kubectx cluster-name

check the nodes

        kubectl get nodes

what are namespaces ?
=> think of your kubernetes cluster as your large office building and what are the key cards that we use to acces the building... we use context to communicate with the cluster . so context are the key cards that are used to access your building . these namespaces are like your different floors .

command to get all namespace

        kubectl get namespaces 
        or
        kubectl get ns

different namespaces are
1. default namespace : when you create any resource and you do not specify the namespace for creating that resouce , then it will get created in this default namespace. 
whenever i will create a pod then after that i will add -n and namespace name.. otherwise that pod will get created in the default namespace. 
2. kubesystem namespace : it contains resources created by the kubernetes system. api server, scheduler and rest all things are present inside the kubesystem namespace. 
3. kubepublic namespace : it is designed for the resources that need to  be publically accessible accross the cluster.
so here you dont need authentication or authorization even the unauthozied can access the resource.
4.kube-node-lease : it is the namespace which is used internally in k8s for node heartbeat tracking.
it basically tracks the health of the node .

there are two ways to create namespaces : 
1. imperative way 

        kubectl create namespace my-namespace
        kubectl get ns

2. declarative way
in this we define a yaml file  and then we apply it to the cluster using kubectl .
    
        vi namespace.yaml
        "api version: v1
        kind: Namespace
        metadata: 
          name: my-namespace.
        "

        kubectl apply -f namespace.yaml

this is the command when we want to create any resource using yaml file. -f means which filename you want to give . 

its always recommend to use the declarative approach 

How can we manage the resource quota within the namespaces.
if in resource quota there are namespaces so we will define the limit and it wont go beyond that limit which we specify. 

        vi resource-quota.yaml
        "
        apiVersion: v1
        kind: ResourceQuota
        metadata:
          name: my-quota
          namespace: my-namespace
        spec:
          hard:
            pods: "10"
            requests.cpu: "1" 
            requests.memory: "2Gi"
            limits.cpu: "2"
            limits.memory: "4Gi"

        "
        kubectl apply -f resource_quota.yaml
        kubectl get resource quota


there is one more utility which comes along with kubectl that is kubens

if i want to see any resources which are inside this my-namespace i will have to change my context to that particular namespace and to do this the actual command is 

        kubectl config set-context kind-my-cluster1  --namespace= my-namespace
        kubectl config  set-context  --current  --namespace=my-namespace

        kubectl get resourcequota


see what kubens does is how we switch between cluster using kubectx , so between namespaces to switch we use kubens




-----------------------

Introduction to PODS

it is the smallest and the simplest k8s object .
it represents the single instance of the running process in the cluster .
pods can have one container or we can have more container also.
all the containers which are inside the pod , they share the same network namespaces . they can share different volume also so they can easily communicate with each other . 

check pods present

        kubectl get pods 


if i want to see all the pods across all the namespaces in my cluster the command is

        kubectl get pods -A

if after this command we do -o wide it will give us extra details.

        kubectl get pod -o wide

-------------------------

so to check the status of kubelet .
if the kubelet goes down. how to bring up the kubelet ?
=>
 see .. kubelet runs as a systemD service  how can we find out uisng command

        systemctl status kubelet .


now we will see pod lifecycle : 

we know inside a pod we have containers.

when we create a pod so the pod creation has happened but the  container is not created so its in pending state.

the reasons for why the pod could be in pending state :
1. insufficient resources
2. node/pod affinity , 
3. scheduler issues 

and to check all these we will use the command

        kubectl logs -n kube-system <scheduler-pod-name >

question : 
if the pod is in pending state so can i look on to the logs of the pod ?
=> pod will be in pending state only because the container execution has not started 
so if we are thinking that kubectl logs -n will be the answer for this..
then this is the wrong answer because logs are still not generated for the pod which is in pending state , logs are generated only after the container exectuion starts .
so in this case we will do

        kubectl describe pod <pod-name>


when the pod is in running state ?
=> the running state happens when the pod has been scheduled to a node and all the containers have been created
- all the required images as pulled 
- containers are successfully initalized 


to start a pod we use the command

        kubectl run my-nginx-pod --image-nginx --restart=Never pod/my-nginx-pod created 
        kubectl exec -it my-nginx-pod -- bash 

in the succeded state all the containers in the pod 




-----------------------------

RESTART POLICIES
we have three types of restart policies
1. always
2. never 
3. on failure


1. if your container exits in any way , it will be restarted by kubernetes. 
never means , if your container has exited for any reason even if it has failed , even if it has successfully exited it will not be restarted.
then we have onfailure
in this policy the container restarts only if the pod has terminated with some exit code which is not 0.


in the succeeded state , all the containers in the pod are executed successfully and the pod will not restart . terminated with exit code 0. and the restart policy has to be never.





