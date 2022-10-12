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