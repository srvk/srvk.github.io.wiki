bash-3.2$ docker build -t fmetze/docker-desktop git://github.com/rogaha/docker-desktop.git

bash-3.2$ CONTAINER_ID=$(docker run -d -P fmetze/docker-desktop)

bash-3.2$ echo $(docker logs $CONTAINER_ID | sed -n 1p)

User: docker Password: eequ4IuRi0si

bash-3.2$ boot2docker ip
192.168.59.103

bash-3.2$ docker port $CONTAINER_ID 22

bash-3.2$ docker ps

… NUM XXX …

bash-3.2$ ssh -o StrictHostKeyChecking=no -X docker@`boot2docker ip` -p `docker port $CONTAINER_ID 22|cut -d ":" -
f 2` xterm

bash-3.2$ docker stop XXX

bash-3.2$ docker commit NUM ubuntu-kaldi

NUMNUM
