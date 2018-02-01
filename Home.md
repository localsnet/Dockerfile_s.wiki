# Docker notes

***

## Docker daemon ##

reload config file (daemon.json) :
`kill -1 '`pgrep dockerd`'`

restart
`sudo systemctl restart docker`

######################################################################################
Docker

file:
describes a Docker image not a container
Docker can build images automatically by reading the instructions from one.

image:
Is the basis of containers

## Remove  ##

rm
bundle of containers based on  IMAGE (grep the image) and NAMES (last column -awk) columns:

 docker rm `docker ps -a | grep nginx | awk '{print $NF}' | grep -v "NAMES"`

 Remove all containers

docker rm `docker ps -a | awk '{print $NF}' | grep -v "NAMES"`

## RUN/EXEC/Start/Stop ##

run (images):

Run instance of image (which is a container):
docker run -i -t centos:centos6 /bin/bash

Run container from image as another user:
docker run -it --user nobody busybox

start (containers):

saved container by name (name column):
docker start goofy_joliot

stop

all running containers:
docker stop `docker ps | awk '{print $NF}' | grep -v "NAMES"`

particular one or group:
docker stop `docker ps | awk '{print $NF}' | grep -v "NAMES" | grep dockercitool`

exec (run a command in a running container) :

Run a command by default user:
docker exec -it dockercitoolstackfork_jenkins_1 bash

Run a command by non-default user:
docker exec -it --user root wl_admin /bin/bash

Disable starting a container automatically on system startup
docker update --restart=no `docker ps -a | awk '{print $NF}' | grep dockercitool`

## Images ##

image

     image rm
Remove images by pattern
docker image rm `docker images | grep none | awk '{print $3}'`

  Save on host a /Load on host b:

docker save mattermostdocker_web | bzip2 | pv | ssh user@172.21.16.172 'bunzip2 | docker load'

Detach but don't stop container (works in some modes)

You can detach from a container and leave it running using the CTRL-p CTRL-q key sequence.

## Attach/Detach ##

attach
Detach will not work if it run without -i
docker attach dockercitoolstackfork_jenkins_1

To detach from docker-compose up
ctrl-z

Only for -it:
To detach the tty without exiting the shell, use the escape sequence
Ctrl+p + Ctrl+q