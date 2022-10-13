# redhat linux OS on virtual box
```
nmcl command to set wifi
```

# virtual box and net connections
```
firstly you need to setup your connection as Ethernet via cable
then you can close session and set your conn as Wifi
restart network adapter via cmd
then you should be connected to your wifi via the same IP address provided by DHCP in first step - ethernet
you dont need to setup wifi ssid or whatever

```

# docker
```
When neither sudo nor apt-get is available in container, you can also jump into running container as root user using command
docker exec -u root -t -i container_id /bin/bash

then you dont need to use sudo before cmd
apt-get update
apt-get install nano

How to reset admin password
https://stackoverflow.com/questions/58989626/how-to-reset-jenkins-admin-account-password-i-am-running-jenkins-in-docker-in-w 
```

# docker, container and service
```
docker ps

here we can see our container with service up
so two terms, we have container where our service is up and running
our container can be like Linux environment where we can have java installed, jenkins etc.
it is isolated process with own operating system
this is basically starting point where we can have everything we need to make things easier

docker exec -ti jenkins /bin/bash

```

# docker next commands
```
docker cp script.sh jenkins:/tmp/script.sh
docker exec -ti jenkins /bin/bash

docker-compose up

sudo systemctl start docker
sudo systemctl enable docker

sudo usermod -aG docker jenkins

Lets run container with service in jenkins folder where we have our docker compose file with config, in background
docker compose up --detach

docker restart jenkins 



```

# How to execute scripts in remote machine
```
we have two choices - create VM or create docker container 
docker container is basically VM (virtual machine) with all needed stuffs
we can have VM container which is going to have SSH service
so we can connect from jenkins container to another container
and the cool part of it is that we can create this in the same machine without need of creating new VM

we can have something like this:
[jenkins@localhost centos7]$ cat Dockerfile
FROM centos:7

RUN yum -y install openssh-server


RUN useradd remnote_user && \
   echo "1234" | passwd remote_user --stdin && \
   mkdir /home/remote_user/.ssh && \
   chmod 700 /home/remote_user/.ssh



```

now we need to create container for this local docker image
as we have centos folder then we can specify build context centos where we have our dockerfile for that represents docker image
so... we add new service/container into docker-compose.yml file where our container is defined
here you can see that both containers is runnning in the same network
the only difference is that jenkins is using image from docker hub while centos is using docker image from local folder
Useful tip: both service names actually specifies DNS names and hence we can simply use them when using ssh
```
version: '3'
services:
  jenkins:
    container_name: jenkins
    image: jenkins/jenkins
    ports:
      - "8080:8080"
    volumes:
      - "$PWD/jenkins_home:/var/jenkins_home"
    networks:
      - net
  remote_host:
    container_name: remote-host
    image: remote-host
    build:
      context: centos7
    networks:
      - net
networks:
  net:

```