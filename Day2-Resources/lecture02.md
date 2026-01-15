# Docker Commands

## Docker Installation 

https://github.com/ovgu-devops-workshop/installation-guide/blob/main/docker-installation.md

## Docker CLI commands 
https://docs.docker.com/engine/reference/commandline/docker/
- List containers
    ```
    docker ps
    ```
- Search the Docker Hub for images
    ```
    docker search ubuntu
    ```

- Pull an image or a repository from a registry
    ```
    docker pull ubuntu:22.04
    docker image pull ubuntu:22.04
    ```
- List images
    ```
    docker images
    docker image ls
    docker image ls | grep "ubuntu"
    ```

- Manage and Debug containers
    ```
    #create and start container
    docker container create -i -t --name container1 ubuntu:22.04
    docker create -i -t --name container1 ubuntu:22.04

    docker container start --attach -i container1

    #alternate
    docker run -it --name container2 ubuntu:22.04

    #list containers
    docker container ls
    
    #inspect containers
    docker container inspect container1
    docker inspect container2

    #debug container
    docker exec -it container2 /bin/bash
    docker start container2

    #logs
    docker logs container2
    docker logs --details -t --tail 10 container2

    #stop/kill container
    docker stop container1
    docker kill container2
    
    #remove container
    docker rm container1
    docker container rm container2
    ```

- Manage images
    ```
    #get more low-level details about images
    docker image inspect msql
    docker inspect msql

    #remove image
    docker image rm mysql #
    docker rmi mysql

    #remove stale images
    docker image prune
    ```

## References
- https://docs.docker.com/engine/reference/commandline/docker/
