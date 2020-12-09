If users are already using a context and you want to add that context to your node:

#### 1) Ensure your node is synced
- Get the number of last block that `consensus_receiver` service of your node processed by:
```sh
$ curl -w "\n" http://<your-server-address>/brightid/v5/state
{"data":{"lastProcessedBlock":3725364,"verificationsBlock":3725340,"initOp":0,"sentOp":68}}
```
- Get the last block number of IDChain by checking `Total blocks` under [IDChain explorer](https://explorer.idchain.one/).

Your node is synced if `lastProcessedBlock` from first step is equal to `Total blocks` from second step.

#### 2) Stop `consensus_receiver` service on your node
To ensure that you will not miss contextIds that are linked between getting links collection dump and restoring it in next steps, stop `consensus_receiver` on your node before starting to generate dump by:
```sh
$ cd BrightID-Node-docker
$ docker-compose stop consensus_receiver
Stopping brightid-node-docker_consensus_receiver_1 ... done
```
In this way, when you start `consensus_receiver` again, your node:
- reprocess linking requests sent after stopping and before dumping links collection on active node
- process linking requests sent after dumping links on active node

#### 3) Dump links on the node having links
- Download arango client tools from [here](https://www.arangodb.com/download-major/ubuntu/) and install it on the source BrightID node that have linked contextIds information and you want to transfer those to your node.
- Ensure this node is synced before dumping links
- Dump links using:
```sh
$ arangodump --collection context-<the-context-name>
Please specify a password: 
2020-12-05T13:43:17Z [17494] INFO [06792] {dump} Server version: 3.6.4
2020-12-05T13:43:17Z [17494] INFO [f3a1f] {dump} Connected to ArangoDB 'tcp://127.0.0.1:8529', database: '_system', username: 'root'
2020-12-05T13:43:17Z [17494] INFO [5e989] {dump} Writing dump to output directory '/home/as/dump' with 2 thread(s)
2020-12-05T13:43:17Z [17494] INFO [e4134] {dump} Last tick provided by server is: 1156182628
2020-12-05T13:43:17Z [17494] INFO [5239e] {dump} # Dumping collection 'context-<the-context-name>'...
2020-12-05T13:43:17Z [17494] INFO [66c0e] {dump} Processed 1 collection(s) in 0.021292 s, wrote 394622 byte(s) into datafiles, sent 1 batch(es)
```

This generates a `dump` folder that you can compress and transfer to your node to restore.

#### 4) Restore links on your node
- Transfer compressed dump folder from previous step to your node and extract it.
- Download arango client tools from [here](https://www.arangodb.com/download-major/ubuntu/) and install it on your BrightID node.
- Restore links using:
```sh
$ arangorestore 
Please specify a password: 
2020-12-05T13:47:50Z [3725] INFO [06792] {restore} Server version: 3.6.4
2020-12-05T13:47:50Z [3725] INFO [05c30] {restore} Connected to ArangoDB 'http+tcp://127.0.0.1:8529'
2020-12-05T13:47:50Z [3725] INFO [abeb4] {restore} Database name in source dump is '_system'
2020-12-05T13:47:50Z [3725] INFO [9b414] {restore} # Re-creating document collection 'context-<the-context-name>'...
2020-12-05T13:47:50Z [3725] INFO [6d69f] {restore} # Dispatched 1 job(s), using 2 worker(s)
2020-12-05T13:47:50Z [3725] INFO [94913] {restore} # Loading data into document collection 'context-<the-context-name>', data size: 136559 byte(s)
2020-12-05T13:47:50Z [3725] INFO [6ae09] {restore} # Successfully restored document collection 'context-<the-context-name>'
2020-12-05T13:47:50Z [3725] INFO [a66e1] {restore} Processed 1 collection(s) in 0.208656 s, read 394622 byte(s) from datafiles, sent 1 data batch(es) of 394621 byte(s) total size
```
#### 5) Add context info to contexts collection
If you installed the node locally, you can access the ArangoDB's web interface from `localhost:8529`, and if you installed on a server, you can create an SSH tunnel by running:
```sh
$ssh -nNTL 3333:localhost:8529 <your-server-address>
```
and then access the web interface from `localhost:3333`.

Open `Collections` from left menu and open `contexts` collection. Use `+` to add a new document to this collection. Enter the context name as `_key`. The context should have following format:
```
{
  "collection": "context-<the-context-name>",
  "idsAsHex": true,
  "linkAESKey": "random-unique-aes-key"
}
```
- `idsAsHex` should be set to true if contextIds are hex strings like ethereum addresses.
- `linkAESKey` is a secret key that used to encrypt and decrypt `Link ContextId` requests and shared between all nodes supporting a context. You should get that from the owner of the node you get the links dump from.

#### 6) Start `consensus_receiver` on your node
Start `consensus_receiver` on your node again by:
```sh
$ cd BrightID-Node-docker
$ docker-compose start consensus_receiver
```
If you want to verify your node did not miss any link, wait to be synced again and check number of documents in `context-<the-context-name>` in your node and compare it to this number in source node using the ArangoDB's web interface,