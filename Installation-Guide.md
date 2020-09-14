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
`BN_CONSENSUS_PRIVATE_KEY` is the private key for an address on the same network as `BN_CONSENSUS_INFURA_URL`. Make sure the address has enough ETH for gas to write operations to the blockchain. Any easy way to create an ethereum address and retrieve its private key is through the [Vanity-ETH web interface](https://vanity-eth.tk/).

`BN_WS_PUBLIC_KEY` and `BN_WS_PRIVATE_KEY` are an EdDSA keypair used to sign verifications. There are several ways to generate an EdDSA key pair. An easy way is to use the `random` button on the [TweetNaCl.js sign test interface](https://tweetnacl.js.org/#/sign).

`BN_WS_ETH_PRIVATE_KEY` is the private key for an address that is registered with the [BrightID smart contract](https://github.com/BrightID/BrightID-SmartContract) so that signed verifications can be sent to that contract.

`BN_WS_IP` is the node's public IP and will be automatically retrieved from an online service if left blank.
### Pull and run BrightID Docker images
```sh
docker-compose pull
INIT_BRIGHTID_DB=1 docker-compose up -d
```
`INIT_BRIGHTID_DB=1` should only be used first time you are initializing the node as it preload the database by the latest backup of the official node. To upgrade the node when newer version released, you should only stop the node and start it again (without initializing database) using following commands:
```sh
docker-compose pull
docker-compose stop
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
## Connect to ArangoDB GUI
BrightID data can be explored and settings can be configured through ArangoDB's web interface.

### Create an SSH tunnel on your local machine
Create a tunnel to any port you like. This example uses port `3333`.

On your local machine that has SSH access to the server, run
```
ssh -nNTL 3333:localhost:8529 <your-server-address> &
```
### Browse to ArangoDB
Now open a browser with the following address:
```
http://localhost:3333/
```
### Useful locations in the ArangoDB interface
* "Collections" - shows all of the collections in the db
* "Queries" - explore the graph and other collections with queries and visualizations
* "Services"
  * API - shows the API endpoints for the BrightID web service
  * Settings - configure settings for the BrightID web service (Can also be edited as constants in [config.env](#configure-brightid-node))
*  Logs - view warnings and errors