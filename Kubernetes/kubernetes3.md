Kubectl apply summary

        kubectl apply -f pod.yaml

1. we have kubectl client it is the command line utility that is used to interact with the k8s cluster.
so it reads the pod.yaml file and it tries to understand the desired state of the pod.
it authenticates using the cube config . this cube config file has the information about the cluster api endpoint , it has certificates it has tokens all kinds of authentication credentials it has .and what are all those credentials called...they are called context.

the kubectl commandline utility it makes the use of kubeconfig  file .and then it sends a API request , it sends the http post request to the API server .
fit thing the API server does is , it validates the pod specification it authenticates the user who is sending this request and then varifies whether they has permission to send this request or not .and once this all are done then the API server will write all this specification to etcd .

whatever pod specification .. pod.yaml is the pod specification , the kubectl client sends it to the API server, it tells the API server that i want this kind of specification , the API server talks about the desired state and puts it in the etcd.and etcd is the nosql database , its a key value database.

the fourth thing that happen is now controller manager comes into picture., it continiously watches the API server for changes in the desired state . 
it will keep on watching the API server whether there is some new request has come or not whether there is a chnage in the desired state or not , some new pods need to be created or not .
then the conroller manager starts working on creating the pod.so the controller manager ensures the pod resources is created in the API server . in the pending state.

next comes the scheduler. it is watching for pending pods , scheduler watches the API server for the pods in the pending state and then decides which node that pod should go to ..
scheduler evaluates the nodes and determines the best one which is applicable for the pods .

now comes into the picture the kubelet
the kubelet on the assigned node , it contineously watches the API server for pods scheduled to run on its node .