# Development guide
The purpose of this guide is to help developers establish a BrightID-Node workflow.

## Docker install/setup:
### ArangoDB-Docker Image
To pull the official arangodb image from https://hub.docker.com/_/arangodb/ , execute
```sh
docker pull arangodb
```  
### Local Foxx Directory
Select a local directory as a bind mount for the foxx application directory. This directory must exist on your local filesystem. For example: `FOXX_APPS=/home/docker/brightid/arangodb-apps`.  If you're using macOS, you might need to add that directory to the "File Sharing" tab so it can be bind mounted.
### `docker run`
The following command will create a volume named "arangodb" to hold the DB files, so they persist even if the container is removed or updated. It creates a bind mount for the foxx application directory to the [local foxx directory](#local-foxx-directory), so you can work on the foxx apps outside of docker.
```sh
docker run -d -e ARANGO_NO_AUTH=1 -e ARANGO_STORAGE_ENGINE=rocksdb -p 8529:8529 -v arangodb:/var/lib/arangodb3 -v $FOXX_APPS:/var/lib/arangodb3-apps --name arango arangodb
```
## Restore DB from Dump
In the https://github.com/BrightID/BrightID-Node/tree/master/db directory are the dumps of all the db collection schemas. Copy these into the [$FOXX_APPS directory](#local-foxx-directory). The `db` directory you just copied will be on the same level as the pre-existing `_db` directory.

Enter the container by running 
```
docker exec -it arango /bin/sh
```
Change directories
```
cd /var/lib/arangodb3-apps
```
You should see the `db` directory you just copied
```
ls
```
Run the following command to restore the collections.
```
arangorestore db/dumps
```
It will prompt for a password; just hit `enter`. (The container was created with `ARANGO_NO_AUTH=1`.)

The following output doesn't indicate failure; move on to the next step.
```
2019-10-09T18:32:30Z [167] ERROR [cb69f] {restore} could not open data file for collection 'contexts'
2019-10-09T18:32:30Z [167] INFO [a66e1] {restore} Processed 0 collection(s) in 0.308424 s, read 0 byte(s) from datafiles, sent 0 data batch(es) of 0 byte(s) total size
```

## ArangoDB web interface
open http://localhost:8529 in your browser

### Foxx initial deployment
Go to "Services" / "Add Service" / "Upload" and upload the zip file from https://github.com/BrightID/BrightID-Node/tree/master/web_services/foxx

For "Mount" use `/brightid`

Under "Settings" in the BrightID App, set the "ip*" setting to "localhost".

### Foxx app development
Under "Settings" in the BrightID App, turn on development mode using "Set Development."

In the [$FOXX_APPS directory](#local-foxx-directory), navigate to the `_db\_system\brightid\APP` sub-directory.  Make changes to the javascript files, including tests.  To run tests, go to "Settings" and click the beaker icon.  To test the API, go to "API".

#### Testing changes in development mode

It's helpful to have three tabs open:
1. http://localhost:8529/_db/_system/_admin/aardvark/index.html#logs
1. http://localhost:8529/_db/_system/_admin/aardvark/index.html#service/%2Fbrightid open to the API tab for testing the API or the Settings tab for running tests
1. http://localhost:8529/_db/_system/_admin/aardvark/index.html#service/%2Fbrightid

Whenever you make a change, refresh the third tab so it will be picked up.  Then go to the second tab to test your change.  If something doesn't seem right, go to the first tab and check the log for errors.

### Pushing Foxx changes to Github
1. Under "Settings" in the BrightID App, click "download" to download a .zip file.
1. Navigate to your local clone of the https://github.com/BrightID/BrightID-Node/tree/master/web_services/foxx directory.
1. Delete the existing `brightid_*` directory.
1. Unzip the .zip file to create a new `brightid_*` directory.
1. Commit and push to Github.

## Running a test server
### Building docker images from the latest code
#### Get the latest code
```
git clone https://github.com/BrightID/BrightID-Node
cd BrightID-Node
```
Or
```
cd BrightID-Node
git pull
```
#### build
```
docker-compose build
```
### Running the services
```
docker-compose up -d
```

## Resources
* https://docs.arangodb.com/3.3/Manual/GettingStarted/