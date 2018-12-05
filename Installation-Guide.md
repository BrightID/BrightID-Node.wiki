# Installation Guide
The purpose of this guide is to help BrightID users install and run a new BrightID-Node.

## Docker install/setup:
### Download BrightID-Node docker release
```sh
wget https://github.com/BrightID/BrightID-Node/archive/docker.tar.gz
```  
### Pull and run BrightID Docker images
```sh
tar -xvf docker.tar.gz
cd BrightID-Node-docker

docker-compose pull
docker-compose up -d
```
## Configure firewall
Port 80 needs to be exposed for clients to be able to connect to the node. Ports 8529 and 3000 are used internally by BrightID-Node, but should not be exposed.