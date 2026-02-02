More instructions in dockerfile

HEALTHCHECK 
it is used to specify a command that  test the health of the specific container.

        HEALTHCHECK <options> CMD command

different options
--interval (30s): time between different checks
--timeout (30s): maximum time allowed for healthcheck to complete 
--start.period (0s): it is a grace period between the first health check takes place.
--retries (3): number of retries its gonna take before marking it as unhealthy


now again we have the instance created so just connect with that instance to your local terminal.
and run make a new directory 

        mkdir healthcheckdemo
        ls
        cd healthcheckdemo
        vi Dockerfile
        cat Dockerfile
        FROM nginx:alpine
        HEALTHCHECK  --interval=30s --timeout=5s --retries=3 --start-period=5s CMD curl
        ~f http://localhost/ || exit 1
        docker build -t healthcheck-demo . 
        docker images
        docker run -it  -d healthcheck-demo
        docker ps
        docker pull nginx
        docker run -d nginx
        docker images


ARG is the instuction in the dockerfile that is used only during the build time
ENV is the instuction in the dockerfile that is used only during the run time

        ubuntu@ip-172-31-35-23:~$ mkdir arg-demo
        ubuntu@ip-172-31-35-23:~$ cd arg-demo/
        ubuntu@ip-172-31-35-23:~/arg-demo$ vi Dockerfile
        "Dockerfile" [New] 5L, 98B written
        ubuntu@ip-172-31-35-23:~/arg-demo$ cat Dockerfile
        FROM alpine:latest
        ARG GREETING="Hello"
        RUN echo $GREETING
        CMD ["sh", "-c", "echo Hi $GREETING"]

        ubuntu@ip-172-31-35-23:~/arg-demo$ sudo docker build -t arg-example .
                                                                                    
        ubuntu@ip-172-31-35-23:~/arg-demo$ sudo docker images
      
        IMAGE                      ID             DISK USAGE   CONTENT SIZE   EXTRA
        arg-example:latest         3eceaaf4c0f3       12.8MB         3.81MB

        ubuntu@ip-172-31-35-23:~/arg-demo$ sudo docker run arg-example
        Hi
        ubuntu@ip-172-31-35-23:~/arg-demo$ sudo su
        root@ip-172-31-35-23:/home/ubuntu/arg-demo# docker build --build-arg GREETING="Hello Vedant" -t  arg-example-1 .


here now i am using the same dockerfile and using this dockerfile i am creating another image and I am specifying and giving the name as arg-example-1 and i am spec fiying that build-arg this greeting should have the value hello vedant , so it will override that value 
and now if i create container out of this image 

        docker run arg-example-1

the output will be hi


    

now if we want to override the value of this GREETING  we can use --build -arg which is used to pass the value to ARG variable 

---

see now we will see ... env

        sudo su
        mkdir env-demo
        cd env-demo
        vi Dockerfile
            FROM alpine:latest
            ARG GREETING="Hello"
            ENV GREETING=$GREETING
            RUN echo $GREETING
            CMD ["sh","-c","echo Hi $GREETING"]
        docker build --build-arg GREETING="Hello Docker!" -t  env-example .
        docker images
        docker run env-example

see what I want to tell is...
before when we did this.. we just got the output hi.
but now we wrote whole dockerfile same just added the new line ENV GREETING=$GREETING  and given the greeting value at runtime and this CMD command run and we got now the output 
hi Hello DOcker!

this means if we want to do any changes during runtime we have to use ENV command . using only arg is not that helpful

---

next instruction is USER

see bydefault our container runs with root user which is not the best practice , 
so this USER instruction , it is used for setting the username , the group that the container will use when we are running different commands, different processes in the dockerfile 

        mkdir user-example
        cd user-example
        vi Dockerfile
            FROM ubuntu:latest
            RUN useradd -m myuser
            USER myuser
            CMD ["whoami"]
        docker build -t user-demo .
        docker run user-demo

got output myuser

what is the main purpose of this is for example your container gets comprimised and you have multiple things running inside your container if you are running all the things using your root user , the entire container is compromised , if you are running multiple application , multiple things inside your container using different users the hacker will not have access to the root user so its basically an additional layer of security and some company have the complience requirement that you have to create things inside a container using diffent user you cannot use the root user for running containers .


----

multi stage build

they let us use multiple from statements in a single dockerfile .
we can imagine this as different function we have in our scripts.
so the output from function 1 will be utilized by the output of function 2 .
In docker we create artifacts so whatever artifacts are created from stage 1 they can be utilized in stage 2 . this is what multi stage build is .

-----

Docker Inspect

        docker inspect --format='{{.NetworkSettings.IPAddress}}' containerid 

in this way --format works....

docker inspect has all the information about that container .

----

Building Efficient Images

why do we need building efficient images ...
==>>>>
1. faster deplyoment
2. easier to maintain
3. lower storage cost
4. better performance
5. reduced resource consumption
6. security

how we can build efficient images ...
=>>> using multi stage builds
use minimal base image
minimize the number of layers 
clean up after installation
use the correct COPY and ADD command
use .dockerignore file
use caching effectively
use ARG for build time variable

----

Flattening a docker image
its creating a new image that will have only one layer .
when we have multiple instructions.. overtime this layers get accumulated and size keeps on increasing so flattening an image refers to the process of reducing the number of layers in the docker image .
image size may be reduced or may not be reduced 

to check how  many layers we have in our container. 

        docker history ubuntu
        docker run  --name flat-0demo-container ubuntu
        docker ps -a 
        docker export flat-demo-container > flattened.tar
        ls-lrt
        cat flattened.tar | docker import -flattened-image 
        docker images
        docker history ubuntu
        docker history flattend-image:latest


for reducing the size of the image we use docker slim command 

        docker pull dslim/slim
        docker images 
        docker run -it -d  --name slim-container -v 
        docker exec -it slim-container docker-slim build nginx
