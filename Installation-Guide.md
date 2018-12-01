# Installation Guide
The purpose of this guide is to help BrightID users install and run a new BrightID-Node.

## Docker install/setup:
### Download BrightID-Node docker release
To clone the official BightID-Node repository just need to run this:
```sh
wget https://github.com/BrightID/BrightID-Node/archive/docker.tar.gz
```  
### Pull and run Docker images
To pull and run the latest BrightID docker images execute this:
```sh
tar -xvf docker.tar.gz
cd BrightID-Node-docker

docker-compose pull
docker-compose up -d
```