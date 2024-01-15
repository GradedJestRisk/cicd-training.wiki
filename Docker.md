# Overview

Architecture:
-   Docker Command Line Interface (CLI) / Client
-   Docker machine / server / daemon[Cloud.mediawiki](Cloud.mediawiki)
-   Docker registry (eg: DockerHub)
-   Docker image
-   Docker container

# Install

## Windows

Overview:
-   install [Follow this](https://docs.docker.com/docker-for-windows/install/)
-   check `docker run hello-world`

## Linux

3 ways:
- snap, but you won't get last version
- apt package, but you won't get last version 
- [docker repo](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

Overview:

-   create group and add current user to id (if not done, would prevent you to build with Maven/Gradle)
    -   sudo addgroup \--system docker
    -   sudo adduser \$USER docker
    -   newgrp docker
-   logOut/logIN
-   check `groups $USER` give you docker
-   install with snap `sudo snap install docker`\
-   check `sudo docker run hello-world`

Problem after reboot:

-   check docker status: `journalctl -u snap.docker.dockerd.service -b`
-   you may get `Error starting daemon: pid file found, ensure docker is not running or delete /var/snap/docker/423/run/docker.pid`
-   remove file docker.pid
-   restart : `sudo service snap.docker.dockerd start`

# Help

Overview:

-   cli: on parameter `docker command --help`
-   online: [Official Docker doc](https://docs.docker.com/engine/reference/commandline/docker/)

# Image

Iterative process:

-   get from registry `docker pull <IMAGE_NAME>`
-   list all `docker image list`
-   build an image `docker build <BUILD_CONTEXT>`, give you a image id
-   build an tagged image
    `docker build -t <IMAGE_TAG> <BUILD_CONTEXT>`,
    `<IMAGE_TAG>` being `<DOCKER_ID>/<IMAGE_NAME>:<VERSION_NUMBER>`

## Build

Usual way:

-   get the previous (first) image
-   create a container
-   execute some command (mind the sequence to reduce unnecessary
    uncached rebuild)
-   snapshot the container into an (intermediate) image

Alternative way:

-   start a container, with shell attached
-   execute some command in shell
-   open another terminal (outside docker) and get the container ID
-   execute `docker commit -c 'CMD ["<COMMAND>"]' <CONTAINER_ID>`

## Structure

[Validate Dockerfile](https://www.fromlatest.io)
Dockerfile overview:

-   base (image) `FROM <BASE_IMAGE>`, eg `FROM alpine`
-   (make AWS EBS expose network port `EXPORT <PORT>`, eg `EXPORT 80`)
-   command `RUN`, eg. `RUN apk add --update redis`
-   startup command `CMD["<COMMAND>"]`, eg `CMD["redis-server"]`

```
# XX phase
FROM <BASE_IMAGE> (AS <PHASE_LABEL_1>)
RUN <COMMAND>
CMD ["<COMMAND>"] 

# YY phase
(FROM <BASE_IMAGE> (AS <PHASE_LABEL_2>)
COPY --from=<PHASE_LABEL_1> <SOURCE_FOLDER> <TARGET_FOLDER>
(CMD optional if base image initial command fits our needs )
```

### Inspect

Connect in shell
```shell
docker run --interactive --tty --entrypoint /bin/sh $IMAGE
```

Get sha1 from git source 
```shell
docker inspect $IMAGE
```

``` json
[
    {
    "Id": "sha1",
    "RepoTags": [ sha2 ],
```


# Container

## Overview

List

-   get a shell `start -a busybox sh`
-   (create and) run a container `create`
-   start (an attached) container `start -a`
-   send a command to running container `exec`
-   attach to a running container and send a command `exec -it`
-   copy a file: `<code>` docker cp

List:

-   create a container `docker create <IMAGE_NAME>`
-   create an container from an image, and start the container `docker run <IMAGE_NAME>`
-   create an container from an image, start the container, run a
    command `docker run <IMAGE_NAME> <COMMAND>`
-   (re) start a container
    -   detached `docker start <CONTAINER_ID>`
    -   attached to current shell
        `docker start -a <CONTAINER_ID>`
    -   attached to current shell, executing a command
        `docker start -a <CONTAINER_ID> <COMMAND>`
-   send a command to a running container
    -   staying detached
        `docker exec <CONTAINER_ID> <COMMAND>`
    -   attach beforehand
        `docker exec -it <CONTAINER_ID> <COMMAND>`
-   get logs `docker logs <CONTAINER_ID> <COMMAND>`
-   attach container to current terminal
    `docker attach <CONTAINER_ID> <COMMAND>`
-   stop a container
    -   gracefully `docker stop <CONTAINER_ID>`
    -   forcefully `docker kill <CONTAINER_ID>`
-   list containers
    -   active `docker ps`
    -   all `docker ps --all`
    -   format output (here port only):
        `docker ps --format '{{.Ports}}'`

## Run parameter

Overview:

-   map network (p stands for \--port)
    `docker run -p <LOCAL_MACHINE_PORT>:<CONTAINER_PORT>`
-   map filesystem (v stands for volume)
    `docker run -v <LOCAL_FOLDER>:<CONTAINER_FOLDER>`
-   do not map filesystem (exception)
    `docker run -v <PRESERVE_CONTAINER_FOLDER>`
-   map filesystem (full)
    `docker run -v <LOCAL_FOLDER>:<CONTAINER_FOLDER> -v <PRESERVE_CONTAINER_FOLDER>`

## Lost ?

Overview:

-   who am I ? `whoami`
-   where am I ? `head /etc/hostname`
-   am I in a container ? `head /proc/1/cgroup` docker means you\'re in
    a container, you\'ll get / otherwise
-   I want to go out ! Ctrl-D or `exit`

## Cleanup

Remove:

-   stop all running containers `docker stop $(docker ps -q)`
-   remove inactive containers `docker rm $(docker ps -aq)`
-   all (but docker) `docker system prune`

# CLI

To connect to a different host, alter `DOCKER_HOST` variable. 

Sample when using TLS for kubernetes:

```shell
export DOCKER_TLS_VERIFY="1"
export DOCKER_HOST="tcp://192.168.39.233:2376"
export DOCKER_CERT_PATH="/home/gradedjestrisk/.minikube/certs"
export DOCKER_API_VERSION="1.35"
```


# Volume

## Overview

Short: a mount point to local FS, mapped to container FS
[Doc](https://codeblog.dotsandbrackets.com/persistent-data-docker-volumes/)

Overview from [DockerDocs](https://docs.docker.com/storage/volumes/):

## Create
Create : `docker volume create`

Get local FS folder: `docker volume inspect <VOLUME_NAME>`

List all volumes: `docker volumes ls`

## Remove

### One volume
Remove a volume
```shell
docker volume remove <VOLUME_NAME>
```

### Dangling
A dangling volume is a volume which was used by a container, but this container does not exists any more.
The container is not stopped: it has been removed. Docker does not remove the volume by default.

Remove all dangling volumes
```shell
docker volume prune --all
```

### All

Remove all volumes (think twice before doing it)
```shell
docker volume remove $(docker volume ls --quiet)
```

If volumes are used by a container (which may be stopped - the volume is not dangling)
-  you'll get a warning `volume is in use` 
- the volume will not be removed.

If you nevertheless want to remove them, remove all containers first (think twice before doing it)
```shell
docker remove --force `docker ps --all --quiet`
```

## Implicit volume creation 

[https://codeblog.dotsandbrackets.com/persistent-data-docker-volumes](Details here)

### Short

[MySQL dockerfile](https://github.com/docker-library/mysql/blob/eeb0c33dfcad3db46a0dfb24c352d2a1601c7667/8.0/Dockerfile) contains `VOLUME /var/lib/mysql`

At first container startup, Docker

-   generate a unique volume name (64 bytes long)
-   create new mount directory (a volume) in host FS (usually:
    /var/lib/docker/volumes/`<VOLUME_NAME>`)
-   copy whatever container had in /var/lib/mysql to the volume

Afterwards

-   will use the content from the volume, not container's FS

### Full

VOLUME /var/lib/mysql creates a new volume attached to /var/lib/mysql.
It behaves slightly like a regular directory mount, but actually is not quite the same. Whenever Docker sees a volume declaration, it'll generate a unique 64 byte name for it, create new mount directory (a volume) in host FS /var/lib/docker/volumes/%name%, and when container starts the first time, unlike with regular host directory mounts, it'll copy whatever container had in /var/lib/mysql to the volume, and after that will use the content from the volume, not container's FS. That has an important implication: when I create a container from newer mysql image that also has newer content in /var/lib/mysql, if the volume already exists, that new content will be ignored.

## Hello, docker 

``` shell
docker volume create test_volume
docker run -it -v test_volume:/data alpine /bin/sh
touch /data/README.md
docker volume inspect test_volume
sudo ls <MOUNTPOINT>
```

# Misc

Add make: `apt install build-essential -y --no-install-recommends` 
Limit memory usage `docker run -m 1G --rm -ti node:12.14.1-alpine node -e 'console.log(require("v8").getHeapStatistics().heap_size_limit/1e6);'`


# Hello, world (hands-on)

## Stateless?

Steps

-   think about container instance
    -   start an attached container with a shell
    -   create a file `touch test.txt`
    -   exit
    -   start an attached container with a shell
    -   ls to check if file exists
-   think about shell
    -   create a (background detached) container with a shell
        `run -td -e FOO=bar busybox sh`
    -   in a terminal, get a shell to the running container
    -   check FOO is bar and change its value `FOO=barbar`
    -   in another terminal, get a shell to the running container
    -   check FOO `</code>`
-   think about fs
    -   gentle way
        -   create a (background detached) container with a shell
            `run -td busybox sh`
        -   get a shell to the running container
        -   create a file `touch test.txt`
        -   exit
        -   get a shell to the running container
        -   ls
    -   forceful way
        -   create a (background detached) container with a shell
            `run -td busybox sh`
        -   get a shell to the running container
        -   remove everything you can `rm -rf /`
        -   try to ls
        -   exit
        -   get a shell to the running container

## Run interactive one-shot container

Steps:

-   mkdir docker-java
-   cd docker-java
-   vi Dockerfile

```
 FROM java
 CMD java -version
```
-   docker build -t docker-java .
-   docker image ls
-   docker run -it docker-java

## Run background container

Run background container (detached mode), -d, mapping ports (-p) between
container and host:

-   `docker run -d -p 80:8080 -p 443:8443 jetty` wil give you a
    container id
-   look for container using `docker ps`

```
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                                         NAMES
60aad7967123        jetty               "/docker-entrypoint.…"   13 seconds ago      Up 10 seconds       0.0.0.0:80->8080/tcp, 0.0.0.0:443->8443/tcp   flamboyant_hopper
```
-   check jetty\'s feedback on `localhost:80`

## Make it stateful: use volumes

## Integrate Docker with Maven/Gradle

Instead of building a java package, include it in a dedicated java
Docker image:

-   `git clone `[`https://github.com/arun-gupta/docker-java-sample.git`](https://github.com/arun-gupta/docker-java-sample.git)
-   `cd docker-java-sample`
-   build image `mvn package -Pdocker`
-   (you\'ll see the Dockerfile generated in log
    `Step 1/5 : FROM openjdk:latest`)
-   run container `mvn install -Pdocker` and check you get 
```shell
[INFO] DOCKER> [hellojava:latest]: Start container 6038891f7f62
603889> Hello World!
```

-   check image
```
$ docker image ls
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
hellojava           latest              1a1f4f90d06c        9 minutes ago       986MB
```

-   check for container

```
$ docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                      PORTS               NAMES
6767abd0e99b        1a1f4f90d06c        "/docker-java-sample…"   35 seconds ago      Exited (0) 33 seconds ago                       xenodochial_northcutt
(..)
```