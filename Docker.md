# > Docker and Docker Compose installation

_The key difference between docker run versus docker-compose is that docker run is entirely command line based, while docker-compose reads configuration data from a YAML file. The second major difference is that docker run can only start one container at a time, while docker-compose will configure and run multiple. (www.theserverside.com)_


**Docker install(Ubuntu 22.04)**

```
sudo apt update

sudo apt install apt-transport-https ca-certificates curl software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update

apt-cache policy docker-ce

sudo apt install docker-ce

sudo systemctl status docker
```

**Execute docker commands without sudo**

Add username to docker group
```
sudo usermod -aG docker {username}
```
Sudo into the user
```
su - ${USER}
```
Check user is part of groups
```
groups
```

**Docker Compose install (Ubuntu 22.04)*

First go to the release page and get the current version {v2.27.1} -- remove brackets and replace version {}

```
sudo -i

mkdir -p ~/.docker/cli-plugins/

curl -SL https://github.com/docker/compose/releases/download/{v2.27.1}/docker-compose-linux-x86_64 -o ~/.docker/cli-plugins/docker-compose

chmod +x ~/.docker/cli-plugins/docker-compose
```

**Check docker compose version**
```
docker compose version
```


**Helpful Commands**
```
docker docker-subcommand --help

docker info

docker compose pull          // pull yaml file info

docker compose ps            // verify active containers

docker compose logs          // view logs

docker compose up -d         // start docker container

docker compose stop          // stop container execution but dont destroy associated data

docker compose pause         // pause environment execution

docker compose unpause       // unpause environment execution

docker compose down          // remove the containers, networks, and volumes associated with this containerized environment

docker image rm nginx:alpine // remove the base image from your system
```

## **Extra Info**

[Digitalocean tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04)

***

***