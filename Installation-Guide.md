The purpose of this guide is to help BrightID users install and run a new BrightID-Node.

## Docker install/setup:
### Download BrightID-Node-docker release
```sh
wget https://github.com/BrightID/BrightID-Node/archive/docker.tar.gz
```
### Extract and change directory
```sh
tar -xvf docker.tar.gz
cd BrightID-Node-docker
```
### Configure BrightID-Node
```sh
nano config.env
```
Add values for public and private keys. `BN_WS_IP` will be automatically retrieved if left blank.
### Pull and run BrightID Docker images
```sh
docker-compose pull
docker-compose up -d
```
## Configure firewall
Port 80 needs to be exposed for clients. Ports 8529 and 3000 are used internally by BrightID-Node, but should not be exposed.
## System tuning
Consider running
```
sudo sysctl -w vm.max_map_count=4096000
```
on a Linux host system. ArangoDB makes extensive use of memory mapped files. [More tuning settings for ArangoDB on Linux](https://docs.arangodb.com/3.4/Manual/Installation/LinuxOSConfiguration.html).