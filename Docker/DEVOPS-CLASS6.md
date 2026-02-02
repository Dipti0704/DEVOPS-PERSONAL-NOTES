Docker Container Networking and security

Introduction to docker storage :
docker provides two main types of storage for containers :
1. ephimeral storage : this storage is temporary and it  lasts only for the lifetime of a container.
After the contianer dies. data stored in the ephimeral storage dies.and it will be removed.
there is something called as the container layer. each container has a writable layer where data can be stored temporarly. so data retained in this containe layer is lost when the container is deleted.if it is stopped the data is still persisted. 
what is this container layer ? => whenever we start a docker container , it is created from the readonly image. docker add the writabel layer on top of this readonly image and that is called the container writable lasyer.whatever changes you are making to your container such as  modifcations like adding or deleting the file. that is stored in the writable layer. 
images are made layer by layer , each instruction in the docker adds layer to the image.
all modifications are done in the container layer , and this is the ephimeral layer.once the container is deleted this layer is also deleted and the storage is gone. 
its key feature :
    1. ephimeral
    2. copy on write : to save some space docker shares the same image with multiple containers.whatever underlying things are happening they are present already in the image .
    one question 
    does the containe layer loose its data when the container is restarted ? 
    => we are stopping the container and then we are starting the container, that is what happens in restart . and when your container is restarted the ephimeral layer or the contaienr layer is lost only when you remove the container. so we will still have our data, we can created image from a stopped container . 
2. persistant storage
